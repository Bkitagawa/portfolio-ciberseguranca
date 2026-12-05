# Menor privilégio, firewall e análise de phishing

**Contexto:** Prática avaliada da disciplina de Cibersegurança (FGV, 2026). Três camadas de defesa num mesmo servidor: sistema operacional, perímetro de rede e fator humano.

**Ambiente:** Ubuntu Server em VM (VMware Workstation, rede NAT), com o host Windows atuando como cliente externo nos testes de firewall.

## 1. Menor privilégio no Linux

| Conta | Papel | Acesso |
|-------|-------|--------|
| `ana.souza` | Analista financeiro | Leitura e escrita em `/srv/financeiro` |
| `caio.lima` | Estagiário de TI | Vê a estrutura, não lê o conteúdo; pode só reiniciar e consultar o nginx via sudo |
| `svc_backup` | Conta de serviço | Shell `/usr/sbin/nologin`, sem sessão interativa |

- `/srv/financeiro` com dono `root`, grupo `financeiro`, modo **2770** (setgid faz arquivos novos herdarem o grupo).
- ACL dando ao estagiário apenas `r-x` no diretório.
- `sudo` restrito a dois comandos em `/etc/sudoers.d/`, validado com `visudo -c`, em vez de colocar o estagiário no grupo `sudo`.

**Validação por negação:** quatro testes (escrita e leitura negadas ao estagiário, leitura permitida à analista, login negado na conta de serviço). Um controle só está provado quando o acesso indevido falha.

## 2. Firewall com iptables

- Política padrão `INPUT DROP`: tudo negado, exceto o que é liberado de forma explícita.
- Regra de bloqueio de um IP específico **acima** das liberações de 80/443, porque o iptables para na primeira regra que casa.
- SSH liberado apenas para a estação administrativa.
- Teste antes e depois do bloqueio, com o mesmo comando e a mesma origem.
- Regra `LOG` com prefixo próprio antes do `DROP`, consultada com `journalctl -k`, e contador `pkts` como segunda evidência.

> Sem registro não existe resposta a incidente. O bloqueio protege o serviço, mas é o log que diz quem tentou, quando e de onde.

## 3. Análise de phishing

| E-mail | Técnica principal | Classificação |
|--------|-------------------|---------------|
| 1 | Marca como subdomínio de outro domínio, link com destino diferente do texto, anexo `.html`, urgência | Phishing de massa |
| 2 | Typosquatting (`rn` no lugar de `m`), sem link e sem anexo, texto limpo e personalizado, troca de dados bancários | BEC / fraude de fornecedor |

O e-mail 2 é o mais perigoso por não ter nada que um filtro técnico pegue. O controle eficaz é processo: verificação fora de banda para qualquer pedido de pagamento ou de mudança de conta.

## O que aprendi

- A ordem das regras faz parte do controle. Uma regra certa no lugar errado gera falsa sensação de segurança.
- Log é o controle mais subestimado.
- Engenharia social explora processo, não software.

## Uso de IA

Usei o Claude para estruturar o plano de execução, revisar a sintaxe do iptables e organizar a grade de phishing. Todos os comandos foram executados por mim, e as capturas são da minha própria execução.
