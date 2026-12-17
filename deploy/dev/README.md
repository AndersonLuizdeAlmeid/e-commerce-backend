# Ambiente de desenvolvimento na VM

Loja, API e banco numa VM compartilhada, acessíveis só pela rede privada do Tailscale. Plano, decisões e validação em
[specs/entregas/infra-1-ambiente-dev.md](../../specs/entregas/infra-1-ambiente-dev.md); visão geral dos ambientes no
[arquivo 18](../../specs/18-devops-ambiente.md).

> **Mudança de VM (Infra 2, decidida em 13/12/2026):** o ambiente sai da VM da Contabo na França (`mo-dev`,
> `157.173.113.54`) para uma VM própria da loja em **São Paulo** (`mo-sp`), porque o Melhor Envio bloqueia IP de fora
> do Brasil. Plano e checklist em [specs/entregas/infra-2-vm-brasil.md](../../specs/entregas/infra-2-vm-brasil.md).
> Os passos abaixo valem para as duas; onde muda algo, está indicado.

| Arquivo | Para quê |
|---------|----------|
| `bootstrap.sh` | Prepara a VM. Roda como root e pode rodar de novo |
| `compose.yml` | Os serviços do ambiente (projeto `mo-dev`) |
| `mo-deploy.sh` | Único comando que a chave de deploy executa (`/usr/local/bin/mo-deploy`) |
| `mo-compose.sh` | Docker Compose do ambiente com os segredos e as versões no ar (`mo-compose`, só root) |
| `mo-backup.sh` | Backup diário do banco às 03:30, 7 dias (`/usr/local/bin/mo-backup`) |
| `mo-restore.sh` | Restaura um backup com segurança (`mo-restore`, só root) |
| `tailscale-policy.hujson` | Política da rede privada |

Os comandos abaixo são para rodar **na VM, como root**: pelo SSH de sempre (`ssh root@IP-PÚBLICO` ou, com o Tailscale
ligado, `ssh root@mo-dev`, ou `ssh root@mo-sp` na VM do Brasil) ou pelo console do provedor (VNC, no caso da Contabo).

## Preparar a VM (uma vez)

0. **Só na VM do Brasil (Infra 2), antes de tudo:** conferir que o Melhor Envio aceita o IP novo. Se der `403`, pare
   aqui (Infra 2 §8):

   ```bash
   curl -s -o /dev/null -w "HTTP %{http_code}\n" -A "teste" https://sandbox.melhorenvio.com.br/api/v2/me   # 302 ou 401 = passa
   curl -s https://ipinfo.io/country                                                                          # BR
   ```

1. **Snapshot** da VM no painel do provedor.
2. **Tailscale:** criar a conta (plano pessoal), instalar no seu PC e entrar com a mesma conta.
3. No painel do Tailscale:
   - **Access controls:** colar `tailscale-policy.hujson` no lugar da política padrão e salvar.
   - **DNS:** confirmar que o **MagicDNS** está ligado e ligar **HTTPS Certificates**.
4. Na VM, como root:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/AndersonLuizdeAlmeid/e-commerce-backend/main/deploy/dev/bootstrap.sh -o /root/bootstrap.sh
   UFW_ALLOW="80/tcp 443/tcp" bash /root/bootstrap.sh
   ```

   Na VM do Brasil, com outro nome na rede privada, para não colidir com a `mo-dev` da Contabo enquanto ela existir:
   `TS_HOSTNAME=mo-sp UFW_ALLOW="80/tcp 443/tcp" bash /root/bootstrap.sh`. Os endereços passam a ser
   `https://mo-sp.<sua-rede>.ts.net` e devem ir para `STORE_URL` e `API_URL` no GitHub (passo 5).

   `UFW_ALLOW` lista as portas de programas que rodam fora do Docker e devem continuar públicas (nesta VM, o nginx
   nas 80 e 443). Sem isso, o script não liga o firewall para não derrubá-los.

   O script para no passo do Tailscale e mostra um link: abra no navegador e aprove a VM. No fim ele mostra os
   endereços, as variáveis e os segredos para o GitHub. **A chave de deploy aparece só nessa hora.**
