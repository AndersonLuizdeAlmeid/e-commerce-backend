# 19 — Roadmap

**Status:** Em revisão

Entregas incrementais em **fatias verticais**: cada fase vai do banco à tela e termina com testes verdes, deploy em staging e demonstração ao cliente.

**Banco incremental:** cada fase cria só as migrations das tabelas que usa. O DDL do arquivo 05 é a referência, não um script único a aplicar no início.

**Infraestrutura sob demanda:** peças transversais entram na primeira fase que precisa delas (rate limiter e Mailpit na Fase 2, Outbox e jobs na Fase 4, por exemplo), e não todas na Fase 0.

## Fase 0 — Esqueleto ponta a ponta ✅ (19/10/2026)
- Solution em Clean Architecture, `Directory.*.props`, `global.json`, `.editorconfig`, Dockerfile multi-stage, Docker Compose (Postgres + migrator + API), CI no GitHub Actions.
- Persistência: `NpgsqlDataSource`, Dapper, DbUp (`ECommerce.Migrator`) com seed de exemplo só em Development.
- Pipeline HTTP: ProblemDetails + `Result`, correlation id, Serilog, health checks (`live`/`ready`), OpenAPI + Scalar, CORS.
- Primeira fatia: `GET /catalog/categories` (RF-022) e `GET /catalog/categories/{slug}`.
- Testes: arquitetura (NetArchTest) e funcionais com Testcontainers + Respawn.
- Frontend: Next.js 16 + Tailwind, home e página de categoria renderizadas no servidor (ISR, metadata, canonical, 404 real), tipos gerados do OpenAPI, Vitest, CI.

## Fase 1 — Vitrine: catálogo com variações e SEO 🔎 (implementada em 20/10/2026, em validação)
> Objetivos, escopo e checklist de aceite: [entregas/fase-1-vitrine.md](entregas/fase-1-vitrine.md).
- Cores, tamanhos, produtos, **grade de variações** e imagens (leitura, RF-020, RF-021, RF-023), com dados de seed.
- SEO: metadata, JSON-LD, sitemap, robots, redirects 301, 410 para inativos.
- Cache HybridCache + `Cache-Control`/`ETag` nos endpoints públicos.
- *Antecipado da Fase 3:* só a tabela `inventory.stock_items` (saldo), porque a vitrine precisa mostrar "disponível sim/não" (RF-021 CA2). Movimentações e ajustes continuam na Fase 3.
- *Adiado:* redirect 301 de **categoria** (a tabela `slug_history` já aceita `Category`, mas slug de categoria só muda pelo admin, na Fase 2) e o feed do Merchant Center (Fase 6).
- Frontend: home, categoria com filtros, página de produto com seletor de cor/tamanho; Lighthouse CI.
- *Ordem trocada com a identidade (decisão de 19/10/2026): a vitrine é o que o cliente vê primeiro e o que mais pesa no SEO.*

## Fase 2 — Identidade, e-mails e admin de catálogo (dividida em 2A e 2B em 22/10/2026)
> **2A — Contas e e-mails** 🔎 implementada em 26/10/2026, em validação: [entregas/fase-2a-contas-e-emails.md](entregas/fase-2a-contas-e-emails.md). Antecipa o **Outbox** (era da Fase 4) para os e-mails de conta.
> **2B — Painel de catálogo e nova identidade**: implementada em 31/10/2026 e validada contra banco, API, bucket e container reais em 02/11/2026; faltam só as verificações com celular de verdade: [entregas/fase-2b-painel-de-catalogo.md](entregas/fase-2b-painel-de-catalogo.md).

- RF-001..009, RF-060: cadastro, login, refresh, logout, senha, **recuperação de senha e confirmação de e-mail**.
- `IEmailSender` + templates base + provedor escolhido (Mailpit em dev). Rate limiter (arquivo 11).
- Admin de catálogo (RF-050/051/056/057, RF-059), que depende da autenticação.
- Herdado da Fase 1: invalidação do HybridCache por tag após cada escrita do admin, revalidação sob demanda das páginas (`/api/revalidate`), `slug_history` preenchida ao trocar slug (produto **e** categoria) e domínio do CDN de imagens no `next.config` (depende da D06).
- Frontend: login, cadastro, recuperar senha, confirmar e-mail; admin de catálogo.

