# Home SOC Lab — Laboratório doméstico de segurança

## Objetivo

Estou desenvolvendo este laboratório para consolidar meus conhecimentos como futuro analista SOC Nível 1, aplicando na prática monitoramento de segurança, análise de logs, detecção de ameaças, triagem de alertas e investigação de incidentes.

**Estado:** telemetria Sysmon e integração com Splunk Enterprise concluídas e validadas em 08/12/2026; 5.623 eventos encontrados no índice `sysmon` nas últimas 24 horas. Próxima etapa: análise SPL.

## Ambiente

Windows 11 Home, Intel Core i5 de 11ª geração, 8 GB de RAM, SSD de 256 GB e Kali Linux configurado no WSL2. A inicialização do WSL2 foi validada, assim como a presença do systemd. A memória disponível exige implantação gradual.

## Ferramentas utilizadas e previstas

- Sysmon: telemetria de eventos do Windows — instalado e validado.
- Splunk Enterprise (Ubuntu): SIEM operacional; ingestão validada.
- Splunk Universal Forwarder (Windows): coleta e encaminhamento dos eventos — operacional.
- Wireshark: análise de tráfego de rede.
- VirusTotal: inteligência de ameaças, respeitando limites e privacidade.
- Wazuh: SIEM/XDR (monitoramento e detecção), sujeito à viabilidade de recursos.
- Shuffle: SOAR (orquestração, automação e resposta), em etapa posterior.
- TheHive: gerenciamento de casos, em etapa posterior.
- Kali Linux: testes controlados em ambiente autorizado e isolado.

## Etapas

1. Avaliar hardware e validar o ambiente — concluído.
2. Configurar telemetria inicial — concluído; linha de base de volume ainda em avaliação.
3. Implantar e validar o SIEM — concluído (Splunk Enterprise). Próximo passo: analisar eventos por Event ID.
4. Investigar alertas e documentar evidências sanitizadas.
5. Elaborar procedimentos de resposta e avaliar automação com aprovação humana.

## Documentação

- [Avaliação do ambiente](documentacao/avaliacao-ambiente.md)
- [Arquitetura](documentacao/arquitetura.md)
- [Configurações](configuracoes/README.md)
- [Integração Splunk, diagnóstico e retomada](configuracoes/splunk/README.md)
- [Implantação do Sysmon](configuracoes/sysmon/README.md)
- [Caso 001 — Ciclo de vida de processo](investigacoes/001-ciclo-de-vida-processo.md)
- [Investigações](investigacoes/README.md)
- [Procedimentos de resposta](playbooks/README.md)

## Segurança e privacidade

Este é um laboratório educacional, não um SOC de produção. Não serão publicados logs brutos, credenciais, dados pessoais ou arquivos suspeitos. Testes potencialmente perigosos serão executados somente em ambientes isolados e autorizados. Os relatórios serão escritos em primeira pessoa, em português, com termos técnicos originais e suas traduções.
