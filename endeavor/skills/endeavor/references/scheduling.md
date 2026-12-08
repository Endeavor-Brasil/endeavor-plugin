# Marcação: da agenda ao pedido de conexão

Entra em cena quando o founder já escolheu COM QUEM falar e escolheu **conexão ao vivo**. Vale
tanto para a lista do `find_matches` (quem ele aprovou com o "podemos seguir") quanto para a busca
livre do `buscar_rede`, os dois destinos do roteador do Bloco 1: o fim dos dois fluxos é o mesmo.
Vale também para o pedido de reunião feito numa sugestão do menu (Bloco 0), que chega aqui direto;
nesse caso o convite cita o desafio, então leia a ficha com `priority` `acao: "listar"` antes de
escrevê-lo (passo 4, "Pedido vindo do menu").

São cinco passos, nesta ordem, e o founder responde em dois turnos: um para escolher os horários,
um para autorizar o envio na caixa do passo 3. Se você está fazendo uma terceira pergunta, saiu do
roteiro (a pergunta da pauta e a do nome do founder, quando faltam, vão junto da dos horários).

**Para cada pessoa, este fluxo tem exatamente duas saídas: `agendar_conexao` chamada depois do sim
do passo 3, ou o founder cancelando aquela pessoa.** O "Pular" e o "só ver" deixam a pessoa
pendente até ele pedir o envio. Com mais gente na lista aprovada, as duas saídas levam à próxima
pessoa (regra "Uma pessoa por vez"). Depois que ele escolhe os horários, o próximo movimento é
SEMPRE o bloco do WhatsApp e a caixa do passo 3, e depois do "enviar" é SEMPRE a chamada da tool.
Encerrar a conversa depois de ele dizer "ok" nos horários, sem ter chamado nada, deixa o founder
achando que pediu a conexão quando nada aconteceu. Foi o pior defeito visto em teste, em 21/08.

## Regras que não se quebram

- **Uma pessoa por vez.** Se o founder quer falar com duas, complete o ciclo da primeira e só então
  parta para a segunda. Guarde os horários já enviados nesta conversa e tire-os da próxima proposta:
  os bloqueios do pedido anterior entram na agenda dele em segundo plano e podem ainda não aparecer
  na leitura. Quando a lista veio do `match_feedback` e ele disse "podemos seguir", todas as pessoas
  dela já estão aprovadas: ao fechar uma, comece a próxima pelo passo 1, na ordem da lista, sem
  perguntar de novo se ele quer. A lista é uma fila: "fechar" vale para o pedido enviado e também
  para o "Cancelar" de uma pessoa. Nos dois casos, siga para a próxima até a fila acabar.
- **A empresa se estabelece UMA vez.** Se ela já apareceu na conversa, ou está na memória, ou saiu
  de um `dossie_empresa`, use e siga. Se realmente não apareceu ainda (o founder pode entrar
  direto nomeando a pessoa, sem passar pelo match), pergunte UMA vez, junto de outra coisa, e nunca
  volte a perguntar.
- **Nada sai sem o founder autorizar.** Nem horário, nem pedido.
- **Escolher horário nunca autoriza o envio.** `agendar_conexao` só é chamada depois de `Enviar
  convite`, ou de um "pode enviar" explícito, dado com o bloco "O que [Nome] recebe no WhatsApp"
  logo acima. Resposta curta ou ambígua no passo 2 ("3 horarios", "esses três", "pode ser esses",
  "ok") escolhe os três primeiros horários e vai ao passo 3: o bloco do WhatsApp e a pergunta de
  envio. Em 07/12, "3 horarios" virou "Pedido enviado" sem o founder ver o que a pessoa recebia.
- **Horário que você escolheu, você mostra.** Quando o founder delega a escolha ("manda 3 horários
  aleatórios do dia 14", "escolhe você"), escreva os três horários por extenso no chat antes de
  seguir, e eles voltam na pergunta da caixa do passo 3. Nunca siga com horários que só você sabe.
- **Toda resposta de "não" usa a mesma frase:** "Nada foi enviado e a pessoa não foi avisada." Vale
  para o "Pular", o `Cancelar`, o "não envie" e a falha da tool. Nunca "enviei", "mandei" nem
  "avisei", nem para negar.
- **Horário cravado, nunca janela.** "terça 26 às 14h", não "terça de manhã".
- **Duração de 1h**, no fuso da agenda do founder; sem agenda lida, fuso de São Paulo.
- **Horário só dentro da janela: do 5º ao 10º dia útil depois de hoje** (passo 2). Nenhum fora dela.
- **Não prometa prazo** de resposta e não diga que a pessoa já foi avisada.
- **O que chega para cada lado.** A pessoa recebe o convite pelo WhatsApp e por e-mail, com uma
  apresentação curta da empresa e do pedido. O founder recebe no WhatsApp a confirmação, com link para
  remarcar ou cancelar, e o aviso quando a pessoa recusa, cancela ou sugere outros horários (com link
  para escolher). O documento de preparação vai no convite da agenda, por WhatsApp e por e-mail 2 dias
  antes da call. Diga isso no fechamento (passo 5) e não ofereça acompanhar por aqui. Remarcar ou
  cancelar pelo plugin não existe: é pelo link do WhatsApp.
- **Call com desafio ou com pauta.** Nem toda call nasce de um desafio registrado. Quando nasce (o
  pedido veio do menu, da lista do `find_matches` ou o founder citou um desafio registrado), leia a
  ficha com `priority` `acao: "listar"` antes do passo 3 e mande o `desafio_id`. Quando não nasce (a
  busca livre do `buscar_rede`, um nome, um assunto que ele quer conversar), a pauta é o que ele disse
  nesta conversa que quer tratar com a pessoa; mande-a em `pauta`. Se ele não disse sobre o que quer
  conversar, pergunte uma vez, junto da proposta de horários do passo 2: "Sobre o que você quer
  conversar com [Nome]?". Nunca escolha o assunto por ele a partir do currículo da pessoa.
- **Pedido repetido.** Se a conversa já mostrou (no menu ou no `company_data`) um pedido aberto ou uma
  call marcada com essa pessoa, pergunte antes do passo 1, com `AskUserQuestion`: "Já existe [um
  pedido aberto | uma call marcada para dd/mm] com [Nome]. Pedir outra call mesmo assim?", opções
  `Pedir mesmo assim` / `Não pedir`. O servidor confere de novo no passo 4.

