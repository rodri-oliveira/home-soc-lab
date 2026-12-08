# Integração Sysmon e Splunk Enterprise

**Data:** 08/12/2026 | **Estado:** ingestão validada em laboratório educacional.

## Objetivo e arquitetura

Utilizei meu Windows 11 como endpoint monitorado. O Sysmon registra eventos no Windows Event Log; o Splunk Universal Forwarder coleta e encaminha os registros ao Splunk Enterprise no Ubuntu, onde posso pesquisá-los pelo navegador. O receptor utiliza TCP 9997 e o índice de destino é `sysmon`.

## Configuração

No Windows, os arquivos estão em `C:\Program Files\SplunkUniversalForwarder\etc\system\local\`.

`inputs.conf`:
```ini
[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = 0
index = sysmon
renderXml = true
```

`outputs.conf`:
```ini
[tcpout]
defaultGroup = default-autolb-group
[tcpout:default-autolb-group]
server = 127.0.0.1:9997
[tcpout-server://127.0.0.1:9997]
```

O endereço de loopback corresponde à topologia deste laboratório; não é uma configuração universal para servidores remotos.

## Troubleshooting (resolução de problemas)

A primeira instalação retornou MSI 1603. Repeti a instalação com logging detalhado do Windows Installer (/L*V) e confirmei a execução do serviço. A causa original do 1603 não foi determinada.

Depois, a pesquisa no índice retornou zero eventos. Validei o destino ativo com `splunk.exe list forward-server` e a configuração efetiva com `splunk.exe btool inputs list --debug`. No log interno `splunkd.log`, identifiquei falha na assinatura do canal do Sysmon com errorCode=5 (Access Denied). Consultei a conta do serviço e o descritor de segurança do canal:

```powershell
Get-CimInstance Win32_Service -Filter "Name='SplunkForwarder'" | Select-Object Name, StartName, State
wevtutil gl "Microsoft-Windows-Sysmon/Operational"
Get-LocalGroupMember -SID "S-1-5-32-573"
```

O canal permitia leitura ao grupo Event Log Readers, mas a conta virtual do serviço não era membro. Em PowerShell elevado, adicionei a conta ao grupo, confirmei a associação e reiniciei o serviço:

```powershell
Add-LocalGroupMember -SID "S-1-5-32-573" -Member "NT SERVICE\SplunkForwarder"
Get-LocalGroupMember -SID "S-1-5-32-573"
Restart-Service -Name SplunkForwarder -PassThru
```

Preservei a conta virtual e não concedi privilégios administrativos. A associação permite leitura dos canais autorizados ao grupo, não exclusivamente do Sysmon; em produção, o escopo deve ser avaliado conforme a política de acesso.

## Evidência e resultado

Após a correção, o serviço permaneceu Running e a consulta `index=sysmon` retornou **5.623 eventos nas últimas 24 horas**. A ingestão ponta a ponta foi validada. Esse número representa eventos, não incidentes ou alertas. Não publico logs brutos, credenciais ou capturas com dados pessoais.

## Retomada — passo 73

1. Iniciar o Ubuntu e verificar o Splunk Enterprise (`sudo /opt/splunk/bin/splunk status`, se instalado nesse diretório; usar `start` se necessário).
2. No Windows, verificar o Sysmon e `Get-Service -Name SplunkForwarder`.
3. Acessar http://localhost:8000, abrir Search & Reporting e validar `index=sysmon`.
4. Executar a primeira consulta analítica, ainda pendente:

```spl
index=sysmon
| rex "<EventID>(?<EventCode>\d+)</EventID>"
| stats count by EventCode
```

Analisar a distribuição por Event ID antes de avançar para detecções e investigações. Não é necessário reinstalar a infraestrutura.
