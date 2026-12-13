# Entrega — Infra 2: VM da loja no Brasil

**Status:** Decidida em 13/12/2026, aguardando o aluguel da VM.
**Repositórios:** `e-commerce-backend` (scripts de `deploy/dev` e documentação) e `e-commerce-frontend` (variáveis do ambiente `dev` no GitHub).

## 1. Contexto

Em 13/12/2026, ao ligar o sandbox do Melhor Envio no ambiente de testes (Fase 3, fatia 3.3), a API não conseguiu cotar. O firewall do Melhor Envio responde `403` com a página "Acesso bloqueado (E-WAF-0003) — Dispositivo bloqueado" para **qualquer** chamada vinda da VM, mesmo sem token. A VM atual (Contabo `vmi2989784`, `157.173.113.54`) fica na **França**. Do PC da equipe, no Brasil, a mesma chamada passa, e a cotação real funcionou com o mesmo token (Fase 3 §8, "3.3 — Sandbox do Melhor Envio").

O arquivo 18 §7 já preferia a região São Paulo, por latência. Agora há um motivo mais forte: **fora do Brasil, a loja não cota frete** e cai sempre nos valores de contingência. A Contabo não tem datacenter no Brasil (regiões em dezembro de 2026: EUA, Reino Unido, Europa, Ásia e Austrália).

## 2. Decisão

| # | Decisão | Por quê |
|---|---------|---------|
| I2-1 | **A loja passa para uma VM própria em São Paulo**, de outro provedor | O Melhor Envio bloqueia o IP da VM na França; a VM em São Paulo também melhora a latência para as clientes e para o Google |
| I2-2 | **Primeiro uso: o ambiente de testes atual** (o mesmo `deploy/dev`, com Tailscale, Mailpit ou Resend, sandbox do Mercado Pago e do Melhor Envio) | Fecha a 3.3 no lugar onde a loja vai ficar, sem esperar o domínio |
| I2-3 | **A mesma VM recebe staging e produção na 6.5** (P13 da Fase 6: staging na VM de produção) | Uma VM só para a loja, como manda o T07 |
| I2-4 | **A VM da Contabo continua ligada até a nova ser validada** (§6, C1 a C8). Depois, decide-se se é cancelada | Volta garantida se algo der errado na troca; as aplicações paradas nela (`vm-contabo-aplicacoes.md`) não dependem da loja |
| I2-5 | **Antes de qualquer configuração, testar se o Melhor Envio aceita o IP novo** (C1) | É o motivo da troca. Se o IP também for bloqueado, a VM pode ser trocada ainda no período de teste ou de reembolso do provedor |

## 3. Requisitos da VM

| Item | Mínimo | Observação |
|------|--------|------------|
| Região | **São Paulo (Brasil)** | Obrigatório: é o que destrava o frete |
| CPU e memória | 2 vCPU e **4 GB** só para a produção (arquivo 18 §7) | Com testes, staging e produção juntos na 6.5, prefira **4 vCPU e 8 GB** |
| Disco | 80 GB SSD/NVMe | Imagens Docker, banco, fotos do RustFS e backups locais |
| Sistema | Ubuntu Server LTS (o mesmo da VM atual) | O `bootstrap.sh` usa `apt`, `ufw`, `fail2ban` e `unattended-upgrades` |
| Rede | IPv4 público fixo | Usado no DNS do ambiente de testes e liberado no SSH |
| Acesso de emergência | Console pelo painel do provedor (VNC ou equivalente) | Substitui o VNC da Contabo no README |
| Snapshot | Disponível no painel | O passo 1 da preparação pede um antes do bootstrap |

## 4. Escopo

1. **Alugar e conferir:** VM em São Paulo; testar o Melhor Envio pelo IP novo (C1) antes de qualquer outra coisa.
2. **Preparar:** snapshot e `bootstrap.sh` (README de `deploy/dev`, "Preparar a VM"), com `TS_HOSTNAME=mo-sp` para não colidir com a `mo-dev` da Contabo na rede privada. A conta e a política do Tailscale já existem desde a Infra 1: a VM nova só entra na mesma rede. Numa VM limpa não há nginx: sem o ambiente `loja-teste`, rode o bootstrap sem `UFW_ALLOW`.
3. **Trocar o destino do deploy:** no GitHub, ambiente `dev` dos dois repositórios, trocar `DEPLOY_SSH_KEY`, `DEPLOY_KNOWN_HOSTS`, `STORE_URL` e `API_URL` pelos da VM nova. A partir daí, cada push na `main` publica na VM nova e a Contabo para de receber versões.
4. **Segredos e serviços externos no `.env` da VM nova:** os do ambiente de testes (README, "Ambiente de testes da equipe"), Mercado Pago (README, "Pagamentos com o Mercado Pago") e Melhor Envio (README, "Frete com o Melhor Envio"). Os segredos são gerados de novo, não copiados da VM antiga.
5. **Endereços que mudam:**
   - DNS da GoDaddy: registros `A` de `loja-teste` e `api-loja-teste` com o IP novo; na VM nova, instalar `nginx` e `certbot` (`apt install nginx certbot python3-certbot-nginx`), rodar o bootstrap com `UFW_ALLOW="80/tcp 443/tcp"` e emitir o certificado de novo (README, "Ambiente de testes da equipe");
   - Webhook do Mercado Pago: a URL do Funnel muda com o nome da VM (`https://mo-sp.<rede>.ts.net:10000/...`); atualizar no painel de desenvolvedores.
