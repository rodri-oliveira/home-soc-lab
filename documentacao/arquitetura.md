# Arquitetura do laboratório

Estado: proposta inicial, ainda não implantada.

Windows 11 será o endpoint monitorado. A coleta começará com Sysmon e análise local de eventos. Wireshark será utilizado para análise de rede. O SIEM e as demais integrações serão dimensionados após testes de consumo de memória. Validei a inicialização do Kali no WSL2, o núcleo de 64 bits e o systemd. A memória física de 8 GB limita a implantação simultânea de serviços. Consulte a [avaliação do ambiente](avaliacao-ambiente.md).

Não executar amostras maliciosas no computador pessoal. Utilizar ambientes isolados para simulações perigosas.
