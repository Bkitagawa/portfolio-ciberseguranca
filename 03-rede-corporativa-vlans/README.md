# Rede corporativa segmentada: VLANs, roteamento e serviços

**Contexto:** Projeto final de Administração de Redes (FGV, 2026). Implantar a rede de uma nova filial fictícia com dois andares, salas de aula, laboratórios e administração.

## Requisitos

- 7 VLANs: Servidores, Administrativo/Professores, Salas, Lab 1, Lab 2, WLAN e Gerência.
- Bloco público fictício `200.47.132.0/22`, dividido em /26 pelo método leftmost; WLAN e Gerência em faixas privadas.
- Roteamento inter-VLAN (router-on-a-stick) e NAT para saída à internet.
- DHCP centralizado na VLAN de servidores, com DHCP relay.
- DNS e FTP internos; monitoramento com Zabbix.
- Gerência dos switches **somente via SSH**, a partir da VLAN 99.

## Plano de endereçamento

| VLAN | Nome | Sub-rede | Gateway |
|------|------|----------|---------|
| 2 | SERVIDORES | 200.47.132.0/26 | 200.47.132.62 |
| 10 | ADMPROF | 200.47.132.64/26 | 200.47.132.126 |
| 20 | SALAS | 200.47.132.128/26 | 200.47.132.190 |
| 30 | LAB1 | 200.47.132.192/26 | 200.47.132.254 |
| 40 | LAB2 | 200.47.133.0/26 | 200.47.133.62 |
| 50 | WLAN | 172.16.0.0/16 | 172.16.255.254 |
| 99 | GERENCIA | 192.168.100.0/24 | 192.168.100.254 |

Regra: gateway sempre no último IP válido; servidores nos primeiros IPs da VLAN 2.

## Por que isso é segurança

- **Segmentação:** um aluno no laboratório (VLAN 40) não alcança os dados do administrativo (VLAN 10).
- **Plano de gerência isolado:** os switches só aceitam administração vinda da VLAN 99, e por SSH, não Telnet.
- **Monitoramento:** o Zabbix dá visibilidade de falha e desempenho, que é a base de qualquer detecção.

## Arquivos

- `topologia.pkt`: topologia no Cisco Packet Tracer

## O que aprendi

O laboratório oficial rodava no PNETLab, mas no meu notebook (Windows 11) a virtualização aninhada corrompia o ambiente e as VMs não subiam de forma estável. Em vez de travar, documentei o problema e migrei: os serviços (DHCP, DNS com BIND9 e FTP) foram configurados em um Ubuntu nativo, e a topologia com VLANs, roteamento inter-VLAN e SSH foi implementada no Cisco Packet Tracer. Aprendi a separar o que é requisito do projeto do que é limitação da ferramenta, e que documentar o porquê de uma troca de ambiente é tão importante quanto a configuração em si.