6. **Dados:** o ambiente de testes pode começar com o banco do zero. Se a equipe quiser manter produtos e fotos já cadastrados, levar o último backup da Contabo (`mo-backup`) e restaurar com `mo-restore`; as fotos do RustFS vão à parte (§8).
7. **Fechar a 3.3 na VM nova:** configurações de frete no painel (CEP de origem real) e C11, C13 e C14 da Fase 3.

## 5. Fora do escopo

- Domínio próprio, Cloudflare, staging e produção: continuam na 6.5, agora já sabendo onde ficam.
- Migrar as aplicações paradas na Contabo (GermanyMate, Painting Company, Cliently).
- Cancelar a Contabo: decisão depois de C8.

## 6. O que depende de você

| # | O que | Quando |
|---|--------|--------|
| 1 | Escolher o provedor e alugar a VM em São Paulo (§3) | Início |
| 2 | Rodar o teste do C1 logo depois de receber o acesso, e me mandar o resultado | Antes de qualquer configuração |
| 3 | Snapshot, Tailscale e bootstrap (passos do README) | Depois do C1 |
| 4 | Trocar os segredos e as variáveis do ambiente `dev` no GitHub | Depois do bootstrap |
| 5 | DNS na GoDaddy e URL do webhook no Mercado Pago | Depois do primeiro deploy |
| 6 | Token do Melhor Envio no `.env` da VM nova (o mesmo do sandbox) | Antes do C11 |

Os segredos vão direto para o `.env` da VM, **nunca para o chat nem para prints**.

## 7. Como validar

| # | O que fazer | O esperado |
|---|-------------|------------|
| C1 | Na VM nova, antes de tudo: `curl -s -o /dev/null -w "HTTP %{http_code}\n" -A "teste" https://sandbox.melhorenvio.com.br/api/v2/me` e `curl -s https://ipinfo.io/country` | `302` ou `401` (não `403`) e país `BR` |
| C2 | Bootstrap completo | Endereços, segredos e chave de deploy mostrados no fim; SSH, firewall e fail2ban como na Infra 1 |
| C3 | Push na `main` do backend e depois do frontend | Deploy na VM nova, saudável em 2 minutos; a Contabo não recebe nada |
| C4 | Loja, painel e Mailpit pelo Tailscale (`https://mo-sp.<rede>.ts.net`) | Abrem com HTTPS |
| C5 | Ambiente de testes (`loja-teste`), se for ligado | Abre pelo domínio com certificado válido |
| C6 | Compra com PIX e com cartão no sandbox do Mercado Pago | Pedido pago pelo webhook, sem esperar a reconciliação |
| C7 | Cotação na loja (C11 da Fase 3) | PAC e SEDEX com preço real do Melhor Envio, não os de contingência |
| C8 | Backup e restauração (`mo-backup`, `mo-restore`) | Funcionam na VM nova |

## 8. Riscos e pontos de atenção

| Risco | Tratamento |
|-------|------------|
| O IP novo também ser bloqueado pelo Melhor Envio (IP de datacenter, mesmo no Brasil) | C1 antes de qualquer configuração. Se der `403`, abrir chamado no Melhor Envio com o IP e o país, ou trocar de VM no período de teste |
| Dois deploys ao mesmo tempo durante a troca | Trocar os segredos do GitHub dos dois repositórios de uma vez, antes do próximo push |
| A VM antiga continuar exposta com segredos de sandbox | Depois de C8, apagar o token do Melhor Envio e as credenciais do Mercado Pago do `.env` da Contabo, ou desligar o ambiente lá |
| Fotos do RustFS não vêm no backup do banco | Se os produtos forem levados, copiar o volume `mo-dev_rustfsdata` ou cadastrar as fotos de novo |
| Webhook do Mercado Pago apontando para a VM antiga | Passo 5 do §4; o sintoma é pagamento aprovado sem o pedido mudar (README, tabela de problemas) |

## 9. Situação

| Etapa | Situação |
|-------|----------|
| Decisão | ✅ 13/12/2026 |
| Aluguel da VM | ⏳ |
| C1 a C8 | ⏳ |
