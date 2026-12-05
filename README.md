# Bruno Kitagawa · Segurança da Informação (Blue Team)

Estudante de TI na FGV com foco em **operações de segurança (SOC/Blue Team)**. Este repositório reúne laboratórios que executei de ponta a ponta, com evidências reproduzíveis.

> Objetivo: atuar como Analista de SOC N1 / NOC com responsabilidade de segurança.

## Projetos

| # | Projeto | O que demonstra | Ferramentas |
|---|---------|-----------------|-------------|
| 01 | [Detecção e resposta em servidor Linux](01-blue-team-wazuh-suricata/) | Telemetria, regra de correlação testada com ataque real, active response, linha do tempo, MITRE ATT&CK, preservação de evidências, contenção e recuperação | Wazuh, Suricata, auditd, VMware |
| 02 | [Menor privilégio, firewall e análise de phishing](02-hardening-linux-firewall-phishing/) | Controle de acesso no Linux, firewall com log, análise de phishing e BEC | Ubuntu Server, iptables, ACL, sudoers |
| 03 | [Rede corporativa segmentada](03-rede-corporativa-vlans/) | Plano de endereçamento, VLANs, roteamento inter-VLAN, NAT, SSH, monitoramento | Cisco IOS, Packet Tracer, Zabbix |

## Base técnica

- **Redes:** TCP/IP, sub-redes, VLANs, ACLs, NAT, DHCP, DNS (BIND9), SNMP, Zabbix
- **Sistemas:** Linux (Ubuntu Server), permissões, ACL, sudoers, auditd
- **Segurança:** SIEM (Wazuh), IDS (Suricata), MITRE ATT&CK, NIST SP 800-61, engenharia social
- **Dados e nuvem:** PostgreSQL (roles, backup, PITR), computação em nuvem, big data

## Em andamento

- [x] Regra de correlação do projeto 01 implementada e testada com ataque real (scan + brute force → nível 12 → bloqueio automático)
- [ ] Certificação: CompTIA Security+ / ISC2 CC
- [ ] Home lab permanente com Wazuh e triagem de alertas assistida por LLM

## Uso de IA

Usei o Claude (Anthropic) para organizar a documentação e publicar este repositório. A execução dos laboratórios, a coleta das evidências, a investigação e as conclusões são minhas. Os hashes SHA-256 dos relatórios, evidências e vídeo permitem verificar que os artefatos são os originais.

## Contato

[LinkedIn](https://www.linkedin.com/in/bruno-tavares-kitagawa/)
