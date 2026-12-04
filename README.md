# Robô de Direct (estilo ManyChat) com Google Sheets

Responde direct e comentários do Instagram, e também Telegram e WhatsApp, usando palavra-chave. Tudo roda de graça com Google Apps Script, Google Sheets e GitHub Pages.

## Como funciona

    Instagram / Telegram / WhatsApp  ->  Webhook (Apps Script)  ->  lê regras na planilha  ->  responde pela API
                                                                  grava log na planilha
    Painel (GitHub Pages)  ->  JSONP  ->  Apps Script  ->  cria/edita/exclui regras e reels

O backend fica no Apps Script porque o GitHub Pages só serve arquivos estáticos e não recebe webhook. O painel (`index.html`) fica no GitHub Pages e o "cérebro" que recebe as mensagens fica no Apps Script.

## Estrutura do repositório

    robo-direct/
      index.html             painel (vai para o GitHub Pages)
      apps-script/Code.gs    backend (vai para o Apps Script)
      README.md

## Estrutura da planilha

Cinco abas, criadas automaticamente por `configurarPlanilha`:

| Aba | Para que serve |
|---|---|
| Contas | Seus perfis (id_conta, nome, plataforma, token, ativo). Um perfil por linha |
| Regras | Palavra-chave, mensagem, link de afiliado, loja, onde dispara |
| Posts | Link por reel: media_id do post -> link que será enviado |
| Logs | Histórico do que o robô recebeu e respondeu |
| Config | verify_token, senha_painel, resposta_padrao e modo_api |

Regra com conta `*` vale para todos os perfis. Regra com o nome de um perfil tem prioridade sobre as globais.

Na mensagem você pode usar `{link}` e `{loja}`. Palavras-chave aceitam várias separadas por vírgula, sem diferenciar maiúscula, acento ou pontuação.

## Ordem em que o robô decide o que responder

1. A pessoa está respondendo ao menu de lojas: envia o link da loja escolhida
2. Existe regra com palavra-chave: envia a resposta da regra
3. Existe link cadastrado para o reel: envia o link daquele reel
4. Nenhuma das anteriores: envia o menu numerado de lojas
5. Última opção: resposta padrão, no máximo 1 vez a cada 12h por pessoa

## Parte 1: Planilha e backend (15 min)

1. Crie uma planilha nova no Google Sheets (ex: "Robô de Direct").
2. Menu **Extensões > Apps Script**. Apague o conteúdo e cole o arquivo `apps-script/Code.gs`. Salve.
3. Na barra de funções escolha `configurarPlanilha` e clique em **Executar**. Autorize quando pedir. As cinco abas serão criadas.
4. Abra a aba **Config** e copie o `verify_token` e a `senha_painel`.
5. **Implantar > Nova implantação > tipo "App da Web"**:
   - Executar como: **Eu**
   - Quem pode acessar: **Qualquer pessoa**
6. Copie a **URL do app da Web** (termina em `/exec`). Sempre que mudar o código, faça **Gerenciar implantações > editar > Nova versão**, para a URL continuar a mesma.
7. Preencha a aba **Contas** com os IDs e tokens e troque `ativo` para `sim` nos perfis que quiser ligar.
8. Rode a função **`instalar`** uma vez. Ela cria o que faltar na planilha, liga a renovação automática dos tokens, inscreve cada perfil nos webhooks da Meta e registra os bots de Telegram. Rode de novo sempre que ativar um perfil novo.
9. Para testar a lógica sem a Meta, rode `testarRegra`. Ele mostra qual regra responderia.

## Parte 2: Painel no GitHub Pages (5 min)

1. Crie um repositório no GitHub (ex: `robo-direct`) e envie `index.html`, `apps-script/Code.gs` e `README.md`.
2. **Settings > Pages > Deploy from a branch > main / root**.
3. Abra `https://SEU-USUARIO.github.io/robo-direct/`, clique em **Conexão**, cole a URL `/exec` e a senha do painel.
4. Crie suas regras por ali (ou direto na aba Regras da planilha, dá no mesmo).

### O que tem em cada aba do painel

| Aba | O que faz |
|---|---|
| Regras | Criar, editar e excluir regras de palavra-chave |
| Reels e links | Cadastrar link por reel e descobrir os media_id dos últimos 25 posts |
| Contas | Ver os perfis conectados, sem exibir token |
| Atividade | Últimos 30 registros da aba Logs |

Dica: o repositório pode ser público, porque nenhum segredo fica nele. A URL e a senha ficam só no navegador (localStorage). Nunca coloque token no código nem no repositório.

## Parte 3: Instagram (a parte mais chata, é só burocracia da Meta)

Requisitos: cada perfil precisa ser conta **Profissional** (Empresa ou Criador).

