# Caso 002 — SOC-001: detecção e investigação de exclusão de diretório via CMD

> Laboratório doméstico autorizado | 09/12/2026 | Splunk Enterprise + Sysmon
>
> Este estudo de caso documenta uma simulação controlada em equipamento próprio, não um incidente corporativo real. O número 002 identifica o relatório no repositório; SOC-001 identifica a regra de alerta. Identidades e caminhos pessoais foram sanitizados.

## 1. Resumo executivo

Configurei uma regra de detecção para comandos de exclusão de arquivos e diretórios executados via cmd.exe. Validei a coleta de telemetria, gerei uma atividade controlada sobre um diretório temporário vazio, confirmei o disparo automático do alerta e conduzi sua triagem e investigação.

| Item | Resultado |
|---|---|
| Alerta | SOC-001 - Potential File Deletion via CMD |
| Fonte | Sysmon Event ID 1 (criação de processo) |
| Evento | 12:44:17.874 (UTC-03) |
| Disparo registrado | 12:45:00 (UTC-03) |
| Intervalo entre registros | 42,126 segundos |
| Severidade inicial / final do caso | Média / baixa |
| Veredito | Benign True Positive (verdadeiro positivo benigno) |
| Resposta | Documentar e encerrar; sem contenção ou escalonamento |

## 2. Ambiente e linha de base

Utilizei Windows 11, Sysmon, Splunk Universal Forwarder e Splunk Enterprise em Ubuntu 24.04 no WSL2 (Subsistema Windows para Linux). Os eventos XML foram encaminhados ao receptor TCP 9997 e indexados em `sysmon`. Iniciei o Splunk com sua conta de serviço, evitando execução como root.

Uma consulta inicial de aproximadamente 24 horas retornou 46.397 eventos:

| Event ID | Tipo | Contagem |
|---|---|---:|
| 1 | Criação de processo | 3.540 |
| 3 | Conexão de rede | 37.036 |
| 4 | Estado do serviço Sysmon | 2 |
| 5 | Encerramento de processo | 3.339 |
| 16 | Alteração de configuração Sysmon | 2 |
| 22 | Consulta DNS | 2.478 |

Usei SPL (Search Processing Language — linguagem de processamento de pesquisa) para extrair campos XML e agrupar processos por caminho, linha de comando, processo pai e usuário. Entre as atividades frequentes do CMD, identifiquei consultas btool e scripts do Forwarder. Também observei comandos de limpeza de caminhos do OneDrive; sua finalidade não foi confirmada e eles não constituem o evento simulado deste caso.

## 3. Regra de detecção

```spl
index=sysmon
| rex "<EventID>(?<EventID>\d+)</EventID>"
| search EventID=1
| rex "<Data Name='Image'>(?<Image>[^<]+)</Data>"
| rex "<Data Name='CommandLine'>(?<CommandLine>[^<]+)</Data>"
| rex "<Data Name='ParentImage'>(?<ParentImage>[^<]+)</Data>"
| rex "<Data Name='User'>(?<User>[^<]+)</Data>"
| search Image="*\\cmd.exe"
| search (CommandLine="*rmdir*" OR CommandLine="*del /q*")
| table _time host User ParentImage Image CommandLine
| sort - _time
```

| Configuração | Valor |
|---|---|
| Tipo | Scheduled (agendado) |
| Cron | `*/5 * * * *` |
| Janela | Últimos cinco minutos |
| Condição | Number of Results > 0 |
| Disparo | Once (agrupado por execução) |
| Supressão | Desativada |
| Ação | Add to Triggered Alerts |
| Expiração | 24 horas |
| Severidade | Medium |
| Permissão | Private |

A regra é experimental: detecta padrões textuais na linha de comando, não o resultado da exclusão nem a intenção do usuário.

## 4. Simulação e validação

Criei um diretório vazio exclusivo para o teste, em uma pasta temporária própria, e executei a remoção sem opção recursiva:

```powershell
New-Item -ItemType Directory -Path "$env:TEMP\SOC-LAB-001"
cmd.exe /c rmdir "$env:TEMP\SOC-LAB-001"
```

A pesquisa manual encontrou um evento de criação de processo associado ao identificador do teste. Na página Triggered Alerts (alertas disparados), confirmei um disparo às 12:45. A opção View Results exibiu um resultado na janela 12:40–12:45, correspondente ao comando simulado.

## 5. Triagem e evidências

| Campo | Observação sanitizada |
|---|---|
| Host / User | Endpoint e conta local do laboratório |
| Image | C:\Windows\System32\cmd.exe |
| ProcessId | 3200 |
| ParentImage | powershell.exe |
| ParentProcessId | 4468 |
| IntegrityLevel | High |
| CommandLine | cmd.exe /c rmdir [TEMP]\SOC-LAB-001 |
| Alvo | Diretório vazio criado para a simulação |