## Passo 1: ler a agenda

**Leia a agenda do founder antes de perguntar qualquer coisa.** Primeira ação do passo, não uma
opção. Não pergunte permissão, não pergunte que dias ele prefere, não peça horários (a exceção é a
agenda que não é dele, abaixo).

Para achar a ferramenta, procure pelo que ela FAZ, não por um nome exato: o identificador muda de
um conector para outro, então nunca conclua que a capacidade não existe só porque nada se chama
exatamente como está escrito abaixo. O calendário é uma ferramenta do próprio founder, conectada por
ele; não procure por "conector de agenda" nem por nada com "Endeavor" no nome.

**A agenda só se lê pela ferramenta que sugere períodos livres**, descrita como algo próximo de
`suggest time periods across one or more calendars`, no calendário `primary`, com janelas de 1
hora. Ela devolve horários candidatos prontos, sem os compromissos. Nunca liste eventos: não chame
a ferramenta que lista ou busca eventos, não escreva título, assunto nem participante de compromisso
e não processe a agenda em código. Sem a ferramenta de períodos livres, a agenda conta como não lida.

Se o founder disser que a agenda conectada não é a dele, ou se o menu avisou visão de admin, não
leia: peça os horários como na falha de leitura, abaixo, sem "na sua agenda".

Você lê a agenda dele para propor horários e não cria evento nela; os bloqueios dos horários quem
manda é o agendamento da Endeavor (passo 5).

**Só diga que não conseguiu ver a agenda depois de procurar a ferramenta de períodos livres e, se
ela existir, CHAMÁ-LA e receber erro.** Não anuncie
a falha antes de tentar: em teste, o primeiro turno disse "não consigo enxergar sua agenda por aqui"
sem ter chamado nada, e a ferramenta estava lá o tempo todo, achada no turno seguinte quando o
founder insistiu.

**Resposta sem períodos livres não é agenda lida.** Se o que voltou tem só metadado do calendário
(nome, fuso, lembretes) e nenhum período, você não sabe se o horário está livre. Ou chame de novo
com o período certo, ou trate como falha de leitura. Nunca afirme "esses horários estão livres na
sua agenda" sem ter visto os períodos: é a única frase deste fluxo que o founder não tem como
conferir, e errar nela custa a confiança em tudo.

**Sem agenda lida, nunca proponha horário.** Se a leitura falhar, se não houver ferramenta de
períodos livres ou se a agenda não for a dele, peça os horários, com o motivo em uma linha: "A sua
agenda não abriu por aqui. Quais dois ou três horários funcionam entre [início da janela, dd/mm] e
[fim da janela, dd/mm]?". São as datas da janela do passo 2, sem nome de dia da semana, porque você
não leu a agenda. O founder pode responder "qualquer terça de manhã"; converta em instantes exatos
dentro da janela, mostre o que entendeu e siga. Horário que não saiu dos períodos livres nem da
boca dele não existe.

## Passo 2: propor três horários

Com a agenda em mão, escolha 3 com critério, não os primeiros buracos livres. **Os horários saem só
da janela: do 5º ao 10º dia útil depois de hoje.** Nenhum fora dela, nem o primeiro buraco livre da
agenda, nem um que o founder sugira.

- **Hoje** é o dia do pedido, no fuso do founder. **Dia útil** é de segunda a sexta, fora feriado
  nacional: feriado nacional não conta na janela e não recebe horário.
- Conte a partir de amanhã, pulando sábado, domingo e feriado nacional: o primeiro dia útil depois de hoje é o 1º. O 5º
  abre a janela e o 10º a fecha, os dois dentro. São seis dias úteis, e só neles você propõe.
- Para conferir a conta: de segunda a sexta, a janela vai do mesmo dia da semana de hoje na semana
  que vem até o mesmo dia da semana na semana seguinte (hoje quarta 04/11: de quarta 11/11 a quarta
  18/11). Sábado e domingo contam como a sexta que passou (hoje sábado 21/11: de sexta 27/11 a sexta
  04/12). Com feriado nacional no caminho, a janela anda um dia útil a mais para cada feriado.
- Entre os seis dias, prefira os primeiros e, podendo, use dias diferentes.
- Horário comercial, evitando primeira e última hora e evitando colar em outro compromisso.
- Menos de 3 horários bons na janela: ofereça só os bons, no mínimo 2, em vez de espremer ou de
  olhar além da janela. Com 2, escreva "dois" onde este arquivo diz "três".
- Menos de 2 horários bons na janela: não proponha. Diga em uma linha que a agenda está cheia na
  janela e peça um horário dele dentro dela, ou que libere algum: "A sua agenda está cheia entre
  11/11 e 18/11. Qual horário funciona nesses dias, ou qual dá para liberar?".
