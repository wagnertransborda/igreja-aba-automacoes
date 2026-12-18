# Igreja ABA Curitiba — automações e artes

Captação de **visitantes** e acolhimento de **novos convertidos** pelo WhatsApp da igreja
(BotConversa), alimentados por Google Forms via n8n. Estado em **16/09/2026**.

## Visão geral

```
Google Forms ─► planilha de respostas ─► n8n (a cada 1 min)
                                           ├─► BotConversa: cria/acha o contato ─► manda pro fluxo
                                           └─► BotConversa: mensagem de AVISO no número principal
```

| Peça | Onde | Observação |
|---|---|---|
| Forms de visitantes | [link público](https://docs.google.com/forms/d/e/1FAIpQLSfSkYTS_DRcRhGOwQDJDBgbDMEzx2WEJ-sww4qWV4lJijqeqQ/viewform) | conta **abafinanceiro2023@gmail.com** |
| Planilha de respostas | "Formulário visitantes" › aba "Respostas ao formulário 1" | mesma conta |
| n8n | `transborda.app.n8n.cloud` › workflow **Forms -> BotConversa** (`nW1pGpBhJacQkjAp`) | ⚠️ **trial de 14 dias** (acaba ~30/09) |
| BotConversa | Companhia **197700**, WhatsApp (41) 9 9512-6655 | plano PRO (API só existe no PRO) |
| Fluxo visitantes | `INTEGRAÇÃO FORMS VISITANTES` (**9004500**) | 1h → boas-vindas + folder PDF → 24h → vídeo |
| Fluxo novo convertido | `NOVO CONVERTIDO` (**9260130**) | 1h → carta PDF → 23h → vídeo do pastor → 1 dia → Ação |

## n8n

`n8n/forms-botconversa.json` é o workflow publicado, **sem a chave da API**. Para reimportar:

1. `npm run workflow` (regenera o JSON a partir de `n8n/gerar-workflow.js`)
2. n8n › Import from file › escolher o JSON
3. Bloco **Forms - Nova resposta**: `Sign in with Google` com a conta dona da planilha
4. Bloco **CONFIGURAR AQUI**: colar `api_key` (BotConversa › Configurações › Integrações › seção **API**, não a do Zapier/Webhook)
5. Salvar **e clicar em Publish** — neste n8n salvar não publica

Campos do bloco CONFIGURAR AQUI: `api_key`, `flow_id` (fluxo que o visitante recebe), `aviso_telefone` (quem recebe o aviso de cadastro).

### Regras aprendidas (não repetir)

- **Automação desligada no contato bloqueia o fluxo**, inclusive quando o fluxo é disparado pela API. Por isso o aviso de cadastro sai pelo n8n (`send_message`), não por bloco dentro do fluxo.
- **`last_name` é obrigatório** no `POST /subscriber/`: vazio → 400 "may not be blank"; ausente → 400 "is required". Quem digita só o primeiro nome vai com `"-"`.
- Os 4 blocos HTTP usam `onError: continueRegularOutput`: erro com o visitante não impede o aviso.
- As colunas do Forms são achadas pelo texto da pergunta: o nome pela pergunta que **começa com "nome"** ("Como conheceu… citar nome" também contém "nome"), o telefone pela que **contém "telefone"**. Renomear essas duas perguntas quebra a integração.
- O BotConversa grava celular do PR sem o 9º dígito (`+554199187785`) — é normal.
- Construtor do BotConversa: **clicar** no ponto de saída de um bloco cria ligação fantasma (já gerou loop). Ligar só arrastando e conferir depois de recarregar a página.
- Reprocessar um cadastro que falhou: `POST /rest/executions/{id}/retry {"loadWorkflow": true}` (reenvia o aviso também).

## Artes

| Arquivo | Fonte |
|---|---|
| `entregas/folder-visitantes-21x15.pdf` | `artes/folder-visitantes/folder.html` — 21×15 cm, 2 páginas, sem sangria; Instagram e WhatsApp clicáveis (`wa.me/5541995126655?text=Estou vindo pelo link de visitante`) |
| `entregas/carta-boas-vindas-familia-aba.pdf` | `artes/carta-novo-convertido/carta.html` — A4, texto fiel à carta impressa |
| `entregas/qrcode-forms-visitantes*.{pdf,png}` | QR do Forms de visitantes |

`npm install && npm run artes` regera PDFs e QR. Logos, espiral "Frutificar" e foto foram extraídos do PDF original do folder (`artes/assets/*.js`: imagens CMYK com predictor PNG; a foto JPEG CMYK vem invertida).
Paleta tirada do Instagram @igrejaabacuritiba: preto `#070b0b`, petróleo `#0c3533`/`#134a46`, sálvia `#a9c9bd`; Montserrat + Cormorant Garamond itálico.

## Pendências (retomar aqui)

1. **Entrada do NOVO CONVERTIDO** — ✅ 25/09: Forms "Novo convertido" (`1FAIpQLSf8TSg…`, conta abafinanceiro2023) + QR em `artes/QR NOVO CONVERTIDO.png`. Falta só o 1º teste real pelo QR.
2. **Ação das 48h** do NOVO CONVERTIDO: escolher o membro em "Atribuir e abrir atendimento" e em "Notificar membro da equipe" e marcar "Notificar por WhatsApp" quando a pessoa se cadastrar no BotConversa.
3. **Avisar 9 pessoas** a cada visitante: aguardando lista (nome + WhatsApp) e se é aviso para todos ou rodízio.
4. ✅ **n8n aposentado (25/09)** — os dois Forms agora rodam no **Apps Script** `apps-script/Code.gs` (projeto "Igreja ABA - Forms para BotConversa", conta abafinanceiro2023, chave na propriedade `BOTCONVERSA_API_KEY`, 2 gatilhos "Ao enviar"). Grátis, sem prazo. Workflows do n8n Cloud DESLIGADOS (trial acaba ~30/09). Formulário novo = linha nova em `FORMULARIOS` + rodar `instalar`. ⚠️ Rodar `instalar` numa janela só com a conta abafinanceiro2023 (com várias contas logadas o Executar trava).
5. Sangria 3 mm no folder se a gráfica pedir.

## 10/11/2026 — etiquetas com o nome do formulário + teste do Pedido de Oração

- Etiqueta `lead_google_forms` **renomeada para `visitantes`** (mesma etiqueta, então os 36 contatos e o fluxo 9004500 já usam o nome novo). Ficaram: `visitantes` · `novo_convertido` · `pedido_oracao`, cada uma com a descrição "Cadastro pelo Forms … (QR Code)".
- Conferido em 08/11: 15 visitantes e 3 novos convertidos entraram, todos com etiqueta e com as mensagens entregues (Apps Script sem erro em nenhum).
- ✅ Pedido de Oração testado em 10/11 às 09:53 ("TESTE Wagner", 41 98772-6556): fluxo 9283466, acolhimento entregue, etiqueta `pedido_oracao`, aviso e post no grupo da intercessão. O contato "Wagner Transborda" fica com a **automação desligada** (foi ligada só durante o teste).
- Guia para a atendente: `artes/guia-etiquetas/guia.html` → `entregas/guia-etiquetas-formularios.pdf`.
- Os chats que o robô abre ficam "Fechado" e sem membro: o usuário novo precisa ver **Contatos** e o Inbox em "Todos", senão não acha os leads.

## 27/10/2026 — aviso na hora do Novo Convertido

- A igreja divulga o formulário **novo** ("Novo convertido", `1FAIpQLSf8TSg…`).
- Fluxo NOVO CONVERTIDO `9260130`: o 1º bloco Ação agora faz **Adicionar etiqueta novo_convertido** + **Notificar membro da equipe → Carleni, por WhatsApp**, na hora, com `{nome-completo}` e `{telefone}`. Conferido depois de recarregar.
- Até 27/10 nenhum contato tinha a etiqueta `novo_convertido` e não houve aviso "NOVO CONVERTIDO" no 41 99512-6655. Quem preencheu antes só dá pra achar pelas respostas do Forms (conta abafinanceiro2023).

## 📍 RETOMAR AQUI — "a atendente não acha os leads" (aberto em 22/10/2026)

**Diagnóstico (22/10):**
- ✅ A automação de visitantes funciona de ponta a ponta: em 18/10 entraram 8 visitantes, e cada um recebeu o aviso no 41 99512-6655, as boas-vindas com o folder em 1h e o vídeo em 24h (conferido na UAZAPI, só leitura).
- ❌ Causa: os fluxos não punham **etiqueta**, então os leads ficavam misturados com todos os contatos do WhatsApp no BotConversa.

**Feito (22/10), conferido depois de recarregar:** cada fluxo agora começa por uma Ação "Adicionar etiqueta":
- INTEGRAÇÃO FORMS VISITANTES `9004500` → **lead_google_forms** (etiqueta que já existia desde abril)
- NOVO CONVERTIDO `9260130` → **novo_convertido** (criada)
- PEDIDO DE ORAÇÃO `9283466` → **pedido_oracao** (criada; fica depois do acolhimento)

**Falta:**
1. O Wagner etiquetar à mão os 8 visitantes de 18/10 com `lead_google_forms` (Contatos › selecionar › Opções › Adicionar etiqueta(s)). Atenção: "Excluir contato(s)" fica no mesmo menu.
2. ⏳ **Esperando a atendente responder qual link de Novo Convertido a igreja divulga.** O antigo "MELHOR DECISÃO DA SUA VIDA!" (`forms.gle/otoenCLijqKGHZiU6`) continua aberto e fora da automação: quem preenche ali não recebe mensagem e não aparece no BotConversa. As perguntas dele são diferentes das do novo (Data Visita, **Celular**, Veio a convite).
   - Recomendado: fechar o antigo para novas respostas (com uma mensagem apontando para o novo) e divulgar só o novo (o do QR). Precisa da conta abafinanceiro2023.
   - Alternativa (não recomendada): ligar o antigo ao `Code.gs`. Teria que mudar a busca do telefone, que hoje procura "telefone" e não "celular".

**Truques do construtor do BotConversa:** arrastar com o mouse liga uma saída a uma entrada. Para apagar uma ligação, clique no meio da linha e use a lixeira vermelha. Uma saída que já tem ligação não aceita outra: ligue a ação nova primeiro e depois apague a ligação antiga.

## 📍 RETOMAR AQUI — Novo Convertido "sem as respostas de 11/10" (aberto em 14/10/2026)

**Pedido da igreja:** o formulário do Novo Convertido não mostra as respostas de domingo 11/10, preenchidas pelo QR Code.

**Causa encontrada (14/10):** existem **dois** formulários de Novo Convertido.
- Link que a igreja usa: `forms.gle/otoenCLijqKGHZiU6` → `1FAIpQLSfzlCR18O2…`, título **"MELHOR DECISÃO DA SUA VIDA!"** — o ANTIGO, fora da automação.
- QR impresso (`artes/QR NOVO CONVERTIDO.png`) e Apps Script → `1FAIpQLSf8TSg…`, título **"Novo convertido"** — o NOVO.
- Logo, as respostas de 11/10 devem estar no formulário NOVO (aba Respostas).

**Falta (amanhã):**
1. Conferir as respostas de 11/10 no Forms "Novo convertido" (conta abafinanceiro2023) e/ou os avisos "🔔 Novo cadastro de NOVO CONVERTIDO" no 41 99512-6655.
2. Vincular o Forms novo a uma planilha e compartilhar com a atendente (igual aos visitantes). ⚠️ Não pôr o link da planilha neste repositório (é público).
3. Pedir pra pararem de divulgar o link antigo e/ou fechar o antigo para novas respostas.
4. Mandar pra atendente a explicação (as respostas não se perderam, estão no formulário novo).

## 📍 RETOMAR AQUI — planilha de visitantes sem as respostas de 04/10 (aberto em 05/10/2026)

**Pedido da atendente:** "não consigo visualizar a planilha com as respostas dos visitantes que preenchem pelo Forms, como antes. Na planilha não aparece a data de ontem."

**O que já foi conferido (05/10):**
- ✅ A automação funcionou: em 04/10 saíram **5 avisos** "🔔 Novo cadastro de visitante" no 41 99512-6655, entre 19h45 e 19h54 (lido pela instância UAZAPI "Igreja Aba", só leitura).
- ✅ `apps-script/Code.gs` **não grava em planilha** — lê a resposta direto do Forms (gatilho "Ao enviar"). Quem preenche a planilha é o próprio Google Forms, pelo vínculo de respostas.
- ❌ Logo, o defeito é só o vínculo Forms → planilha (desligado, ou apontando pra outra planilha/aba), ou a atendente abre uma cópia antiga / não tem acesso.
- As 5 respostas **não se perderam**: ficam dentro do Forms (aba "Respostas").

**✅ 05/10 (tarde) — resolvido o principal:** a planilha ESTAVA certa (13 respostas, as 5 de 04/10 lá). Era só acesso: o Wagner liberou o link. O vínculo Forms → planilha nunca quebrou; os passos abaixo ficaram só de referência.

**Opcional, pronto no código:** o aviso de visitante passa a trazer "📊 Planilha com todos os cadastros: <link>" se existir a propriedade do script `PLANILHA_VISITANTES` (link da planilha). Sem a propriedade nada muda. Falta colar o `Code.gs` novo no Apps Script e criar a propriedade. ⚠️ Não pôr o link da planilha neste repositório (é público).

**Passos de referência — precisa da conta abafinanceiro2023@gmail.com aberta no Chrome:**
1. Abrir o Forms de visitantes (edição) › aba **Respostas** › confirmar as 5 respostas de 04/10.
2. Ver pra onde o Forms está mandando: botão **"Ver no Planilhas"** / **"Vincular ao Planilhas"**. Se estiver desligado ou em outra planilha, religar na "Formulário visitantes" (o Google repõe todas as respostas, inclusive 04/10 — pode criar uma aba nova "Respostas ao formulário 2").
3. Conferir na planilha que 04/10 apareceu.
4. Compartilhar a planilha com a atendente (falta o Wagner dizer o e-mail/número dela) e mandar o link.
5. Conferir o mesmo vínculo nos outros dois Forms (Novo convertido e Pedido de oração).

## Pedido de oração (25/09/2026)
- Forms `1FAIpQLSc9xV79…` (conta abafinanceiro2023) + QR em `artes/QR PEDIDO DE ORACAO.png`.
- Fluxo BotConversa **PEDIDO DE ORAÇÃO** id `9283466` (resposta imediata de acolhimento + Isaías 59:1).
- Apps Script: entrada nova em `FORMULARIOS` (`grupo: true`) → aviso "🙏 Novo PEDIDO DE ORAÇÃO" no 41 99512-6655 (secretaria = intercessão) **e** post no grupo da intercessão.
- **Grupo:** o BotConversa não tem API de grupo (conferido no swagger). Quem posta é um número da igreja QUE ESTÁ NO GRUPO, conectado como instância na **UAZAPI da Transborda** (`POST /send/text {number: <jid>@g.us, text}`, header `token`). Propriedades do script: `UAZAPI_TOKEN` e `GRUPO_ORACAO_JID`. Sem elas o script só pula o grupo.
- Link do grupo: `https://chat.whatsapp.com/Jzu0aoxIHAoJOSGAITWZQF` → id via `POST /group/inviteInfo {invitecode}` (só lê, não entra).
- ✅ 25/09 NO AR: instância UAZAPI **"Igreja Aba"** (554195126655, o MESMO número do BotConversa — lá ele é "aparelho conectado", então os dois convivem; UAZAPI sem webhook, só posta). Grupo **"INTERCESSÃO ONLINE GERANDO INTERCESSORES!"** = `120363206368539980@g.us` (número está dentro). Teste postado no grupo 12:23. 3 gatilhos ativos (Visitantes, Novo convertido, Pedido de oração).
- Truques do editor: o seletor de função não obedece clique automatizado → pôr um atalho `function AGORA_x(){x()}` no TOPO do arquivo (o editor escolhe a 1ª função) e apagar depois. A chave de admin da UAZAPI é protegida na Vercel (nem `vercel env run` entrega) → instância se cria no painel da UAZAPI.

## 12/11/2026 — 3 Forms novos do site (pedido do Valdir)

- Cards do site "Quero me batizar" e "Ser membro e servir" abriam wa.me (no PC caía no QR code) → viraram Forms. O card do GC ganhou "Falar com a Secretaria".
- Criados por `criarFormulariosNovos` (o id fica nas propriedades `FORM_BATISMO`, `FORM_MEMBRO`, `FORM_GC`). **Sem fluxo**: a pessoa entra no BotConversa com a etiqueta `batismo` / `membro_servir` / `quer_gc` e a secretaria recebe o aviso.
- Teste 12/11 15:23 OK (aviso + etiqueta no contato "Wagner Transborda").
- Pendente: o Valdir adicionar a Carlene (Secretaria) como colaboradora nos 3 Forms, quando ela mandar o e-mail.

## 27/11–02/12/2026 — Reserva de Templo e Salas pelo bot (pedido do Valdir) ✅ FECHADO

- Fluxo **"Reserva de Salas Aba Cwb"** (id 9419270) no BotConversa (Companhia 197700), feito a partir do doc do Valdir `Fluxo_BotConversa_Reserva_Salas_ABA_Curitiba.docx`.
- Entrada: **Menu Principal Aba Cwb** (8620983) › Resposta 6 **"Reservar Templo e Salas"** › Conexão de Fluxo.
- Caminho: boas-vindas + regras (pedir com **72h** de antecedência, secretaria responde em até **24h**, reserva só vale depois da confirmação) → 12 perguntas salvas em campos `reserva_*` (email, motivo, departamento, solicitante, telefone, espaco, acesso, pessoas, data1, data2, hora_inicio, hora_fim) → resumo com **Confirmar envio / Refazer solicitação** → Ação: atribuir e abrir atendimento para a **Carleni** + notificar a Carleni por WhatsApp com a ficha → mensagem final "Solicitação enviada com sucesso!".
- A secretaria confirma respondendo a pessoa na conversa do **Inbox**; se a data não der, a 2ª opção já vem na ficha.
- 02/12: explicado à Secretaria pelo WhatsApp. ⏳ Teste real fica com o **Valdir**.

## 17/12/2026 — Lista de espera dos cursos + apresentação de bebê 2027 + cultos de fim de ano

**Lista de espera automática (pedido do Valdir)** — montada e conferida na tela; ⏳ falta ver o primeiro "Sim" real cair na planilha.
- Fluxos **Curso de Batismo (Novo Convertido)** (9436896) e **Curso de Integração e Membresia (Visitante)** (9436917).
- "Sim" → Ação (etiqueta + aviso + `Data_e_hora_atual`) → Integração Google Sheets (inserir nova linha) → mensagem final.
- Planilha "Lista de Espera dos Cursos - Igreja ABA", no Drive da conta do financeiro da igreja; abas Batismo e Integração; colunas Data, Nome, WhatsApp, Curso, Status ("Aguardando"), Observações. Acesso restrito. ⚠️ Não pôr o link neste repositório (é público).
- A pergunta da integração chega ~2 dias depois do formulário de visitante (1h boas-vindas, +24h vídeo, +1 dia pergunta).

**Apresentação de bebê 2027 (pedido da secretaria)** — fluxo **Menu Celebrações e Cerimônias Aba Cwb** (8621011): 3º domingo do mês, até 4 crianças, só os pais no púlpito, convidados na foto no fim do culto. ⏳ A secretaria muda o texto do Forms (ainda dizia 2º e 4º domingo).

**Cultos de fim de ano (pedido da secretaria)** — fluxo **Menu Principal Aba Cwb** (8620983) › Horário dos Cultos: aviso de que em 27/12 e 03/01 só há o culto da manhã, às 10h. ⏳ **Tirar essa frase depois de 03/01/2027.**

## 18/12/2026 — Café de Integração (apostilas Projeto Visitante e Projeto Novo Convertido do Valdir)

O Valdir mandou as apostilas de procedimento (manual + apresentação para a equipe). No bot, mudou só a pergunta de terça:
- **Visitante** — fluxo 9436917 (nome no painel ainda "Curso de Integração e Membresia (Visitante)"): a pergunta agora é o **Café de Integração** (último domingo do mês, no horário do culto). Confirmação, aviso para a Carleni e coluna Curso da planilha = "Café de Integração" (aba Integração). O curso maior de Integração e Membresia (após 6 meses) fica fora do bot.
- **Novo convertido** — fluxo 9436896: depois da pergunta do batismo, a Ação final (antes "atribuir e abrir atendimento Carleni") virou etiqueta `novo_convertido` → **Conexão de Fluxo para 9436917**, então ele também recebe o convite do café. O atendimento com a Carleni é aberto no fim do fluxo do café. Sim no batismo → aba Batismo (turma abre ao chegar a 20 inscritos); Sim no café → aba Integração.
- Conferido depois de recarregar a página. ⏳ Primeiro caso real.
- ⏳ "Relação de terça para a secretaria e o setor da semana" (apostila): o Valdir passa quem é o setor da semana depois das férias (ficou para 2027).