1. Entre em https://developers.facebook.com/apps e crie um app do tipo **Business**.
2. No app, adicione o produto **Instagram** e escolha **API setup with Instagram login** (não precisa de página do Facebook).
3. Na seção de configuração, adicione seus perfis em **Generate access tokens**. Copie o **token** e o **ID da conta do Instagram** de cada um.
4. Na planilha, aba **Contas**, uma linha por perfil: `id_conta` = ID do Instagram, `nome`, `plataforma` = instagram, `token`, `ativo` = sim.
5. Ainda no app, em **Configure webhooks**:
   - Callback URL: a URL `/exec` do Apps Script
   - Verify token: o `verify_token` da aba Config
   - Clique em verificar e salvar, depois assine os campos **messages** e **comments**.
6. **Inscrição dos perfis nos webhooks:** é a função `instalar` (ou `ativarWebhooksInstagram`) que faz isso, chamando `POST /{id}/subscribed_apps?subscribed_fields=messages,comments` para cada perfil. O resultado aparece na aba Logs, e `{"success":true}` significa que deu certo.
7. **Modo Live:** segundo a documentação da Meta, o app precisa estar em modo **Live** para a Meta enviar os webhooks. Para o robô atender o público, o app também precisa passar pela **Revisão de app**, pedindo `instagram_business_manage_messages` e `instagram_business_manage_comments`. Enquanto isso não passa, o robô só funciona com contas que têm papel no app — e se nada chegar, esse é o primeiro ponto a conferir.

### Modos de API do Instagram

A chave `modo_api` na aba Config define o host usado:

| Valor | Host | Token |
|---|---|---|
| vazio ou `unificado` (padrão) | graph.facebook.com | Usuário do sistema, não expira |
| `instagram_login` | graph.instagram.com | Vence em 60 dias |

Regras da API que o robô respeita:

- Mensagem direta: o app tem 24 horas para responder depois que a pessoa escreve.
- Resposta a comentário: vai por **resposta privada** no direct, só pode ser enviada **1 vez por comentário**, até **7 dias** depois do comentário.
- Apps de mensagem precisam oferecer um caminho para falar com humano. Por isso a resposta padrão já cita a palavra HUMANO.

## Parte 4: Telegram (opcional, é grátis e sem revisão)

1. No Telegram, fale com @BotFather, crie o bot e copie o token.
2. Aba Contas: `id_conta` = `telegram1`, plataforma = telegram, token do bot, ativo = sim.
3. Rode `registrarWebhookTelegram` no editor. O bot passa a usar as mesmas regras.

## Parte 5: WhatsApp (API oficial da Meta)

1. No app da Meta, adicione o produto **WhatsApp** e abra **API Setup**.
2. Copie o **Phone number ID** e gere um **token permanente** (Business Settings > Usuários do sistema, com a permissão `whatsapp_business_messaging`).
3. Aba **Contas**: `id_conta` = Phone number ID, plataforma = whatsapp, token permanente, ativo = sim.
4. Em **Configuration > Webhook**, use a mesma URL `/exec` e o mesmo `verify_token`, e assine o campo **messages**.
5. Para o WhatsApp só vale o gatilho `dm` ou `ambos`.

A resposta livre só pode ser enviada dentro de 24h depois da última mensagem do cliente. Fora disso é preciso modelo aprovado, e o robô não faz isso.

## Link por reel (aba Posts)

Este é o recurso que faz o robô enviar o link certo, em vez de mandar sempre o mesmo por palavra-chave.

| media_id | conta | titulo | link | loja | ativo |
|---|---|---|---|---|---|
| 17987654321098765 | Perfil 1 | Reel do fone | https://s.shopee.com.br/abc123 | Shopee | sim |

- `media_id` é o número do post, com 17 dígitos, só dígitos.
- `conta` aceita `*` ou o nome do perfil. Nome de perfil tem prioridade.
- `ativo` precisa estar `sim`.

Para descobrir o `media_id`, use o botão **Buscar últimos 25 posts** na aba **Reels e links** do painel, ou rode `listarReels` no Apps Script. Os dois mostram `media_id | permalink | legenda`.

Limitação da Meta: no **direct digitado do zero**, a plataforma não informa de qual reel a conversa veio. O ID do reel só chega em três casos: comentário no reel, resposta a story e DM originado de anúncio. Nos demais, o robô cai no menu de lojas.

## Menu de lojas

Quando não há regra e não há link do reel, o robô pergunta qual link a pessoa quer, em vez de ficar mudo:

    Qual link voce quer?

    1 - Shopee
    2 - Mercado Livre
    3 - Amazon

    Responda com o numero.

