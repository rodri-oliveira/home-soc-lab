# Arquitetura do laboratório

Estado: telemetria local implantada; integração com SIEM em planejamento.

Utilizo o Windows 11 como endpoint (dispositivo monitorado). Instalei o Sysmon e validei a coleta local dos eventos 1, 3, 5 e 22. Os registros são armazenados no Windows Event Log (Registro de eventos do Windows) e consultados pelo PowerShell. Consulte a [implantação do Sysmon](../configuracoes/sysmon/README.md). Wireshark será utilizado para análise de rede. O SIEM e as demais integrações serão dimensionados após testes de consumo de memória. Validei a inicialização do Kali no WSL2, o núcleo de 64 bits e o systemd. A memória física de 8 GB limita a implantação simultânea de serviços. Consulte a [avaliação do ambiente](avaliacao-ambiente.md).

Não executar amostras maliciosas no computador pessoal. Utilizar ambientes isolados para simulações perigosas.