5. No GitHub, ambiente `dev` dos dois repositórios (restrito à `main`):
   - Segredos `DEPLOY_SSH_KEY` (a chave mostrada pelo script, da linha `BEGIN` até a `END`), `DEPLOY_KNOWN_HOSTS`,
     `TS_OAUTH_CLIENT_ID` e `TS_OAUTH_SECRET` (credencial OAuth do Tailscale só com Auth Keys de escrita e `tag:ci`).
   - No frontend, também as variáveis `STORE_URL` (`https://mo-dev.<sua-rede>.ts.net`) e `API_URL` (o mesmo endereço
     com `:8443`), **um endereço em cada**. O CI recusa valor fora desse formato antes do build.
6. Merge na `main` do backend e depois do frontend: o primeiro deploy sobe o banco e a API, e a loja só depois deles.
7. Trocar a **senha do console** do provedor (VNC, na Contabo) por uma forte e guardá-la: é o acesso de emergência.

Na troca para a VM do Brasil, os segredos do passo 5 substituem os da Contabo nos **dois** repositórios antes do próximo
push: a partir daí, a Contabo não recebe mais versões.

## No dia a dia

| Tarefa | Como |
|--------|------|
| Abrir a loja | `https://mo-dev.<sua-rede>.ts.net` com o Tailscale ligado no aparelho |
| Painel | `/admin` na loja. Login: `grep ADMIN_ /opt/mo/.env` |
| E-mails | Todos caem no Mailpit, `https://mo-dev.<sua-rede>.ts.net:8025`; nenhum sai para a internet |
| Publicar uma versão | Push na `main`. O CI testa, publica as imagens e o job `deploy` sobe na VM; se a versão nova não ficar saudável em 2 minutos, a anterior volta sozinha e o job fica vermelho. Mudança que mexe nos dois lados: backend primeiro |
| Versão no ar | `cat /opt/mo/state/images.env`; histórico de deploys e restaurações em `/opt/mo/state/history.log` |
| Situação dos serviços | `mo-compose ps` |
| Logs | `mo-compose logs -f --tail 100 api` (ou `web`, `postgres`, `migrator`) |
| Rodar as migrations | Rodam sozinhas em cada deploy do backend. À mão: `mo-compose run --rm migrator` |
| Banco pelo DBeaver | Conexão com túnel SSH para `mo-dev` (Tailscale ligado), banco em `127.0.0.1:3104`, usuário `ecommerce`, senha em `POSTGRES_PASSWORD` do `/opt/mo/.env` |
| Aplicar mudanças do `bootstrap.sh` ou dos scripts `mo-*` | Baixar de novo e rodar o `bootstrap.sh` (passo 4): os scripts instalados vêm da `main` |

## Ambiente de testes da equipe

A mesma VM vira o ambiente de testes da equipe interna, aberto pelo navegador sem Tailscale:

| | Desenvolvimento (padrão) | Testes da equipe |
|---|---|---|
| `MO_ENVIRONMENT` | `Development` | `Staging` |
| Banco | Com peças, categorias e fotos de exemplo | Vazio: só a conta da administradora. Os donos da loja cadastram tudo pelo painel |
| E-mail | Mailpit (ninguém recebe) | Resend, de verdade, para confirmar o cadastro e acompanhar os pedidos |
| Endereço | `https://mo-dev.<rede>.ts.net`, só pelo Tailscale | `https://loja-teste.contrax.one` e `https://api-loja-teste.contrax.one`, pelo nginx da VM |
| Loja | Sem faixa | Faixa "Ambiente de testes" no topo e nada indexado pelos buscadores (`STORE_ENV=staging`) |
| Pagamento e frete | Simulados | Simulados até as credenciais de sandbox entrarem no `.env` (seção abaixo) |

### Ligar

1. **DNS (GoDaddy):** registros `A` de `loja-teste` e `api-loja-teste` apontando para o IP público da VM (Contabo:
   `157.173.113.54`; na VM do Brasil, o IP novo).
