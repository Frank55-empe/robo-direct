# Robô de Direct (estilo ManyChat) com Google Sheets

Responde direct e comentários do Instagram, e também Telegram, usando palavra-chave. Tudo roda de graça com Google Apps Script, Google Sheets e GitHub Pages.

## Como funciona

```
Instagram / Telegram  ->  Webhook (Apps Script)  ->  lê regras na planilha  ->  responde pela API
                                                      grava log na planilha
Painel (GitHub Pages) ->  JSONP -> Apps Script    ->  cria/edita/exclui regras
```

Por que o backend fica no Apps Script e não no GitHub Pages: o GitHub Pages só serve arquivos estáticos e não recebe webhook. O painel (index.html) fica no GitHub Pages, e o "cérebro" que recebe as mensagens fica no Apps Script.

## Estrutura do repositório

```
robo-direct/
  index.html             painel (vai para o GitHub Pages)
  apps-script/Code.gs    backend (vai para o Apps Script)
  README.md
```

## Estrutura da planilha (criada automaticamente)

| Aba | Para que serve |
|---|---|
| Contas | Seus perfis (id, nome, plataforma, token, ativo). Um perfil por linha, então os 4 perfis cabem aqui |
| Regras | Palavra-chave, mensagem, link de afiliado, loja, onde dispara |
| Logs | Histórico do que o robô respondeu |
| Config | verify_token, senha_painel e a resposta padrão |

Regra com conta `*` vale para todos os perfis. Regra com o nome de um perfil tem prioridade sobre as globais.

Na mensagem você pode usar `{link}` e `{loja}`. Palavras-chave aceitam várias separadas por vírgula, sem diferenciar maiúscula, acento ou pontuação.

---

## Passo a passo

### Parte 1: Planilha e backend (15 min)

1. Crie uma planilha nova no Google Sheets (ex: "Robô de Direct").
2. Menu **Extensões > Apps Script**. Apague o conteúdo e cole o arquivo `apps-script/Code.gs`. Salve.
3. Na barra de funções escolha `configurarPlanilha` e clique em **Executar**. Autorize quando pedir. As 4 abas serão criadas.
4. Abra a aba **Config** e copie o `verify_token` e a `senha_painel`.
5. **Implantar > Nova implantação > tipo "App da Web"**:
   - Executar como: **Eu**
   - Quem pode acessar: **Qualquer pessoa**
6. Copie a **URL do app da Web** (termina em `/exec`). Sempre que mudar o código, faça **Gerenciar implantações > editar > Nova versão**, para a URL continuar a mesma.
7. Preencha a aba **Contas** com os IDs e tokens (Parte 3) e troque `ativo` para `sim` nos perfis que quiser ligar.
8. Rode a função **`instalar`** uma vez. Ela cria o que faltar na planilha, liga a renovação automática dos tokens (que vencem em 60 dias), inscreve cada perfil nos webhooks da Meta e registra os bots de Telegram. No fim, ela escreve em **Ver > Registros** a URL, o verify token e a senha do painel. Rode de novo sempre que ativar um perfil novo.
9. Para testar a lógica sem a Meta, rode `testarRegra` (troque o texto dentro da função). Ele mostra qual regra responderia.

### Parte 2: Painel no GitHub Pages (5 min)

1. Crie um repositório no GitHub (ex: `robo-direct`) e envie `index.html`, `apps-script/Code.gs` e `README.md`.
2. **Settings > Pages > Deploy from a branch > main / root**.
3. Abra `https://SEU-USUARIO.github.io/robo-direct/`, clique em **Conexão**, cole a URL `/exec` e a senha do painel.
4. Crie suas regras por ali (ou direto na aba Regras da planilha, dá no mesmo).

Dica: o repositório pode ser público, porque nenhum segredo fica nele. A URL e a senha ficam só no navegador (localStorage). Nunca coloque token no código nem no repositório.

### Parte 3: Instagram (a parte mais chata, é só burocracia da Meta)

**Qual tela você tem?** O painel da Meta hoje mostra o caminho **API setup with Unified Login** (tela com "1. Configure seu app / Criar nova configuração", token de usuário do sistema que nunca expira, host graph.facebook.com). O código já vem preparado para ele, que é o modo padrão. Se o seu painel tiver **API setup with Instagram Login** (token de 60 dias, host graph.instagram.com), crie na aba Config a linha `modo_api` com o valor `instagram_login`. Nos dois casos o restante do robô é igual.

No modo unificado: crie uma configuração (Criar nova configuração), atribua a função de **Testador do Instagram** a cada perfil na aba Funções e aceite o convite no Instagram, gere o token no passo 2, descubra os IDs rodando `listarContasInstagram`, e configure o webhook no passo 3 (Callback URL e Verify token). Fonte: https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-instagram-login/migration-guide

Requisitos: cada perfil precisa ser conta **Profissional** (Empresa ou Criador).

1. Entre em https://developers.facebook.com/apps e crie um app do tipo **Business**.
2. No app, adicione o produto **Instagram** e escolha **API setup with Instagram login** (não precisa de página do Facebook).
3. Na seção de configuração, adicione seus perfis em **Generate access tokens**. Clique em gerar token para cada perfil, faça login e autorize. Copie o **token** e o **ID da conta do Instagram** de cada um.
4. Na planilha, aba **Contas**, uma linha por perfil: `id_conta` = ID do Instagram, `nome`, `plataforma` = instagram, `token`, `ativo` = sim.
5. Ainda no app, em **Configure webhooks**:
   - Callback URL: a URL `/exec` do Apps Script
   - Verify token: o `verify_token` da aba Config
   - Clique em verificar e salvar, depois assine os campos **messages** e **comments**.