O Event ID 1 confirma a criação do processo e sua linha de comando, mas não comprova o sucesso da operação. A integridade High indica contexto elevado, não confiabilidade do processo.

## 6. Investigação e enriquecimento

### Estado do diretório

`Test-Path "$env:TEMP\SOC-LAB-001"` retornou False. A ausência atual, combinada com a criação inicial e a execução registrada, sustenta a hipótese de remoção bem-sucedida. Isoladamente, não atribui causalidade.

### Autenticidade e reputação

Consultei a assinatura Authenticode do cmd.exe: status Valid, titular Microsoft Windows / Microsoft Corporation. Comparei o SHA-256 obtido por Get-FileHash com o registrado pelo Sysmon e o consultado no VirusTotal; os valores corresponderam.

SHA-256: `CCD79A7568EA9240CCD6FE124807B9D3E4DBC3A4CF92954299AC3029F4A91D02`.

O VirusTotal apresentou 0/66 detecções na consulta realizada durante o exercício. Esse resultado não é garantia absoluta de segurança. Um binário autêntico pode ser utilizado para fins maliciosos (Living off the Land — abuso de ferramentas legítimas do sistema).

### Correlação de processos

Pesquisei o PID 4468 e encontrei duas instâncias distintas: chrome.exe às 11:55:32.244 e powershell.exe às 11:56:57.366. O Windows havia reutilizado o PID. Comparei o ParentProcessGuid do CMD com o ProcessGuid do PowerShell e confirmei a associação correta.

```mermaid
flowchart TD
    A[WindowsTerminal.exe] --> B[powershell.exe]
    B --> C[cmd.exe]
    C --> D[rmdir - diretório temporário de teste]
    C --> E[Sysmon Event ID 1]
    E --> F[Splunk SOC-001]
```

O GUID (Globally Unique Identifier — identificador globalmente único) reduz a ambiguidade da correlação histórica. O registro do PowerShell identificou WindowsTerminal.exe como seu pai. Identificadores globais específicos foram omitidos para preservar a privacidade.

### Correlação temporal

Pesquisei eventos de criação de processos entre 12:39:17 e 12:49:18 (UTC-03). Nos trechos revisados, observei atividades recorrentes do Forwarder, processos do Windows e a ferramenta de captura de tela. Próximo ao evento das 12:44:17, não identifiquei indicadores adicionais relevantes. A revisão foi amostral, limitada aos registros apresentados; não equivale a uma auditoria integral do endpoint.

## 7. Hipóteses e decisão

- H1 — abuso malicioso de um interpretador legítimo: possível em tese, mas sem evidência adicional relevante nos registros revisados.
- H2 — atividade legítima autorizada: sustentada pela finalidade conhecida da simulação, pelo alvo temporário exclusivo, pela cadeia de processos e pelas evidências complementares.

Classifiquei o caso como **Benign True Positive (verdadeiro positivo benigno)**: a regra identificou o comportamento que pretendia detectar, mas a atividade era autorizada. A taxonomia pode variar entre organizações.

Apliquei triagem baseada em risco: diante do impacto reduzido e do contexto conhecido, recomendei encerramento documentado, sem contenção nem escalonamento ao SOC L2. A redução para severidade baixa e o encerramento são decisões documentais deste estudo, não mudanças no estado da regra no Splunk.

## 8. Limitações e melhorias propostas

- A regra textual tem cobertura limitada e pode detectar atividades administrativas legítimas ou não reconhecer outras formas de exclusão.
- O Event ID 1 não comprova a remoção de arquivos. Para ampliar a investigação, avaliar telemetria de exclusão de arquivos e auditoria apropriada, respeitando a configuração e os recursos disponíveis.
- A janela de cinco minutos pode perder eventos indexados com atraso; avaliar janela deslocada e deduplicação antes de uso operacional.
- Em ambiente corporativo, considerar criticidade do ativo, alvo da operação, volume e contexto, evitando exclusões automáticas de executáveis confiáveis.
- A licença de avaliação do Splunk informa que pesquisas agendadas deixam de executar após sua expiração.
- Não houve auditoria completa de malware, resposta automatizada ou incidente real.

## 9. Competências praticadas

Configuração e validação de SIEM; SPL; extração de campos XML; linha de base inicial; engenharia de detecção; alertas agendados; triagem; análise de árvore de processos; assinatura digital e hashes; Threat Intelligence (inteligência de ameaças); correlação por GUID; decisão proporcional ao risco e documentação técnica.

## 10. Conclusão

Validei um ciclo completo de detecção, triagem, investigação e classificação de um alerta em laboratório. O principal aprendizado foi separar autenticidade do executável, resultado da operação e legitimidade da atividade, evitando conclusões que ultrapassem as evidências disponíveis.