2. **Resend:** domínio `contrax.one` verificado (SPF e DKIM no DNS) e uma API key só com permissão de envio.
3. **`.env` da VM** (`/opt/mo/.env`, como root), colando os valores direto no arquivo:

   ```
   MO_ENVIRONMENT=Staging
   STORE_URL=https://loja-teste.contrax.one
   EMAIL_PROVIDER=Resend
   RESEND_API_KEY=re_...
   EMAIL_FROM_ADDRESS=nao-responda@contrax.one
   EMAIL_FROM_NAME=MO (testes)
   EMAIL_STORE_ADDRESS=...        # para onde vai o aviso de pedido novo
   OPS_ALERT_EMAIL=...            # para onde vão os alertas da operação
   ```

   O `bootstrap.sh` reescreve `STORE_URL` com o endereço do Tailscale: depois de rodá-lo de novo, volte esta linha.
4. **nginx:** `nginx-teste.conf` em `/etc/nginx/sites-available/mo-teste`, link em `sites-enabled`, `nginx -t`,
   `systemctl reload nginx` e `certbot --nginx -d loja-teste.contrax.one -d api-loja-teste.contrax.one`. Em seguida, troque
   os `listen 443 ssl` que o certbot criou por `listen 157.173.113.54:443 ssl` e apague os `listen [::]:443`: a 443 do IP
   do Tailscale é do `tailscale serve` (detalhe no começo do `nginx-teste.conf`).
5. **GitHub, ambiente `dev` do frontend:** variáveis `STORE_URL=https://loja-teste.contrax.one`,
   `API_URL=https://api-loja-teste.contrax.one` e `STORE_ENV=staging`. Os endereços ficam gravados no build da loja,
   então a loja só muda no próximo deploy dela.
6. **Banco do zero**, sem os dados de exemplo (apaga pedidos, clientes e fotos do ambiente):

   ```bash
   mo-backup                                   # por garantia
   mo-compose down
   docker volume rm mo-dev_pgdata mo-dev_rustfsdata
   mo-compose up -d                            # o migrator recria o banco e a API cria a administradora
   ```

7. Entrar no painel (`/admin`) com `grep ADMIN_ /opt/mo/.env` e preencher **Configurações de frete** (CEP de origem,
   caixa padrão, prazo de manuseio e preços de contingência) antes das primeiras compras.

Para voltar ao desenvolvimento, apague as linhas acima do `.env`, volte as variáveis do GitHub e recrie o banco.

## Pagamentos com o Mercado Pago (Fase 4.3)

Sem configuração nenhuma, a API usa a plataforma falsa: o PIX aparece e a tela mostra "Simular pagamento aprovado".
Para usar o sandbox do Mercado Pago:

0. **Aplicação do tipo certo** (painel de desenvolvedores → sua aplicação → Editar aplicação → Solução integrada).
   Tipo de solução **Checkout Transparente** e Tipo de API **API de Pagamentos**. A integração chama `POST /v1/payments`;
   com **API de Orders**, as credenciais de teste vêm como `APP_USR-...`, não valem para `/v1/payments` e todo pagamento
   volta recusado com `Unauthorized use of live credentials` (código 7). Depois de trocar o tipo, copie as credenciais
   de novo: elas mudam.
1. **Credenciais de teste** (sua aplicação → Credenciais → aba **Teste**). As duas começam com **`TEST-`** e saem da
   mesma tela: Public Key e Access Token formam um par, e misturar pares quebra o pagamento. Não precisa de conta de
   teste (compradora): o pagamento sai com a conta normal da loja e um cartão de teste. Na VM, edite `/opt/mo/.env`
   como root e acrescente as linhas abaixo, colando os valores **direto no arquivo** (não mande print nem cole no chat):

   ```
   PAYMENTS_PROVIDER=MercadoPago
   MERCADOPAGO_ACCESS_TOKEN=TEST-...
   MERCADOPAGO_WEBHOOK_SECRET=...
   MERCADOPAGO_PUBLIC_KEY=TEST-...
   ```

   Depois, `mo-compose up -d api web` (a API só lê o token ao subir). A chave pública é a única que a loja usa (no
   formulário do cartão). Para conferir sem mostrar os segredos (início, tamanho e fim; a assinatura fica oculta):

   ```bash
   awk '/^(MERCADOPAGO_|PAYMENTS_)/{k=substr($0,1,index($0,"=")-1); v=substr($0,index($0,"=")+1); print NR": "k"  inicio="substr(v,1,5)"  tamanho="length(v)"  fim="(k ~ /SECRET/ ? "(oculto)" : substr(v,length(v)-5))}' /opt/mo/.env
   docker inspect mo-dev-api-1 --format '{{range .Config.Env}}{{println .}}{{end}}' | grep AccessToken | tail -c 7
   ```

   Uma linha por variável, token e chave começando com `TEST-`, e o fim do segundo comando igual ao do Access Token
   no painel (se não for, a API está com a configuração antiga: recrie com `mo-compose up -d api web`).