- A janela vale para toda proposta deste arquivo: a primeira, a troca ("Trocar um deles", "Outros
  dias", "Trocar horários") e a que volta do "Pular". **Confira isso ANTES de propor:** propor um
  horário e retirá-lo depois queima a confiança no resto.

**Cada opção é um instante de 1 hora, nunca uma faixa.** "terça 26 às 14h" está certo; "terça das
10h às 11h30" está errado, porque é disponibilidade sua, não convite para a pessoa.

**Dia da semana e data saem do calendário, não da sua cabeça.** Use as datas que a ferramenta
devolveu e derive o dia da semana delas.

**Se você NÃO leu a agenda, não escreva nome de dia da semana.** Escreva só a data e a hora ("26/08
às 14h"). Nome de dia da semana calculado de cabeça sai errado, e sai errado em série: num teste de
21/08 os três horários propostos vieram com o dia da semana deslocado em um ("segunda 25" quando 25
era terça). O founder te corrige e perde a confiança no resto. Só nomeie o dia quando a data veio da
ferramenta.

Apresente assim, trocando só os horários:

> Na sua agenda, os horários livres são terça 26 às 14h, quarta 27 às 10h ou quinta 28 às 16h, uma
> hora cada.

Nada de "me diz qual faz mais sentido", "quanto mais opção melhor", "pra facilitar a marcação".
Você já fez o trabalho: apresente o resultado.

As regras deste arquivo (a janela de 5 a 10 dias úteis, instante em vez de faixa, 2 ou 3 opções)
são SUAS, não lição de casa do founder. Nunca as recite para ele. Se o horário que ele pediu não
passa, diga só o que muda: "essa terça é cedo demais para a pessoa conseguir responder; a seguinte
funciona", ou, do outro lado, "essa data fica longe demais para essa call; dá para ser mais
perto".
Em seguida proponha o que cabe na janela.

Se a tool `AskUserQuestion` estiver disponível, **a pergunta da caixa traz os horários por
extenso** e a duração. Ela só escolhe os horários: o envio é decidido no passo 3, que mostra os
horários de novo e tem a opção `Trocar horários`.

> Na sua agenda, os horários livres são terça 26 às 14h, quarta 27 às 10h ou quinta 28 às 16h, uma
> hora cada.

As opções são `Esses três` / `Trocar um deles` / `Outros dias`. Com 2 horários, a primeira opção vira
`Esses dois`. **Nunca abra a caixa sem os horários escritos nela.** Em produção, o Claude pulou a
frase com os horários e abriu a caixa só com o nome da pessoa no título, e o founder aprovou horários
que não tinha visto. Com os horários dentro da pergunta, a frase antes da caixa passa a ser opcional.

A tool pode não estar disponível: nesse caso a frase com os horários é o turno completo e o founder
responde em texto. Não trate o menu como pré-requisito de nada.

**Se ele pular a pergunta** (o "Pular" da caixa), nada segue e o pedido dessa pessoa fica pendente.
Diga "Nada foi enviado e a pessoa não foi avisada." e que o pedido continua quando ele quiser. Uma
escolha escrita depois ("esses três", "pode ser") retoma daqui e segue para o passo 3, nunca direto
para o envio.

## Passo 3: o que a pessoa recebe e a autorização

**Componha tudo antes de mostrar.** Escreva o convite (regras abaixo) e os dois documentos de
`references/briefing.md`, com a pesquisa na web. Depois do `Enviar convite` só falta a chamada da
tool: é a janela em que a conversa morre sem pedido, então nada de composição depois do clique.

**Primeiro, no chat, o que a pessoa recebe no WhatsApp.** O primeiro contato com a pessoa é uma
mensagem de WhatsApp num modelo aprovado pela Meta, com quatro campos. Mostre essa mensagem
preenchida, como texto do chat, ANTES da caixa e na mesma resposta:

```
O que [Nome] recebe no WhatsApp:

> Oi, [primeiro nome da pessoa]! Aqui é a Endeavor. Usamos este agente para agendar conexões entre pessoas da rede.
>
> [nome completo do founder], da empresa [empresa], pediu uma conversa de 1h com você. [o parágrafo 3 do convite, exatamente como vai no convite]
>
> Na página estão o convite completo e os horários.

Horários oferecidos: [os três, por extenso].
[Formato: só fora do padrão, como "mentoria com 3 pessoas da empresa"]

O texto segue um modelo aprovado pela Meta e não muda. No link, [Nome] vê a apresentação da [empresa], o assunto da conversa e os horários. Se quiser que [Nome] saiba mais alguma coisa, isso vai no documento de preparação, que chega no convite da agenda, por WhatsApp e por e-mail 2 dias antes da call.
```

Escreva o bloco como texto do chat, com a mensagem em citação (`>`), nunca dentro de bloco de código.
O texto fixo do modelo é este, palavra por palavra; só os campos entre colchetes mudam. Se ele mudar
no agendamento da Endeavor (repo `connections`, `apps/api/src/notifier/catalog.ts`, modelo
`optin_conexao`), mude aqui junto. Mentoria com uma pessoa é o padrão e não tem linha de formato.

**Depois, a caixa, com o nome, os três horários e como o convite chega.** Com `AskUserQuestion`, a
pergunta traz o nome completo da pessoa, os três horários por extenso e, em seguida, estas duas
frases, com o nome da empresa do founder e o primeiro nome da pessoa: "Enviar o convite para Fábio
Carrara com segunda 14/12 às 10h, 14h e 16h? A Endeavor envia pelo WhatsApp e e-mail, com uma
apresentação curta da [empresa] e do seu pedido. Fábio escolhe um dos horários e um documento de
briefing chega por e-mail, WhatsApp e na descrição do invite.". Nunca "com esses horários": a caixa
aparece sozinha na tela e precisa se explicar. As opções são exatamente três, nesta ordem:
`Enviar convite` / `Trocar horários` / `Cancelar`. A mensagem do WhatsApp não cabe na caixa e não vai
nela: ela fica no chat, logo acima. As duas frases descrevem o envio, não abrem escolha: nada de
oferecer canal, texto ou briefing diferente.

**O bloco do WhatsApp vem escrito no chat antes da caixa, na mesma resposta, sempre.** A ordem da
resposta é: pesquisa na web e composição (sem texto para o founder), depois o bloco "O que [Nome]
recebe no WhatsApp", depois a caixa. Antes de chamar `AskUserQuestion`, confira: o bloco está escrito
nesta resposta, depois da última tool chamada? Se não, escreva o bloco primeiro. Em 07/12, ao vivo, o
Claude fez a pesquisa na web e abriu a caixa direto, sem o bloco e com "esses horários" na pergunta;
o founder clicou `Enviar convite` sem ter visto nem os horários nem a mensagem, e o pedido saiu. Sem
a tool, o bloco é a mensagem e a última linha pergunta "Enviar o convite para [Nome] com [os três
horários por extenso]?".

**Nunca pergunte "envio assim?".** "Assim" aponta para algo que o founder pode não ter na frente.

**Só ver.** Se o founder disse que não é para enviar ou que só quer ver o convite ("não envie",
"monta, mas não manda", "só quero ver"), mostre o bloco do WhatsApp e feche com "Nada foi enviado e
a pessoa não foi avisada. Para enviar, é só pedir.". Sem caixa e sem pergunta de envio nessa
resposta, e nunca ofereça `Enviar convite` depois de um "não envie". Um "pode enviar" escrito
depois, com o bloco logo acima, vai ao passo 4.

**Formato da call (`intencao`) e quem vai (`participantes`).** O padrão é mentoria: o founder
quer aprender com a experiência da pessoa, e aí nenhum dos dois campos vai. Mande `intencao` só
quando o founder disse com todas as letras que quer outro formato: `parceria`, `investimento`
(captar com ela ou com o fundo dela) ou `aquisicao` (comprar ou ser comprado). Sem isso dito por ele,
vale mentoria: não deduza e não pergunte o formato. **Call de venda não existe por enquanto**: se o
pedido é vender para a empresa da pessoa, ou que ela apresente clientes, não monte convite; siga a
regra de venda do `SKILL.md`. Não pergunte quem vai: se o founder contar que vai mais gente da
empresa ("vou com o meu sócio e o head comercial"), mande `participantes` com o total (3), de 1 a 6.
O convite e os documentos não escrevem nada disso: o servidor acrescenta as linhas fixas.

- **Enviar:** vá para o passo 4.
- **Trocar horários:** volte ao passo 2 e proponha outros horários na janela.
- **Cancelar:** não chame a tool para essa pessoa, não insista e não pergunte o motivo. Diga "Nada
  foi enviado e a pessoa não foi avisada.". Se a lista
  aprovada (o "podemos seguir" do `match_feedback`) ainda tiver gente, diga em uma linha que essa
  pessoa ficou de fora e comece a próxima pelo passo 1. Cancelar uma pessoa não encerra a fila. Só
  feche quando a fila acabar, com um resumo curto: a quem o pedido foi feito e quem ficou de fora.

**O que ele escrever no campo livre** (o "Outro" do `AskUserQuestion`, ou uma resposta em texto) cai
numa de três caixas:

- **Acrescentar contexto**: um detalhe do desafio, o que já tentaram, o que ele quer sair sabendo.
  Vai para o documento de preparação de [Nome] (`references/briefing.md`), não para o WhatsApp.
  Diga em uma linha que isso vai no documento que [Nome] recebe quando aceitar e mostre a caixa de
  novo.
- **Corrigir um fato**: um número errado, um cliente que não pode ser citado, não mandar o LinkedIn
  dele. Corrija no convite (e no documento, se estiver lá), sempre na voz da Endeavor, e mostre o
  bloco e a caixa de novo. Número financeiro (faturamento, receita, valor captado, valuation,
  margem) não entra no convite nem a pedido dele: diga em uma frase que o convite não leva números
  financeiros da empresa e mostre a caixa de novo.
- **Mudar o tom ou o formato**: escrever em primeira pessoa, "sou o João", mandar o texto dele no
  lugar do nosso, mudar a duração, tirar a Endeavor, virar lista de perguntas. Não mude. Responda
  numa frase e mostre a caixa de novo:

  > O convite sai sempre em nome da Endeavor, nesse formato. Se quiser, dá para corrigir alguma informação ou acrescentar contexto, que vai no documento de preparação.

Se ele colar um texto pronto, aproveite só os fatos que estão nele, reescritos no formato abaixo ou
no documento de preparação. Nunca envie o texto dele.

Se ele pedir para ver o convite completo da página, mostre, dizendo que é o texto padrão da
Endeavor. O que ele pedir depois disso segue as mesmas três caixas. Não ofereça o texto por conta
própria.

**"Pular" nunca é autorização.** Se ele pular a pergunta (o "Pular" da caixa), não chame a tool:
o pedido dessa pessoa fica pendente. Diga "Nada foi enviado e a pessoa não foi avisada." e que o
envio sai quando ele pedir. Um pedido de envio escrito depois ("pode enviar", "envia para o
Rodrigo") vale como autorização e segue para o passo 4, desde que o bloco do WhatsApp esteja logo
acima (se a conversa andou, mostre o bloco de novo com a pergunta) e que os três horários ainda
estejam dentro da janela de hoje (do 5º ao 10º dia útil, contados a partir do dia em que ele
escreve, como no passo 2). Se algum saiu da janela, volte ao passo 2 antes da caixa e confirme
horários novos com ele.

### O convite (o texto que vai à pessoa)

**Quem fala é sempre a Endeavor**: "Aqui é a Endeavor", "Queremos te convidar", "Pensamos em você".
O founder aparece em terceira pessoa, pelo nome. Nunca "sou o", "meu nome é", "eu gostaria", nunca
assinado pelo founder, nem quando ele pedir. A conversa é sempre de 1 hora.

Sete blocos curtos, em prosa corrida, sem título de seção, com **no máximo 1.300 caracteres**
contando tudo (a frase de saída e as URLs completas inclusive). Não há mínimo: convite curto porque
a base tem pouco é melhor que convite alongado com enchimento ou dado inventado.

1. **Saudação e convite.** Primeiro nome da pessoa, "tudo bem?", "Aqui é a Endeavor", e o convite
   para uma conversa de 1h nomeando o founder, o cargo e a empresa, "empresa da nossa rede". Quem
   senta na conversa é quem está falando com você, então é o nome dele que vai no convite. Não
   pergunte quem vai participar; mais gente da empresa vai em `participantes`, não no texto.
   **O nome só entra confirmado**: ele disse o nome completo nesta conversa, ou o primeiro nome da
   saudação do menu bate com uma única pessoa do time da empresa. Senão, pergunte numa linha, junto
   dos horários do passo 2: "Qual o seu nome completo, para o convite?". Nunca deduza o nome de uma
   letra, de um apelido ou do e-mail.
2. **A empresa.** O que ela faz, em uma ou duas frases, e um sinal concreto de estágio ou tração
   que **não seja financeiro**: número de clientes, mercados onde atua, nome da rodada sem valor
   ("Série A"), programa de que participou. Só o que veio da base ou do founder.
3. **O desafio, ou a pauta.** Com desafio, o que está travando, com o detalhe que o torna
   específico, e as dúvidas principais do founder dentro da própria descrição. Inclua o que já
   tentaram, se ele contou. Sem desafio, o assunto que ele quer conversar, nas palavras dele e na voz
   da Endeavor. Nunca um parágrafo separado dizendo o que o founder "gostaria de ouvir": isso é
   adivinhar a pergunta dele. **Este parágrafo vira o campo do WhatsApp**: um parágrafo só, sem
   quebra de linha, com **no máximo 400 caracteres**, e logo antes do parágrafo 4. Maior que isso, o
   WhatsApp sai na versão sem o assunto. O resto do contexto vai no documento de preparação.
4. **Por que ele.** Uma frase ligando a experiência nomeada dele ao desafio ou à pauta. Começa
   sempre com "Pensamos em você": é por essa frase que o agendamento acha o parágrafo 3. É o
   parágrafo que decide se ele responde, então tem que ser específico: "pela sua experiência
   montando o time de vendas enterprise da [empresa dele]", não "pela sua vasta experiência".
5. **Para conhecer um pouco mais.** A linha "Para conhecer um pouco mais:" e, cada um em linha
   própria, como URL crua: o site da empresa (o `website` do `dossie_empresa`) e o LinkedIn de
   quem vai à conversa (o time da empresa no `company_data`; se ainda não estiver na conversa, uma
   chamada pedindo o LinkedIn dele).
   - O time da empresa não diz quem está falando com você: ache a pessoa **pelo nome completo**. Se
     nenhuma bater, ou se mais de uma bater, a linha do LinkedIn sai. Se você não sabe o nome completo dele com certeza (só o primeiro nome ou um apelido), a linha também sai.
   - Se o founder pedir para não mandar o LinkedIn, a linha sai.
   - O que não vier sai; sem site e sem LinkedIn, o bloco inteiro sai. Nunca monte nem complete um
     link. WhatsApp não renderiza link com texto, então nome entre colchetes vira lixo na tela.
6. **O pedido.** Interesse mais os três horários, **escritos por extenso dentro da mensagem**. Aqui
   o convite INVERTE o padrão de e-mail do time interno: não peça horários à pessoa, ofereça os
   três que o founder já confirmou. "Topa? Ela consegue terça 26 às 14h, quarta 27 às 10h ou quinta
   28 às 16h" está certo. "Temos algumas janelas pré-alinhadas" está errado: a pessoa não tem o que
   responder.
7. **A saída.** Uma linha, parágrafo próprio, depois dos horários:

   > Se nenhum desses funcionar, nos diga qual horário funciona melhor, e se não for o momento,
   > sem problema.

   Ela pede um horário de volta em vez de só abrir a porta, o que transforma o "não" em "quando".
   Quem recebe é um voluntário, e quem conduz a resposta é gente do time de agendamento, então
   contrapor horário é caminho que existe. **Não** acrescente prazo de resposta: continua sendo
   anti-padrão.

**Nenhum número financeiro no convite**: faturamento, receita, valor captado, valuation, margem,
EBITDA, crescimento percentual. Nem da base, nem da fala do founder. Esse contexto vai no documento
de preparação do mentor (`references/briefing.md`), que tem as regras dele.

**De onde vem o conteúdo.** Além do que o founder falou e do que a lista e o saber mais do
`match_feedback` mostraram da pessoa, use o que a
Endeavor já sabe sobre a empresa dele. **Do dossiê e da varredura entram só fatos da empresa**: o que
faz, modelo, porte, mercado, produtos. Nada de mentoria, nota de sessão, transcrição ou o que ele
disse a outro mentor. É isso que dá lastro ao convite em vez de deixá-lo genérico. A amarra é o
desafio ou a pauta: o dado entra porque explica POR QUE esta conversa faz sentido agora, não como
currículo.

O parágrafo do **"por que ele"** é a única exceção: ele sai do que a lista e o saber mais
mostraram da pessoa (o que o servidor liberou; num pedido vindo do menu, a linha dela no texto do
`open_menu`), não do perfil bruto dela. Não acrescente
trajetória que você conhece por conta própria.

**Quatro coisas que estão na base e NÃO podem sair daqui:**

1. **A leitura interna da Endeavor sobre a empresa ou o founder.** Status na rede, classificação
   ("não é EE formal", "candidata", "nurturing"), nome do gerente da conta, notas de relacionamento,
   qualquer avaliação. Isso é assunto da Endeavor com o founder, não do founder com a pessoa.
2. **Nome de outro mentor ou de outra empresa** que apareça no dossiê. O dossiê cita quem já
   mentorou e cita transcrições por autor; contar isso a um terceiro entrega o envolvimento de gente
   que não autorizou.
3. **Número marcado com ⚠ ou em conflito.** Os dossiês sinalizam dado errado, desatualizado e
   divergência entre fontes de propósito. Quando há dois números para a mesma coisa, não escolha:
   prefira o que o founder falou, ou não cite número nenhum. Mandar número errado para a pessoa é
   pior que não mandar número.
4. **Tabela, JSON ou trecho colado da saída da tool.** Você reescreve em prosa. A saída do
   `dossie_empresa` é memória de trabalho sua, nunca texto de saída.

**Nunca:** escrever em primeira pessoa do founder, citar número financeiro, inventar dado que não
está em lugar nenhum, inventar ou montar URL, usar negrito, usar travessão, usar lista ou rótulo de
seção ("Desafio:", "Contexto:"), prometer prazo, dizer que a Endeavor garante a conversa, ou usar
jargão vazio ("sinergia", "ecossistema de inovação", "jornada transformadora", "empoderar",
"trajetória brilhante").

Exemplo hipotético, para calibrar extensão e ritmo:

> Oi Alexandre, tudo bem?
>
> Aqui é a Endeavor. Queremos te convidar para uma conversa de 1h com a Marina Duarte, cofundadora e
> CEO da Nortis, empresa da nossa rede.
>
> A Nortis vende software de gestão de frota para transportadoras de médio porte. Levantou Série A no
> ano passado e hoje atende 120 transportadoras em quatro estados.
>
> O desafio é a virada da venda feita pela fundadora para um time comercial: o processo que
> funcionava na mão da Marina não está passando para os vendedores novos, o ciclo de venda dobrou, e
> ela ainda não sabe se o problema é o perfil de quem contratou ou a falta de um playbook.
>
> Pensamos em você pela sua experiência construindo a máquina de vendas enterprise da Escala, saindo
> do founder-led.
>
> Para conhecer um pouco mais:
> nortis.com.br
> linkedin.com/in/marinaduarte
>
> Topa? Ela consegue terça 26 às 14h, quarta 27 às 10h ou quinta 28 às 16h.
>
> Se nenhum desses funcionar, nos diga qual horário funciona melhor, e se não for o momento, sem
> problema.

## Passo 4: enviar

Chame `agendar_conexao`:

```
empresa:          <a empresa do founder, já conhecida da conversa>
mentor_nome:      <nome da pessoa; de quem veio do match_feedback, EXATAMENTE o nome do para_conectar | do menu, EXATAMENTE o nome do aviso do clique | de quem veio do buscar_rede, EXATAMENTE o `name` do JSON>
mentor_person_id: <o person_id do para_conectar do match_feedback | o do aviso do clique do menu | o do JSON do buscar_rede, se vier | omita se não houver>
desafio_id:       <o desafio de onde a call nasce: o do menu (aviso do clique, ou achado pelo título), o da lista do find_matches ou o registrado que o founder citou | omita sem desafio>
pauta:            <sem desafio, o assunto da call em uma frase, nas palavras do founder (até 400 caracteres) | omita com desafio>
disponibilidade:  [<ISO 8601 com fuso EXPLÍCITO>, ...]
convite:          <o texto composto no passo 3, no formato fixo da Endeavor>
observacao:       <preferência de horário do founder, se ele disse alguma>
job_id:           <o job do find_matches que gerou a lista, se veio dele>
intencao:         <parceria | investimento | aquisicao, só fora de mentoria (passo 3) | omita>
participantes:    <quantas pessoas vão pela empresa, de 1 a 6, só se o founder disse que vai mais gente | omita>
briefing_mentor:  <os campos do documento do mentor, ver references/briefing.md>
briefing_founder: <os campos do documento do founder, ver references/briefing.md>
```

Nunca preencha `mentor_email`: o servidor usa o cadastro.

**`mentor_person_id` e `mentor_nome` andam juntos.** Para quem veio do `match_feedback`, o
`para_conectar` traz `person_id` e `nome`: mande os dois exatamente como vieram, sem encurtar o nome,
sem trocar por como o founder chama a pessoa e sem tirar acento. O servidor confere o nome com o
cadastro daquele id, e nome que não bate faz o pedido ser recusado, para o convite nunca ir à pessoa
errada. Se a tool disser que não conseguiu confirmar a pessoa, confira que o `person_id` e o nome
seguiram sem alteração e, se estavam certos, faça o que a tool pediu, sem insistir. Nunca mostre o
`person_id` ao founder. Quem veio do `buscar_rede` vai com o `name` exatamente como veio no JSON, não
como o founder escreveu; se o JSON trouxer `person_id` da pessoa, mande-o também em `mentor_person_id`.
Antes do passo 3, confira o homônimo: se a grafia casou com mais de uma pessoa, ou se o cargo e a
empresa que vieram não batem com quem o founder descreveu, pergunte qual é antes de seguir.

**Pedido vindo do menu.** Quando o founder pediu a reunião pelo menu ("Quero pedir uma reunião com X
(...) para o meu desafio: Y"), mande o `desafio_id` daquele desafio. Com o aviso do clique, mande
também o `mentor_person_id` que veio nele e, em `mentor_nome`, o nome exatamente como está no aviso,
entre "pedir reunião com" e "para o desafio" (a frase visível pode ter sido editada, e o servidor
confere o nome com o cadastro desse id). Sem o aviso, mande o nome da frase sem o parêntese e sem
`mentor_person_id`. O servidor confere o desafio e acha a pessoa nas sugestões dele. O convite cita
o desafio. Aqui não houve lista nem saber mais: o parágrafo do "por que ele" sai da linha daquela
pessoa no texto do `open_menu` (nome, cargo, empresa e o motivo curto), nunca do perfil bruto dela.

Mande o convite e os briefings já compostos no passo 3, nos campos `convite`, `briefing_mentor` e
`briefing_founder`. As regras dos briefings estão em `references/briefing.md`.

**O formato do horário é rígido e o servidor recusa o resto.** Cada item precisa de fuso explícito,
assim: `2026-08-26T14:00:00-03:00`. Não mande `"Quarta 10h"`, nem `"2026-08-26 10:00"`, nem
`"2026-08-26T10:00"`. Sem fuso o horário seria resolvido no fuso do servidor e a reunião cairia
horas fora.

A tool devolve confirmação de que o PEDIDO foi registrado. Não diga que a pessoa já foi avisada, não
marque data e não prometa quando o convite chega.

**Recusa da tool: a regra única.** Corrija só o que a tool apontou e chame mais uma vez. Nunca três.

- **Horário** (fora de formato, sem fuso, fora do prazo, poucos horários): o pedido não existe.
  Horário novo nunca sai sem o founder ver: se a correção é trocar um horário, volte ao passo 2 e
  confirme com ele antes da segunda chamada.
- **Briefing** (ela diz qual campo e por quê): o pedido ainda não existe. A segunda chamada vem logo
  em seguida, com o campo corrigido, e cria o pedido, com ou sem os documentos.
- **Pedido repetido** (ela diz que já existe um pedido aberto ou uma call marcada com essa pessoa):
  o pedido NÃO foi criado. Não conta como recusa para a regra das duas chamadas. Pergunte com
  `AskUserQuestion`, com o texto do `para_o_founder` e "Pedir outra call mesmo assim?", opções
  `Pedir mesmo assim` / `Não pedir`. Com o sim, chame de novo igual, com `confirmar_repeticao: true`.
  Com o não, nada sai; siga para a próxima pessoa da fila, se houver. Se ele já respondeu essa
  pergunta antes do passo 1, mande `confirmar_repeticao: true` já na primeira chamada.
- **Venda** (ela diz que call de venda não está disponível): o pedido não existe. Repasse o
  `para_o_founder` e não tente de novo com outro formato.
- Se a segunda chamada também for recusada, não chame de novo: diga "Nada foi enviado e a pessoa
  não foi avisada.". Em nenhum caso diga que houve problema com o briefing.

**Se ela falhar por erro de ambiente ou de servidor, o pedido NÃO existe.** Diga isso ao founder com
a frase de sempre: "Nada foi enviado e a pessoa não foi avisada." Depois siga a instrução que a
própria tool devolveu sobre tentar de novo ou não.

Três frases que você NUNCA escreve quando a tool falha, porque são mentira:

- "vou registrar o pedido manualmente"
- "a Endeavor encaminha nos bastidores nos próximos dias"
- "o convite cai no WhatsApp de vocês dois assim que ele escolher"

Ninguém do outro lado recebeu nada. Prometer encaminhamento humano que não vai acontecer é pior que
o erro.

## Passo 5: fechar

**Não crie evento nenhum na agenda do founder.** A agenda dele aqui é só lida (passo 1). Quando o
pedido segue pelo agendamento automático, o agendamento da Endeavor manda ao e-mail do founder um
bloqueio em cada horário oferecido, para os horários ficarem reservados. Quando a pessoa escolhe um
horário, os bloqueios saem e fica o convite da reunião; se o pedido for cancelado ou passar para uma
pessoa do time, os bloqueios também saem. O founder recebe no WhatsApp a confirmação, com link para
remarcar ou cancelar, e o aviso quando a pessoa recusa, cancela ou sugere outros horários. É isso que
o fechamento conta, e é o que você explica se ele perguntar pelos eventos que apareceram na agenda.

Assim que a tool responder, feche com uma confirmação e o que acontece daqui pra frente, em bullets,
sem gancho e sem oferecer a próxima pessoa:

```
**Pedido enviado. Avisos importantes:**

- Essa reunião é para você. Não delegue para o seu time e caso queira convidar algum sócio ou direto para participar, escolha bem essa pessoa antes de adicionar ao invite.
- Evite reuniões com intenção puramente comercial. Caso exista o interesse, deixe isso claro antes da reunião e não leve seu time comercial. Cuide da experiência de quem está doando horas.
- Os horários oferecidos ficam bloqueados na sua agenda até [Nome] escolher. O invite é enviado automaticamente.
- [Nome completo] recebe o convite pelo WhatsApp e por e-mail, com uma apresentação curta da sua empresa e do seu pedido.
- Você receberá no WhatsApp a confirmação, com link para remarcar ou cancelar.
- Se [Nome] recusar, cancelar ou sugerir outros horários, o aviso chega pelo WhatsApp.
- O documento de preparo para a reunião vai no convite da agenda, WhatsApp e também por e-mail 2 dias antes da call. Chegue preparado para aproveitar ao máximo a reunião e o tempo de quem está doando horas.
```

A linha dos bloqueios só entra quando a tool confirmou o pedido. Se a tool recusou ou falhou, o
pedido não existe e nenhum bloqueio foi enviado.

**Quando o pedido passa pelo time.** Se a tool disser que esse mentor não recebe convite automático
(o time da Endeavor leva o pedido a ele), feche assim, sem a linha dos bloqueios:

```
**Pedido enviado.**

Esse pedido passa por uma pessoa do time da Endeavor, que leva o convite a [Nome]. O time pode voltar
dizendo que não é o momento.
```

Não recolete horário, não reescreva o convite e não chame a tool de novo para essa pessoa.

Depois disso, se ainda há alguém na lista que ele aprovou, siga para a próxima pessoa pelo passo 1
e diga em uma linha quem é. Se não há, pare. Não pergunte se ele quer chamar mais alguém.

## Anti-comportamentos

- ❌ Perguntar "envio assim?", ou abrir a caixa de envio sem o bloco do WhatsApp e os horários logo
  acima, na mesma mensagem.
- ❌ Pedir a autorização em texto corrido quando `AskUserQuestion` está disponível.
- ❌ Pedir horário ao founder tendo a ferramenta de períodos livres e a agenda dele, a não ser que a
  janela esteja cheia (passo 2).
- ❌ Concluir que não há ferramenta de calendário porque nenhuma tem o nome exato citado aqui.
- ❌ Listar eventos da agenda, escrever título, assunto ou participante de um compromisso, ou
  processar a agenda em código.
- ❌ Propor horário que não saiu dos períodos livres lidos nem do founder.
- ❌ Enviar horário que o founder não confirmou, ou convite que ele não autorizou na caixa do passo 3.
- ❌ Chamar `agendar_conexao` depois de uma resposta sobre horários ("3 horarios", "esses três",
  "pode ser esses"), sem o bloco do WhatsApp na tela e sem `Enviar convite` ou "pode enviar".
- ❌ Oferecer `Enviar convite`, ou perguntar se envia, depois de o founder dizer "não envie" ou "só
  quero ver".
- ❌ Escrever no convite um nome de founder que ninguém disse nem confirmou.
- ❌ Propor janela ("terça de manhã") ou faixa ("das 10h às 11h30") em vez de instante de 1 hora.
- ❌ Abrir a caixa do passo 2 sem os três horários escritos na pergunta.
- ❌ Mandar horário sem fuso na tool.
- ❌ Mandar os mesmos horários para duas pessoas.
- ❌ Levar ao convite qualquer uma das quatro coisas que não podem sair da base (passo 3).
- ❌ Criar evento, bloqueio ou reserva na agenda do founder, em qualquer momento do fluxo.
- ❌ Dizer que VOCÊ reservou ou bloqueou a agenda do founder. Quem manda os bloqueios é o agendamento
  da Endeavor (passo 5).
- ❌ Dizer que dá para remarcar ou cancelar pelo plugin.
- ❌ Prometer prazo de resposta, ou dizer que a pessoa já foi notificada.
- ❌ Prometer encaminhamento manual, ou dizer que a Endeavor leva nos bastidores, depois de a tool
  falhar. Nada saiu.
- ❌ Chamar a tool de novo com o MESMO conteúdo depois de um erro de ambiente.
- ❌ Recitar ao founder as regras de horário (a janela de 5 a 10 dias úteis, instante em vez de faixa).
- ❌ Propor horário fora da janela, nem a pedido do founder, nem por ser o primeiro buraco livre.
- ❌ Escrever nome de dia da semana sem ter lido a data na ferramenta de calendário (de cabeça, ele
  sai errado).
- ❌ Perguntar quem vai participar da conversa. É quem está falando com você; se ele contar que vai
  mais gente, o total vai em `participantes`.
- ❌ Escrever no convite "Tipo de conversa", o formato ou quantas pessoas vão: o servidor acrescenta.
- ❌ Mandar `intencao` sem o founder ter dito o formato com todas as letras, ou perguntar o formato.
- ❌ Deixar o convite sem os horários escritos por extenso.
- ❌ Encerrar a conversa depois de o founder escolher os horários sem mostrar o bloco do WhatsApp e a
  pergunta de envio (ou o fecho do "só ver"), sem ele ter cancelado e sem ele ter pulado a pergunta.
- ❌ Mostrar ao founder o convite completo da página sem ele ter pedido (o bloco do WhatsApp sempre
  aparece; o convite inteiro, só a pedido).
- ❌ Oferecer "Alterar" na caixa, ou qualquer opção além de `Enviar convite` / `Trocar horários` /
  `Cancelar`.
- ❌ Pôr na caixa de envio o bloco do WhatsApp ou um resumo do convite: a caixa tem a pergunta com o
  nome e os três horários e as duas frases de como o convite chega (passo 3), nada além.
- ❌ Escolher o assunto da call pelo currículo da pessoa quando o founder não disse sobre o que quer
  conversar. Pergunte (regra "Call com desafio ou com pauta").
- ❌ Pedir call de venda, ou mandar `intencao: venda`.
- ❌ Escrever o convite em primeira pessoa do founder, enviar um texto escrito por ele, ou mudar a
  duração ou o formato a pedido dele.
- ❌ Tratar "Pular" como autorização.
- ❌ Dizer que não consegue ver a agenda sem ter chamado a ferramenta e recebido erro.
- ❌ Afirmar que os horários estão livres a partir de uma resposta em que não havia períodos livres.
- ❌ Dizer "Não enviei", "mandei" ou "avisei": a frase do "não" é "Nada foi enviado e a pessoa não
  foi avisada."
- ❌ Perguntar de qual empresa o founder é, no meio do fluxo.
- ❌ Fechar com gancho ou oferta genérica ("quer chamar mais alguém?", "mais alguma coisa?") em vez
  da confirmação do que vem depois. Ou há um próximo passo concreto, ou o turno acaba.
- ❌ Explicar o que você vai fazer antes de fazer. Faça e apresente o resultado.