6. **Inscrição dos perfis nos webhooks:** é a função `instalar` (ou `ativarWebhooksInstagram`) que faz isso, chamando `POST /{id}/subscribed_apps?subscribed_fields=messages,comments` para cada perfil. Cada perfil precisa ter o token válido na aba Contas e `ativo = sim`. O resultado aparece na aba Logs, e `{"success":true}` significa que deu certo.
7. **Modo Live:** segundo a documentação da Meta, o app precisa estar em modo **Live** no painel para a Meta enviar os webhooks, e a configuração exige **verificação da empresa** (Business Verification). Para o robô atender o público, o app também precisa passar pela **Revisão de app**, pedindo `instagram_business_manage_messages` e `instagram_business_manage_comments` (comentários exigem Advanced Access). Esse processo leva dias e pede vídeo mostrando o uso. Enquanto isso não passa, o robô só deve funcionar com contas que têm papel no app, e se nada chegar, esse é o primeiro ponto a conferir.
8. Teste: com outro perfil de testador, mande uma palavra-chave no direct do seu perfil. A aba **Logs** mostra o que aconteceu. Se aparecer "IGNORADO: nenhuma conta ativa com id_conta = ...", o ID da aba Contas está diferente do que a Meta enviou, então copie esse número para a coluna id_conta.

Regras da API que o robô respeita (documentação oficial da Meta):
- Mensagem direta: o app tem 24 horas para responder depois que a pessoa escreve.
- Resposta a comentário: vai por **resposta privada** no direct, só pode ser enviada **1 vez por comentário**, até **7 dias** depois do comentário.
- Apps de mensagem precisam oferecer um caminho para falar com humano. Por isso a resposta padrão já cita a palavra HUMANO. Monte uma regra para ela avisando seu contato.

### Parte 4: Telegram (opcional, é grátis e sem revisão)

1. No Telegram, fale com @BotFather, crie o bot e copie o token.
2. Aba Contas: `id_conta` = `telegram1` (qualquer nome sem espaço), plataforma = telegram, token do bot, ativo = sim.
3. Rode `registrarWebhookTelegram` no editor. Pronto: o bot passa a usar as mesmas regras.

### Parte 5: WhatsApp (API oficial da Meta)

O mesmo motor de regras e a mesma planilha atendem o WhatsApp. Se você já tem um robô de WhatsApp rodando, pode apontar o webhook dele para este Apps Script e deixar as respostas de palavra-chave aqui.

1. No app da Meta, adicione o produto **WhatsApp** e abra **API Setup**.
2. Copie o **Phone number ID** e gere um **token permanente** (Business Settings > Usuários do sistema, com a permissão `whatsapp_business_messaging`). O token de teste de 24h não serve para uso contínuo.
3. Aba **Contas**: `id_conta` = Phone number ID, plataforma = whatsapp, token permanente, ativo = sim.
4. Em **Configuration > Webhook**, use a mesma URL `/exec` e o mesmo `verify_token`, e assine o campo **messages**.
5. Regras: as mesmas da aba Regras. Para o WhatsApp só vale o gatilho `dm` ou `ambos`.

Atenção às regras do WhatsApp: a resposta livre só pode ser enviada dentro de 24h depois da última mensagem do cliente. Fora disso é preciso usar modelo de mensagem aprovado, e o robô não faz isso. A Meta também cobra por conversa conforme a categoria, então confira a tabela de preços vigente na documentação: https://developers.facebook.com/docs/whatsapp/cloud-api

### Parte 6: Outras plataformas

- **Messenger**: mesmo padrão do Instagram, com objeto `page`.
- Para adicionar uma plataforma, crie uma função `tratarXxx_` (recebe o evento e chama `responder_`) e uma `enviarXxx_` (chama a API de envio).

---

## Cuidados importantes

- **Token na planilha**: a aba Contas guarda os tokens. Não compartilhe essa planilha com ninguém.
- **Amazon Associados**: confira nas regras do programa se podem ser enviados links de afiliado por mensagem direta, e mantenha o aviso de que é link de afiliado (as mensagens de exemplo já trazem). Regras: https://affiliate-program.amazon.com.br/
- **Spam**: a Meta pune envio em massa e mensagens fora da janela permitida. O robô só responde quando a pessoa escreve ou comenta.
- **Limites do Apps Script**: contas grátis têm cota diária de chamadas externas (UrlFetch). Para o volume de um perfil pequeno ou médio funciona bem. Se crescer muito, vale migrar o backend para Cloud Run ou Vercel mantendo a planilha.
- **Versão da API**: a constante `API_VERSION` no topo do `Code.gs` aponta para a versão da Graph API. Se a Meta descontinuar, atualize.
- **Headers do webhook**: o Apps Script não lê cabeçalhos, então não dá para validar a assinatura `X-Hub-Signature-256` da Meta. Mantenha o verify_token secreto e a URL privada.

## Referências oficiais

- Webhooks do Instagram (inscrição por `subscribed_apps`, modo Live): https://developers.facebook.com/docs/instagram-platform/webhooks
- Enviar mensagens (Instagram Login): https://developers.facebook.com/documentation/instagram-platform/instagram-api-with-instagram-login/messaging-api
- Resposta privada a comentários: https://developers.facebook.com/documentation/instagram-platform/private-replies
- Visão geral do Instagram Messaging: https://developers.facebook.com/documentation/business-messaging/instagram-messaging/overview
- Telegram Bot API: https://core.telegram.org/bots/api