2. **Webhook pela internet, só no caminho dele.** Cole a política nova (`tailscale-policy.hujson`, que libera o
   Funnel só para a VM) e rode na VM:

   ```
   tailscale funnel --bg --https=10000 --set-path=/api/v1/webhooks/payments http://127.0.0.1:3101/api/v1/webhooks/payments
   tailscale funnel status
   ```

   A URL pública é `https://<nome-da-vm>.<sua-rede>.ts.net:10000/api/v1/webhooks/payments/mercadopago`. Confira com
   `curl -i -X POST` nela: sem assinatura a resposta é `401`, e qualquer outro caminho da porta 10000 dá `404`.
3. **Cadastrar a URL no Mercado Pago** (aplicação → Configuração de webhooks → aba **Teste**), marcar **só o evento
   Pagamentos** e salvar. Os outros eventos (reclamações, contestações, Card Updater...) a loja não usa: chegam,
   viram ruído e alguns aparecem como erro no painel.

   **Assinatura secreta: use a da aba Produção**, mesmo testando. O Mercado Pago assina os avisos de teste com ela; a
   da aba Teste não confere e todo aviso volta `401` (visto em 11/12/2026). Ela vai no `MERCADOPAGO_WEBHOOK_SECRET`
   do passo 1, seguido de `mo-compose up -d api`. Não cobra nada: só confere a origem do aviso, a cobrança depende do
   Access Token `TEST-`, e a API consulta o pagamento no Mercado Pago antes de confirmar o pedido. Como é a mesma que
   vai valer no lançamento, trate como segredo (sem print, sem chat).

   Para conferir no painel: aplicação → **Webhooks** mostra cada entrega com o status que a API devolveu (`200`
   entregue, `401` assinatura recusada).

Sem o passo 2, os pagamentos continuam sendo confirmados pela reconciliação, que consulta os pendentes a cada 5 minutos.

### Testar com cartão

Cartão de teste do Mercado Pago, por exemplo Mastercard `5031 4332 1540 6351` (ou `5480 8328 0103 3311`), CVV `123`,
validade `11/30`, CPF `123.456.789-09`. O **nome do titular** decide o resultado: `APRO` aprovado, `CONT` pendente,
`OTHE` recusado, `FUND` sem saldo, `SECU` CVV inválido. O PIX gera QR de verdade, mas no sandbox não há como pagá-lo:
ele fica pendente.

### Quando o pagamento falha

A loja mostra só uma mensagem genérica; o motivo está no log da API, que grava a resposta inteira do Mercado Pago (sem
token):

```bash
docker logs mo-dev-api-1 --since 2h 2>&1 | grep -iE "Mercado Pago respondeu|Falha ao falar com o Mercado Pago" | tail -n 5
```

O `docker logs` só mostra o container atual: se a API foi recriada depois do erro, tente o pagamento de novo antes.

| Na loja (resposta da API) | No log | Causa provável |
|---|---|---|
| 422 "O Mercado Pago recusou o pagamento" | `respondeu 401` com `Unauthorized use of live credentials` (código 7) | Aplicação com **API de Orders** ou credenciais `APP_USR-...`: passo 0 |
| 422 | outro 4xx (token de cartão inválido, `payment_method_id`) | Public Key e Access Token de pares diferentes: passo 1 |
| 503 "Não foi possível falar com o Mercado Pago" | `respondeu 5xx` ou `Falha ao falar` | Mercado Pago fora do ar, tempo limite, ou par de credenciais desencontrado logo depois de trocá-las |
| Pagamento aprovado, mas o pedido demora até 5 min; no painel, entregas `401` | `Webhook do Mercado Pago recusado` ou `Assinatura do webhook não confere` | Assinatura da aba **Teste** no `.env` (tem que ser a da **Produção**), assinatura trocada sem recriar a API, ou Funnel parado: passos 2 e 3 |

