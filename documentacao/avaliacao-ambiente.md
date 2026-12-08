# Fase 1 — Avaliação do ambiente

**Data:** 08/12/2026  
**Estado:** levantamento inicial concluído.

## Objetivo

Avaliei os recursos do meu laptop antes de instalar ferramentas de segurança. Meu objetivo é construir um laboratório de SOC Nível 1 (Centro de Operações de Segurança), com implantação gradual e sem custos de licenciamento previstos.

## Infraestrutura verificada

| Componente | Resultado |
| --- | --- |
| Processador | Intel Core i5-1135G7, 4 núcleos e 8 processadores lógicos |
| Memória física | 8 GB (7,75 GiB reconhecidos na consulta) |
| Armazenamento | SSD nominal de 256 GB |
| Espaço livre no Windows | Aproximadamente 150 GiB |
| Sistema | Windows 11 Home Single Language |
| Linux | Kali Linux no WSL2 |
| Kernel (núcleo) | 6.18.33.2-microsoft-standard-WSL2, x86_64 |
| Gerenciador de serviços | systemd |

## Procedimentos e evidências

No Windows, utilizei Get-CimInstance (consulta de informações do sistema), Get-PhysicalDisk (consulta de discos físicos) e Select-Object (seleção de propriedades) para inventariar hardware e sistema operacional.

Executei:

```powershell
wsl -l -v
wsl -d kali-linux
```

Confirmei que a distribuição estava configurada na versão 2 e que iniciou normalmente. A consulta inicial da propriedade VirtualizationFirmwareEnabled retornou False, mas o funcionamento do WSL2 demonstrou que a virtualização necessária ao ambiente está operacional. Não alterei a BIOS nem concluí a causa da divergência.

Dentro do Kali, executei:

| Comando | Finalidade | Resultado |
| --- | --- | --- |
| `free -h` | Verificar memória em formato legível | 3,7 GiB totais, 3,3 GiB disponíveis, 1 GiB de swap sem uso naquele momento |
| `uname -a` | Identificar núcleo e arquitetura | Núcleo WSL2 de 64 bits |
| `ps -p 1 -o comm=` | Identificar o processo inicial | systemd |
| `df -h /` | Consultar utilização do sistema de arquivos raiz | 1007 GiB de capacidade virtual, 1,6 GiB utilizados e 955 GiB disponíveis, conforme saída arredondada |

A capacidade do disco virtual não representa espaço físico disponível: o limite real continua condicionado ao espaço livre no SSD do Windows. As medidas de memória e armazenamento são observações pontuais, não testes de carga.

## Decisão técnica

Identifiquei a memória RAM como principal restrição. Optei por iniciar pela telemetria local do Windows, utilizando Sysmon e registros nativos, antes de dimensionar o SIEM (gerenciamento de informações e eventos de segurança). Não pretendo executar todos os serviços simultaneamente neste equipamento sem validar o consumo de recursos.

O Wazuh e as integrações de SOAR (orquestração, automação e resposta de segurança) permanecem propostas, sujeitas à viabilidade técnica. Não instalei ferramentas nesta fase.

## Próxima etapa

Verificar se o Sysmon já está presente, obter o instalador oficial caso necessário, validar sua origem e assinatura, definir a configuração inicial e testar a coleta com eventos benignos. Manter os dados brutos locais e publicar apenas evidências revisadas e sanitizadas.