As opções vêm da aba Regras: toda regra ativa com `loja` e `link` preenchidos entra no menu. A pessoa pode responder com o número ou com o nome da loja. A escolha fica guardada por 15 minutos.

## Diagnóstico: funções do Apps Script

Rode pelo menu de funções do editor e veja o resultado em **Ver > Registros**.

| Função | O que faz | Resultado esperado |
|---|---|---|
| `configurarPlanilha` | Cria as abas que faltam | "Planilha pronta" |
| `instalar` | Setup completo em um passo | URL, verify token e senha no log |
| `listarContasInstagram` | Mostra id e username de cada conta | HTTP 200 com `data[].username` |
| `listarReels` | Lista os últimos 25 posts | `media_id | permalink | legenda` |
| `ativarWebhooksInstagram` | Reinscreve os perfis nos webhooks | `200 {"success":true}` na aba Logs |
| `testarRegra` | Testa o motor de regras sem a Meta | Regra encontrada ou menu de lojas |
| `diagnostico` | Testa config, contas e o doPost | `POST recebido` na última linha do Logs |
| `renovarTokens` | Renova tokens do Instagram Login | "token renovado" na aba Logs |

A função `diagnostico` é a mais útil: ela executa o `doPost` com um ID falso, sem enviar mensagem a ninguém.

## Checklist de validação pós-implantação

Rode na ordem. Cada linha tem o resultado que prova que o passo funcionou.

### Backend

| # | Ação | Resultado esperado | Se não acontecer |
|---|---|---|---|
| 1 | Rodar `configurarPlanilha` | Log: "Planilha pronta" | Falta autorização; execute de novo e autorize |
| 2 | Conferir as abas | Contas, Regras, Posts, Logs, Config existem | Rode a função sem ter a planilha aberta? Abra e repita |
| 3 | Abrir a URL `/exec` no navegador | Texto: "Robo de direct no ar." | Implantação ausente ou não pública; refaça o passo 5 da Parte 1 |
| 4 | Rodar `diagnostico` | Log com modo_api, base da API, URL e status de cada conta | Se `obterConta_ acha: NAO`, o `ativo` da linha não está `sim` |
| 5 | Ver a última linha da aba Logs | `POST recebido | com corpo` | O `doPost` não rodou; reveja os patches |
| 6 | Rodar `listarContasInstagram` | HTTP 200 com `data[].username` | Token inválido ou conta sem papel no app |
| 7 | Rodar `ativarWebhooksInstagram` | `inscricao webhook: 200 {"success":true}` | Token sem permissão ou perfil não profissional |
| 8 | Rodar `listarReels` | Lista com `media_id | permalink` | Token sem `instagram_basic` ou conta inativa |

### Painel

| # | Botão ou ação | Resultado esperado | Se não acontecer |
|---|---|---|---|
| 9 | Conexão > Salvar e carregar | "Conectado" e as tabelas preenchidas | URL sem `/exec`, senha errada ou implantação antiga |
| 10 | Abas Regras, Reels, Contas, Atividade | Cada uma abre sem erro e mostra dados | Cache do navegador; recarregue com Ctrl+F5 |
| 11 | Regras > Salvar regra com palavra vazia | Aviso "Informe ao menos uma palavra-chave" | Validação contornada; confira a versão do arquivo |
| 12 | Regras > Salvar regra completa | "Regra salva" e a linha aparece na tabela | Senha errada ou aba Regras ausente |
| 13 | Regras > Editar | Formulário preenchido, título "Editando regra (linha N)" | `linha` não chegou ao backend |
| 14 | Regras > Excluir | Confirma e "Regra excluída" | A linha já foi apagada por outro caminho |
| 15 | Reels > Salvar sem media_id | Aviso "Informe o media_id do reel" | Validação ausente; confira a versão do arquivo |
| 16 | Reels > Salvar com media_id inválido | Aviso "O media_id tem só dígitos" | O campo aceitou texto; confira a versão |
| 17 | Reels > Salvar sem link | Aviso "Informe o link que será enviado" | O reel salvaria sem link e nunca dispararia |
| 18 | Reels > Salvar completo | "Reel salvo" e a linha aparece com a coluna Link | Aba Posts ausente na planilha |
| 19 | Reels > Buscar últimos 25 posts | Lista com media_id e legenda | Tempo esgotado: token ou conta inativa. Erro: veja a mensagem |
| 20 | Reels > Usar | Preenche media_id, conta e título; foco no link | O botão só aparece quando o item tem media_id |
| 21 | Reels > Editar | Formulário preenchido, título "Editando reel" | Linha removida da planilha |
| 22 | Reels > Excluir | Confirma e "Reel excluído" | A linha já não existia |
| 23 | Contas | Lista ID, nome, plataforma e status, sem token | Esperado: o token nunca aparece no painel |
| 24 | Atividade | Últimos 30 registros da aba Logs | Aba Logs vazia é normal em instalação nova |