## Fase 3 — Estoque, carrinho e frete
> Planejada em 02/11/2026, em quatro fatias; **3.1 (estoque), 3.2 (sacola) e 3.4 (regras) implementadas e validadas**, faltando testes com aparelho real; **3.3 (cotação) implementada; token e resposta conferidos no sandbox em 13/12/2026, mas o Melhor Envio bloqueia o IP da VM (França). Fecha na VM do Brasil (Infra 2)**: [entregas/fase-3-estoque-sacola-e-frete.md](entregas/fase-3-estoque-sacola-e-frete.md).
- Estoque por variação (RF-052), carrinho + merge (RF-030/031).
- **Integração Correios** (ou agregador), regras de frete, simulador por CEP (RF-032, RF-058).
- Frontend: carrinho com frete; admin de estoque e regras de frete.

## Infra 1 — Ambiente de dev na VM ✅ (07–08/11/2026)
> Plano, decisões e validação: [entregas/infra-1-ambiente-dev.md](entregas/infra-1-ambiente-dev.md). Operação: `deploy/dev/README.md`.
- Push na `main` de cada repositório → testes → imagens no GHCR (Trivy, SBOM) → deploy automático na VM, com volta sozinha se a versão nova não ficar saudável.
- VM compartilhada endurecida (SSH, fail2ban, firewall, atualizações automáticas); loja, API e Mailpit só pela rede privada do Tailscale, com HTTPS.
- Backup diário do banco e restauração com um comando.
- *Fica para depois do domínio:* staging e produção em VM própria, Cloudflare, R2, Resend e alertas.

## Infra 2 — VM da loja no Brasil 📝 (decidida em 13/12/2026)
> Plano, requisitos e validação: [entregas/infra-2-vm-brasil.md](entregas/infra-2-vm-brasil.md).
- O Melhor Envio bloqueia o IP da VM na França (`E-WAF-0003`): a loja passa para uma VM própria em **São Paulo** (T14).
- Primeiro recebe o ambiente de testes atual (mesmo `deploy/dev`), para fechar a 3.3 com o frete real; na 6.5, recebe staging e produção.
- Primeiro passo depois do aluguel: conferir que o Melhor Envio aceita o IP novo, antes de qualquer configuração.
- A VM da Contabo continua ligada até a nova ser validada.

## Fase 4 — Checkout e pagamento
> 🔎 **Implementada em 08/11/2026** nas cinco fatias (endereços, pedido, PIX e webhook, cartão, estornos), validada com a plataforma falsa; falta o sandbox do Mercado Pago na VM e aprovar o visual: [entregas/fase-4-checkout-e-pagamento.md](entregas/fase-4-checkout-e-pagamento.md).
- Endereços (RF-007), checkout transacional (RF-040), **pagamento integrado PIX/cartão + webhook** (RF-044/045), cancelamento com estorno (RF-043).
- **Cancelamento automático em 48 h** e lembrete de 24 h (RF-046).
- E-mails de pedido (EM-04..EM-10).
- Testes de concorrência de estoque, webhooks duplicados/fora de ordem.
- Frontend: checkout completo, tela de pagamento PIX, meus pedidos.

## Fase 5 — Backoffice de pedidos e usuários
> 🔎 **Implementada em 15/11/2026** nas quatro fatias (pedidos, estornos pendentes, usuários, dashboard) e validada com banco, API em container, Mailpit e as telas; faltam aprovar as telas, o link de rastreio e o celular de verdade: [entregas/fase-5-backoffice.md](entregas/fase-5-backoffice.md).
- RF-053 (status, rastreio), RF-054 (usuários), RF-055 (dashboard), estornos pendentes.
- Frontend: telas admin correspondentes.

## Fase 6 — Endurecimento e lançamento
> 📝 **Planejada em 16/11/2026** em sete fatias (Outbox e alertas, segurança, LGPD e devolução, E2E e carga, produção e staging, Google, homologação); 6.1 a 6.4 começam sem o domínio. **6.1 implementada e validada em 16/11/2026** (testes, scripts por `psql` e API em container com Mailpit); **6.2 em 18/11/2026**, faltando o ZAP no staging; **6.3 em 20/11/2026**, com os textos legais em rascunho até chegarem os dados da loja; **feed da 6.6 em 20/11/2026**, faltando as contas do Google; **6.4 em 20/11/2026** (E2E e k6 prontos), faltando a primeira rodada no CI e o k6 na VM de produção: [entregas/fase-6-endurecimento-e-lancamento.md](entregas/fase-6-endurecimento-e-lancamento.md).
- Revisão de segurança, testes de carga (k6), E2E dos fluxos críticos, LGPD.
- **Homologação com pagamentos reais de baixo valor** em produção e estorno.
- Search Console, Merchant Center, SPF/DKIM/DMARC, backup, alertas.

## Pós-lançamento (backlog)
- Etiquetas de envio pela API e atualização automática de entrega pelo rastreio.
- Cupons e promoções, avaliações, 2FA para admin, e-mail marketing (com opt-in).
