# Arquitetura do laboratório

Estado (08/12/2026): integração com Splunk Enterprise validada.

Utilizo o Windows 11 como endpoint (dispositivo monitorado). Instalei o Sysmon e validei a coleta local dos eventos 1, 3, 5 e 22. Os registros são armazenados no Windows Event Log (Registro de eventos do Windows) e consultados pelo PowerShell. Consulte a [implantação do Sysmon](../configuracoes/sysmon/README.md). Wireshark será utilizado para análise de rede. Implantei o Splunk Enterprise no Ubuntu como SIEM. As demais integrações serão dimensionadas considerando os recursos disponíveis. Validei a inicialização do Kali no WSL2, o núcleo de 64 bits e o systemd. A memória física de 8 GB limita a implantação simultânea de serviços. Consulte a [avaliação do ambiente](avaliacao-ambiente.md).

Não executar amostras maliciosas no computador pessoal. Utilizar ambientes isolados para simulações perigosas.

## Fluxo operacional

```mermaid
flowchart TD
    A[Endpoint Windows 11] --> B[Sysmon]
    B --> C[Windows Event Log]
    C --> D[Splunk Universal Forwarder]
    D -->|TCP 9997| E[Splunk Enterprise no Ubuntu]
    E --> F[Indice sysmon]
    F --> G[Analista SOC: pesquisa SPL]
```

O Sysmon registra eventos, o Universal Forwarder os coleta e encaminha, e o Splunk Enterprise recebe, indexa e permite pesquisar os registros. Validei a ingestão de 5.623 eventos nas últimas 24 horas em 08/12/2026. Consulte a [configuração e o diagnóstico](../configuracoes/splunk/README.md). A análise de eventos por Event ID ainda está pendente.