### Comportamento do robô

| # | Teste | Resultado esperado | O que o log mostra |
|---|---|---|---|
| 25 | Direct com palavra de uma regra | Resposta com o link da regra | Regra + `enviado | 200` |
| 26 | Comentário em reel cadastrado na aba Posts | Resposta privada com o link daquele reel | `(link do reel)` + `enviado | 200` |
| 27 | Comentário em reel sem cadastro | Resposta privada com o menu de lojas | `(menu de lojas)` + `enviado | 200` |
| 28 | Direct com texto qualquer | Menu numerado de lojas | `(menu de lojas)` |
| 29 | Responder "1" ao menu | Link da primeira loja | `(menu: Shopee)` |
| 30 | Direct com regra de resposta e link vazios | Cai para o link do reel ou para o menu | `regra sem conteudo (resposta e link vazios)` |
| 31 | Reenvio do mesmo evento pela Meta | Não responde duas vezes | Sem linha nova ou `sem regra` |

### Como ler a aba Logs

| O que aparece no status | Significado | Próximo passo |
|---|---|---|
| `POST recebido | com corpo` | A Meta alcançou o script | Normal |
| `enviado | 200` | A Meta aceitou a mensagem | Normal |
| `IGNORADO: nenhuma conta ativa com id_conta = X` | O ID recebido não está na aba Contas | Copie esse número para a coluna id_conta |
| `regra sem conteudo` | Regra casou, mas sem resposta nem link | Preencha resposta ou link, ou pause a regra |
| `sem regra` | Nenhuma regra, nenhum reel e nenhuma loja disponível | Cadastre regra, reel ou link de loja |
| `FALHOU | 400 ... code 368` | A Meta recusou o envio | Veja "Erro 368" abaixo |
| `ERRO no doPost:` | Exceção dentro do código | O texto do erro indica a linha |
| Nenhuma linha nova após um teste real | A Meta não chamou o script | Callback URL no painel da Meta ou app fora do modo Live |

## Problemas comuns

**Erro 368, "link viola nossos Padrões da Comunidade".** A Meta bloqueou o domínio do link. Não use `exemplo.com`. Links de afiliado da Shopee, Mercado Livre e Amazon são aceitos. Se persistir com link real, o problema é restrição na conta, não no código.

**O robô responde uns reels e outros não.** Não é aleatório: a regra responde pela palavra digitada, não pelo reel. Cadastre o reel na aba Posts com o link certo, e o robô passa a usar aquele link.

**Nada chega no Logs.** A falha está antes do código. Confira: URL `/exec` igual à do painel da Meta, app em modo Live, campos `messages` e `comments` assinados, e o perfil presente na aba Contas com `ativo = sim`.

**A resposta padrão para de aparecer.** Por desenho, ela é enviada no máximo 1 vez a cada 12h por pessoa. O limite só é gravado quando o envio dá certo.

**Limites do Apps Script.** Contas grátis têm cota diária de chamadas externas (UrlFetch). Para volume pequeno ou médio funciona bem. Se crescer, vale migrar o backend para Cloud Run ou Vercel mantendo a planilha.

## Cuidados importantes

- **Token na planilha**: a aba Contas guarda os tokens. Não compartilhe essa planilha.
- **Amazon Associados**: confira nas regras do programa se podem ser enviados links de afiliado por mensagem direta, e mantenha o aviso de que é link de afiliado.
- **Spam**: a Meta pune envio em massa e mensagens fora da janela permitida. O robô só responde quando a pessoa escreve ou comenta.
- **Versão da API**: a constante `API_VERSION` no topo do `Code.gs` aponta para a versão da Graph API. Se a Meta descontinuar, atualize.
- **Headers do webhook**: o Apps Script não lê cabeçalhos, então não dá para validar a assinatura `X-Hub-Signature-256`. Mantenha o verify_token secreto e a URL privada.
- **Nova versão após editar o código**: sem **Gerenciar implantações > editar > Nova versão**, a URL continua servindo o código antigo.

## Referências oficiais

- Webhooks do Instagram: https://developers.facebook.com/docs/instagram-platform/webhooks
- Enviar mensagens (Instagram Login): https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-instagram-login/messaging-api
- Resposta privada a comentários: https://developers.facebook.com/documentation/instagram-platform/private-replies
- Visão geral do Instagram Messaging: https://developers.facebook.com/documentation/business-messaging/instagram-messaging/overview
- WhatsApp Cloud API: https://developers.facebook.com/docs/whatsapp/cloud-api
- Telegram Bot API: https://core.telegram.org/bots/api
