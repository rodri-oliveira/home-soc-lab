# Implantação do Sysmon

**Data:** 08/12/2026  
**Ambiente:** Windows 11, laboratório doméstico educacional.  
**Estado:** instalação e coleta inicial validadas.

## Objetivo

Instalei o Sysmon (Monitor do sistema) para produzir telemetria de processos, conexões de rede e consultas DNS. Utilizei o PowerShell para consultar os registros locais antes de integrar um SIEM (Gerenciamento de informações e eventos de segurança).

## Procedência e instalação

Baixei o pacote na [fonte oficial da Microsoft](https://learn.microsoft.com/pt-br/sysinternals/downloads/sysmon). Após extrair os arquivos, consultei os serviços e controladores existentes e não encontrei os nomes padrão do Sysmon. Validei o executável x64 com Get-AuthenticodeSignature: Status Valid (Válido), titular Microsoft Windows Publisher, organização Microsoft Corporation. Calculei o SHA-256 com Get-FileHash e consultei apenas o hash no VirusTotal: 0/67 detecções na consulta realizada. Essa reputação não garante ausência de ameaças; a assinatura e a procedência são evidências complementares.

Versão instalada: 15.22. Esquema XML: 4.91.

Com o PowerShell administrativo, executei (considerando os arquivos extraídos em Downloads/Sysmon):

```powershell
& "$env:USERPROFILE\Downloads\Sysmon\Sysmon64.exe" -accepteula -i
Get-Service -Name Sysmon64
```

O instalador informou que o serviço Sysmon64 e o controlador SysmonDrv foram instalados e iniciados. A consulta confirmou Running (Em execução).

## Configuração

Consultei a configuração com a opção -c sem arquivo e o esquema com -s. Identifiquei que a coleta de conexões de rede estava desabilitada. Criei o [XML inicial](sysmon-config.xml) com SHA-256 e filtros vazios de exclusão para registrar todos os eventos das quatro categorias selecionadas. Isso não implica que outros tipos de evento estejam desativados. O arquivo reproduz a configuração criada durante o exercício, não uma exportação independente do computador.

```powershell
& "$env:USERPROFILE\Downloads\Sysmon\Sysmon64.exe" -c "$env:USERPROFILE\Downloads\Sysmon\sysmon-config.xml"
```

A saída confirmou Configuration file validated (Arquivo validado) e Configuration updated (Configuração atualizada).

## Validação

Canal: Microsoft-Windows-Sysmon/Operational.

| Event ID (Identificador do evento) | Evidência observada |
| --- | --- |
| 1 — Process Create (Criação de processo) | svchost.exe e execução controlada do Bloco de Notas |
| 5 — Process Terminated (Encerramento de processo) | Encerramento do Bloco de Notas, correlacionado pelo ProcessGuid |
| 3 — Network Connection (Conexão de rede) | Chrome, UDP/IPv6, porta de destino 443 |
| 22 — DNS Query (Consulta DNS) | Consulta reversa do próprio Sysmon, status 9003 (NXDOMAIN) |

Consultei os eventos com Get-WinEvent e filtros por ID. A criação e o encerramento foram validados antes da atualização do XML; rede e DNS foram observados depois dela. A consulta de rede é compatível com QUIC/HTTP/3, mas o protocolo de aplicação não foi comprovado.

## Armazenamento e limitações

A consulta Get-WinEvent -ListLog retornou 590 registros, arquivo de 1.118.208 bytes (aprox. 1,07 MiB) e limite de 67.108.864 bytes (64 MiB). O arquivo correspondia a cerca de 1,67% do limite naquele instante. Ainda não medi taxa de crescimento, retenção efetiva, CPU ou memória. A configuração ampla de coleta deve ser revisada conforme o volume observado. Não publiquei logs brutos, IP de origem, nomes de máquina, usuários ou identificadores de sessão.

## Próximo passo

Dimensionar o SIEM para os recursos do laptop antes de instalar componentes adicionais. A integração ainda não foi realizada.