Para tirar a dúvida da assinatura sem mexer no `.env`, crie na VM um script que captura o próximo aviso (só a URL,
`x-signature` e `x-request-id`, na porta local da API) e confere uma assinatura digitada escondida:

```bash
cat > /root/mp-webhook-check.sh <<'SCRIPT'
#!/usr/bin/env bash
# Confere a assinatura do próximo webhook do Mercado Pago. Não grava segredo nem token.
command -v tcpdump >/dev/null || apt-get install -y tcpdump
read -rsp "Assinatura para testar (Enter = usar a do .env): " SECRET; echo
[ -z "$SECRET" ] && SECRET=$(grep '^MERCADOPAGO_WEBHOOK_SECRET=' /opt/mo/.env | cut -d= -f2-)
echo "Esperando o aviso (até 5 min)... faça uma compra de teste agora (cartão, nome APRO)."
F=$(mktemp)
timeout 300 tcpdump -l -i lo -A -s 0 'tcp dst port 3101' 2>/dev/null \
  | grep --line-buffered -aiE 'POST /api/v1/webhooks/payments|^x-signature:|^x-request-id:' | head -n 3 > "$F"
DATA_ID=$(grep -aoP 'data\.id=\K[0-9A-Za-z]+' "$F" | head -1)
REQUEST_ID=$(grep -ai '^x-request-id:' "$F" | head -1 | cut -d: -f2- | tr -d ' \r')
SIG=$(grep -ai '^x-signature:' "$F" | head -1 | cut -d: -f2- | tr -d ' \r'); rm -f "$F"
TS=$(echo "$SIG" | tr ',' '\n' | grep '^ts=' | cut -d= -f2); V1=$(echo "$SIG" | tr ',' '\n' | grep '^v1=' | cut -d= -f2)
[ -z "$V1" ] && { echo "Nenhum aviso capturado."; exit 1; }
echo "data.id=$DATA_ID ts=$TS"
h=$(printf '%s' "id:$DATA_ID;request-id:$REQUEST_ID;ts:$TS;" | openssl dgst -sha256 -hmac "$SECRET" | awk '{print $NF}')
[ "$h" = "$V1" ] && echo "BATE: é esta a assinatura certa." || echo "NAO BATE: o Mercado Pago assina com outra chave."
SCRIPT
chmod +x /root/mp-webhook-check.sh && /root/mp-webhook-check.sh
```

## Frete com o Melhor Envio (Fase 3.3)

Sem configuração nenhuma, a API usa o frete simulado. Para usar o sandbox do Melhor Envio:

1. **Token** (sandbox.melhorenvio.com.br → Integrações → Permissões de acesso → Gerar novo token), com o escopo
   `shipping-calculate`. Ele só aparece uma vez.
2. **`.env` da VM**, sem o token aparecer na tela:

   ```bash
   read -rsp "Token do Melhor Envio: " T; echo
   read -rp  "E-mail de contato técnico: " E
   printf '\nSHIPPING_PROVIDER=MelhorEnvio\nMELHORENVIO_TOKEN=%s\nMELHORENVIO_USER_AGENT=MO Loja (%s)\n' "$T" "$E" >> /opt/mo/.env
   unset T
   mo-compose up -d api                        # a API só lê o token ao subir
   ```

3. No painel, **Configurações de frete** com o CEP de origem real, e peso e medidas nas peças.

**A VM da Contabo (França) é bloqueada pelo firewall do Melhor Envio** (visto em 13/12/2026): qualquer chamada, mesmo
sem token, volta `403` com "Acesso bloqueado (E-WAF-0003)", e a loja cai no frete de contingência. Por isso a loja vai
para a VM de São Paulo (Infra 2). Para conferir uma VM:

```bash
curl -s -o /dev/null -w "HTTP %{http_code}\n" -A "teste" https://sandbox.melhorenvio.com.br/api/v2/me   # 403 = bloqueado; 302 ou 401 = passa
```

Do Brasil a chamada passa. Enquanto a loja estiver na Contabo, a cotação real só pode ser conferida por fora dela, de
um computador no Brasil.

