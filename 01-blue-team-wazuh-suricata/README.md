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

## Melhoria defensiva: implementada e testada (05/12/2026)

A melhoria proposta no relatório foi **implementada e testada com ataque real** nas mesmas VMs.

**Regra:** mesma origem com ≥ 1 alerta do Suricata (varredura) **e** ≥ 5 falhas de SSH em 120 s gera o alerta **100201, nível 12** (MITRE T1046 + T1110), que aciona *active response* `firewall-drop` no alvo por 600 s. Configuração completa em [`deteccao/`](deteccao/).

**O problema que impedia a correlação:** o sshd entrega o IP de origem no campo estático `srcip`, mas o Suricata entrega em `data.src_ip`. Com nomes diferentes, `<same_srcip/>` nunca casaria os dois eventos. Resolvi com um decoder local que copia `src_ip` para `srcip`, sem quebrar as regras padrão do Suricata (86600/86601).

**Validação, em três camadas:**

1. **Sintaxe:** `wazuh-analysisd -t` OK antes de cada restart do manager. Backups dos arquivos originais feitos antes da alteração.
2. **Offline (`wazuh-logtest`):** scan + 5 falhas de senha disparam a 100201; scan + 5 usuários inexistentes também. **Controle negativo:** 5 falhas de uma origem sem scan param na 100200 (nível 10), sem a 100201.
3. **Ataque real** da bt-sim (`.30`) contra a bt-alvo (`.20`), com o script de simulação do laboratório:

| Horário (UTC) | Evento | Fonte | Rule ID | Tipo |
|---------------|--------|-------|---------|------|
| 21:20:04 | Varredura de portas a partir de .30 | Suricata → Wazuh | 86601 / 100199 | fato |
| 21:20:04 a 21:20:20 | Falhas de SSH a partir de .30 | auth.log → Wazuh | 5760 / 5710 | fato |
| 21:20:20 | **Correlação scan + brute force, nível 12** | Wazuh | **100201** | fato |
| 21:20:20 | IP .30 bloqueado na bt-alvo (`firewall-drop`) | agente bt-alvo | 651 | fato |
| 21:20:54 | `nc` da bt-sim para bt-alvo:22 dá timeout | teste manual | | fato |
| 21:30:22 | Desbloqueio automático após 600 s | agente bt-alvo | 652 | fato |
| 21:30:37 | `nc` da bt-sim para bt-alvo:22 volta a conectar | teste manual | | fato |

**Tempo de detecção:** cerca de 16 s entre o primeiro alerta de varredura e a correlação. Um ensaio anterior, às 21:07, produziu o mesmo resultado (100201 + 651).

**Falso positivo esperado:** scanner de inventário legítimo seguido de falhas de login. **Mitigação aplicada:** `white_list` do host de gestão (`.1`) e do SIEM (`.10`), que nunca são bloqueados.

**Limites honestos:**

- A regra foi testada contra o script do laboratório, não contra um atacante que espaça as tentativas além de 120 s. Um ataque lento passa abaixo do limiar, e isso pede uma regra complementar com janela maior.
- A prova do bloqueio é o alerta 651/652 do agente mais o teste de conectividade. Não inspecionei o `iptables` da bt-alvo diretamente.

**Evidências** (pacote local, com `SHA256SUMS`):

| Arquivo | SHA-256 |
|---------|---------|
| `E0-linha-do-tempo.txt` | `f034553eb7a1fcdda112ed7685dba7fde8de3236ea9038817777945332115ef8` |
| `E1-saida-script.txt` | `2cd067908b49e09e043f4a3b38b85c81ccd5a860449b69319da589a78f6b674f` |
| `E2-alertas-100201-651.txt` | `6ec3fb7f1cd9d62efcd391df7f0b9f3bd5fb6a7420c407397e4210c78598e2d4` |
| `E3-prova-bloqueio.txt` | `e67bfee66a65d2cf64a6b1919b4a48e7a60d51809a6beafed844f8a03a66b38a` |
| `E4-prova-desbloqueio-652.txt` | `37f3191e9c743f16cb273cd2f7c9ff1b886004fb36f96fea0c2bc7da0c28e175` |
| `E5-config-final.xml.txt` | `3752b238490fc4287bfa1fead04799de46432cc95a4602cede0b16f86ea20e7d` |

## O que aprendi

- Correlacionar rede, host e integridade é o que transforma alertas soltos numa narrativa de incidente defensável.
- Preservar evidências com hash **antes** de conter é indispensável para a cadeia de custódia.
- O baseline de hash da página provou tanto a adulteração quanto a recuperação.
- Isolamento comprovado e snapshots são pré-requisito para ensaiar ataques com segurança.
- Uma regra de correlação "no papel" pode estar quebrada por um detalhe de dados: aqui, o mesmo IP chegava com nomes de campo diferentes de cada fonte. Só o teste revelou isso.
- Um teste sem controle negativo não prova nada. Mostrar que a regra **não** dispara sem o scan é tão importante quanto mostrar que ela dispara com ele.

## Arquivos

| Arquivo | SHA-256 |
|---------|---------|
| `relatorio/relatorio-blue-team.pdf` | `2a279564b00271dd8e1b87d808e2e841df940962640ae41284287914de25de4d` |
| `evidencias/evidencias-alvo-20260918T004226Z.tar.gz` | `11841bc0179d919de67b0870ec0e9af53dd49935eb7507c8979022782f12d9a8` |
| `evidencias/evidencias-siem-20260918T004533Z.tar.gz` | `4eadbc6c12bcd2be01d3ad93f86c99db3a81d83bdba3113f800f72b33e32e1cf` |
| `video/gravacao-blue-team.mp4` | `4cf5c094a308762c4d0b1ed0ae6261e2d361c83e8a4fe642517277b740f48e8e` |
