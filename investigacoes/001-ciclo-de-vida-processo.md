# Caso 001 — Correlação de criação e encerramento de processo

**Data:** 08/12/2026  
**Tipo:** exercício controlado em laboratório doméstico, com telemetria real.  
**Fonte:** Sysmon, canal Microsoft-Windows-Sysmon/Operational.

## Contexto

Iniciei o Bloco de Notas por meio de Start-Process notepad.exe, no PowerShell, para validar a coleta e praticar a correlação de eventos. Não houve alerta de ameaça nem incidente real.

## Evidências sanitizadas

| Campo | Criação (ID 1) | Encerramento (ID 5) |
| --- | --- | --- |
| Horário local | 15:46:16 | 15:49:21 |
| Processo | Notepad.exe | Notepad.exe |
| PID | 17544 | 17544 |
| ProcessGuid (Identificador global do processo) | Identificador A | Identificador A |
| Usuário | Conta local (omitida) | Mesma conta |
| Caminho | WindowsApps, pacote Microsoft.WindowsNotepad | Mesmo caminho |

O identificador A substitui o GUID original de forma consistente. Omiti o nome do usuário, os GUIDs reais e o argumento de sessão. O evento de criação também mostrou um processo pai Notepad.exe (PID 8696), nível de integridade High (Alto) e hash SHA-256. Alguns metadados de produto e fabricante estavam vazios.

## Análise

Consultei os eventos com Get-WinEvent, filtrei pelo executável e pelo PID e comparei os dois ProcessGuid. Confirmei que a criação e o encerramento pertenciam à mesma instância. A linha do tempo indicou duração de aproximadamente 3 minutos e 5 segundos.

O caminho do aplicativo e a origem controlada são compatíveis com o comportamento esperado. A integridade alta é compatível com o contexto administrativo, mas não constitui prova de legitimidade. Campos vazios isoladamente não são evidência de ameaça. Não verifiquei a assinatura ou a reputação desse executável neste exercício.

## Conclusão e resposta

Classifiquei a atividade como benigna controlada, sem necessidade de contenção. Severidade de incidente: não aplicável. Não classifiquei como falso positivo, pois não houve alerta de detecção.

O exercício demonstrou coleta, filtragem, análise de processos pai e filho, correlação pelo identificador global e construção de linha do tempo. Não demonstra detecção de malware ou eficácia de regras de alerta.