## Backup e restauração

O `mo-backup` roda todo dia às 03:30 e guarda 7 dias em `/opt/mo/backups`. Cobre **só o banco**: as fotos enviadas pelo
painel ficam no volume do RustFS e não entram no backup (aceitável com dados de exemplo).

```bash
mo-backup                                   # backup agora; mostra o arquivo criado
mo-restore                                  # lista os backups
mo-restore ecommerce-20261108-0330.dump     # restaura
```

O `mo-restore` primeiro guarda o estado atual num backup novo, então para a API e a loja, restaura numa transação só
(se der erro, o banco fica como estava), roda as migrations que o backup não tiver e sobe tudo de novo, com a loja
sem cache de páginas. Espera um deploy em andamento terminar. Se a API não voltar saudável, ele avisa qual arquivo
restaurar para desfazer.

## API com privilégio mínimo no banco (Fase 6.2)

A API pode entrar no banco com o papel `mo_app`, que só lê e grava dados: nada de criar, alterar ou apagar tabela, nem
de mexer no registro das migrations. Quem cria o papel e dá as permissões é o migrator, a cada deploy do backend. Para
ligar numa VM que já existia, rode o bootstrap de novo (ele só acrescenta `DB_APP_USER` e `DB_APP_PASSWORD` ao `.env`,
sem mexer nos outros segredos):

```bash
sudo UFW_ALLOW="80/tcp 443/tcp" bash /root/bootstrap.sh
```

Vale a partir do próximo deploy do backend (ou de `mo-compose up -d migrator api`). Sem as duas variáveis, tudo segue
como antes, com a API usando o usuário dono. Para conferir:
`docker exec mo-dev-postgres-1 psql -U ecommerce -tAc "SELECT usename, count(*) FROM pg_stat_activity WHERE usename IS NOT NULL GROUP BY 1"`.

## Trocar um segredo

Os segredos ficam em `/opt/mo/.env` (só o root lê). Para trocar um, gere um valor novo com `openssl rand -hex 32`, edite
o arquivo e rode `mo-compose up -d`: o Compose recria só os serviços que usam aquele valor.

| Segredo | Efeito da troca |
|---------|-----------------|
| `JWT_SIGNING_KEY` | Todo mundo é deslogado, inclusive do painel |
| `REVALIDATE_SECRET`, `INTERNAL_KEY` | Nenhum: API e loja são recriadas juntas |
| `ADMIN_PASSWORD` | Nenhum: só é usado para criar o admin quando não existe nenhum. Troque a senha pelo "Esqueci minha senha" (o e-mail chega no Mailpit) |
| `DB_APP_PASSWORD` | Nenhum: o migrator troca a senha do `mo_app` no próximo `mo-compose up -d migrator api` |
| `POSTGRES_PASSWORD` | Só vale na criação do banco. Troque primeiro no banco, depois no arquivo: `docker exec -it mo-dev-postgres-1 psql -U ecommerce -c '\password ecommerce'`, digite a senha nova, coloque a mesma no `.env` e rode `mo-compose up -d` |
| Chave de deploy | `UFW_ALLOW="80/tcp 443/tcp" bash /root/bootstrap.sh --new-deploy-key` e atualizar `DEPLOY_SSH_KEY` nos dois repositórios. A antiga para de valer na hora |

Os segredos do GitHub (`TS_OAUTH_*`) são trocados no painel do Tailscale (nova credencial OAuth) e no ambiente `dev`
dos dois repositórios.

## Se perder o acesso

O SSH público continua aberto. Se ele falhar (chave perdida, configuração errada), entre pelo **VNC** do painel da
Contabo como root e:

- desfaça o endurecimento do SSH: `rm /etc/ssh/sshd_config.d/10-mo.conf && systemctl reload ssh`;
- se o fail2ban bloqueou seu IP: `fail2ban-client set sshd unbanip SEU_IP`;
- se o firewall atrapalhar: `ufw disable`. Nada do Docker depende dele;
- se o Tailscale caiu: `tailscale up --hostname=mo-dev --advertise-tags=tag:mo-dev` e aprove pelo link, se pedir.
  Sem ele o deploy para, mas a loja continua no ar na VM.
