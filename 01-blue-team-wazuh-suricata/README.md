# Detecção e resposta em servidor Linux (Wazuh + Suricata)

**Contexto:** Projeto final de Cibersegurança (FGV, turma T07, 2026), feito individualmente. Simula um turno de SOC: um servidor web Linux sofre reconhecimento, força bruta de SSH e ações de pós-acesso. A missão foi detectar, reconstruir a linha do tempo, preservar evidências, conter, recuperar e propor uma melhoria.

> Ambiente didático, isolado e autorizado. Todos os dados são sintéticos.

## Arquitetura

```
Host Windows ── VMware Workstation · rede host-only 192.168.56.0/24 (sem gateway, sem DHCP)
   ├── bt-siem  .10  Wazuh 4.x (manager, indexer, dashboard)
   ├── bt-alvo  .20  nginx, OpenSSH, Suricata 7.0.3, auditd, wazuh-agent 4.14.7
   └── bt-sim   .30  nmap, sshpass, curl, netcat
```

- **Isolamento comprovado:** a interface NAT foi desligada antes do cenário. `ping 1.1.1.1` retorna *Network is unreachable*, enquanto a rede interna responde.
- **Hipervisor:** o enunciado indicava VirtualBox. Usei VMware Workstation, equivalente para rede host-only, porque no meu host o VirtualBox rodava em modo lento sobre o hipervisor do Windows.

## Telemetria

| Fonte | O que observa |
|-------|---------------|
| Suricata (NIDS) | Varredura de portas (sid 1000001) e enumeração web (sid 1000002), ingeridos pelo Wazuh via `eve.json` |
| auditd | `/etc/passwd`, `/etc/group`, `/etc/cron.d`, `/var/www/html` |
| OpenSSH / auth.log | Tentativas de autenticação |
| Wazuh FIM | Integridade de `/var/www/html` por checksum |

**Baseline da página web (SHA-256):** `d904610d52d4f3f562035efba68ae9ce3a738a8506eecf6094ace92236a5a822`

## Linha do tempo (UTC, 18/09/2026)

| Horário | Evento | Fonte | ATT&CK |
|---------|--------|-------|--------|
| 00:27:07 | Varredura de portas TCP a partir de 192.168.56.30 | Suricata | T1046 |
| 00:27:07 a 00:27:51 | 12 tentativas de SSH inválidas contra `analista` | auth.log / Wazuh | T1110.001 |
| 00:27:51 | Enumeração HTTP (`/.env`, `/admin`, `/wp-login.php`, `/backup.zip`...) | Suricata | T1595.002 |
| 00:29:39 | Criação da conta local `svc_backup_lab` | auditd | T1136.001 |
| 00:29:39 | Tarefa cron em `/etc/cron.d/system-cache-update` | auditd | T1053.003 |
| 00:29:39 | `index.html` alterado (checksum changed) | Wazuh FIM | T1565.001 |
| ~00:29:39 | Staging de dados sintéticos em `/tmp/financeiro_2026.tar.gz` | host / Wazuh | T1560.001 |
| 00:42:26 | Preservação das evidências do alvo, com SHA-256 | Resposta | |
| ~00:44 | Contenção e recuperação: "VERIFICAÇÃO OK" | Resposta | |
| 00:45:33 | Coleta das evidências do SIEM, com SHA-256 | Resposta | |

**Prova de adulteração:** o hash da página passou de `d904610d…a822` (baseline) para `f7610b75…6a63` e voltou ao baseline após a recuperação.

## Análise

- **Fase de rede (fato):** varredura, força bruta de SSH e enumeração web, todas da mesma origem (`.30`) contra o alvo (`.20`), em menos de 1 minuto.
- **Fase de pós-acesso (fato):** conta local, cron, alteração da página e staging, registrados por auditd e FIM no alvo.
- **Limite da afirmação:** no cenário, o pós-acesso foi executado localmente no alvo. As evidências não mostram login SSH bem-sucedido vindo do `.30`, então a ligação entre as duas fases é **inferência**, não fato. Não há evidência de exfiltração.

## Resposta (NIST SP 800-61)

1. **Preservar antes de alterar:** pacote de evidências do alvo com SHA-256 `11841bc0…d9a8`.
2. **Conter e erradicar:** conta `svc_backup_lab` bloqueada, cron removido, página restaurada.
3. **Validar:** verificação automatizada OK e hash da página igual ao baseline.
4. **Coletar o lado do SIEM:** pacote com SHA-256 `4eadbc6c…e1cf`.

## Melhoria defensiva proposta

Regra de correlação no Wazuh: **mesma origem com ≥ 1 alerta de varredura e ≥ 5 falhas de SSH em 120 s** eleva a severidade e aciona *active response* para bloquear o IP.
Falso positivo esperado: scanner de inventário legítimo. Mitigação: allowlist da rede de gestão.
Status: proposta; o teste nas VMs é o próximo passo.

## O que aprendi

- Correlacionar rede, host e integridade é o que transforma alertas soltos numa narrativa de incidente defensável.
- Preservar evidências com hash **antes** de conter é indispensável para a cadeia de custódia.
- O baseline de hash da página provou tanto a adulteração quanto a recuperação.
- Isolamento comprovado e snapshots são pré-requisito para ensaiar ataques com segurança.

## Arquivos

| Arquivo | SHA-256 |
|---------|---------|
| `relatorio/relatorio-blue-team.pdf` | `2a279564b00271dd8e1b87d808e2e841df940962640ae41284287914de25de4d` |
| `evidencias/evidencias-alvo-20260918T004226Z.tar.gz` | `11841bc0179d919de67b0870ec0e9af53dd49935eb7507c8979022782f12d9a8` |
| `evidencias/evidencias-siem-20260918T004533Z.tar.gz` | `4eadbc6c12bcd2be01d3ad93f86c99db3a81d83bdba3113f800f72b33e32e1cf` |
| `video/gravacao-blue-team.mp4` | `4cf5c094a308762c4d0b1ed0ae6261e2d361c83e8a4fe642517277b740f48e8e` |
