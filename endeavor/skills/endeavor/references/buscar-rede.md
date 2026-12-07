# Buscar a rede: a conversa

O founder explora a rede da Endeavor livremente: **pessoas da rede e empresas** (as empresas da
rede Endeavor e as empresas onde gente da rede trabalha ou trabalhou). Você recebe a pergunta dele, chama a tool
`buscar_rede`, e **raciocina sobre o JSON** que volta para apresentar os perfis seguros. A tool
decide sozinha se a resposta é de mentor, de empresa ou das duas (`alvo` no JSON): você não
precisa rotear. Linguagem simples do founder e voz impessoal, nunca "eu"; prosa fluida, sem "|",
barras nem tabelas ASCII; tom de operador sênior.

## Quando é este o caminho

É o caminho de quem **não tem um desafio como base** (o teste do passo 2.5 do
`references/experts.md`): o founder nomeou uma pessoa ou uma empresa, quer empresas da rede
(pares, benchmark), ou fez uma pergunta aberta sobre gente sem uma situação dele por trás. Com um
desafio registrado ou descrito no chat, o caminho é `find_matches`, não este.

Este reference vale também para o **"adicionar mais alguém"** depois da lista do `find_matches`
(passo 6 do `experts.md`): o founder pede uma pessoa que já conhece ou um ângulo novo, e a busca
vem por aqui, com `motivo: "cascata"`. Nesse caso, depois de apresentar o que veio, retome a
pergunta de fechamento do `experts.md` com a lista atualizada: quem já estava nela mais quem ele
escolheu agora.

**Compradores não vêm para cá.** Pedido de compradores, clientes ou prospects para vender ("quais
empresas da rede comprariam a nossa plataforma?", "me apresenta compradores") não chama a tool:
siga a regra de venda do `SKILL.md`. "Empresas da rede que usam X", para aprender com elas, segue
normal.

## Fluxo
1. Entenda a pergunta do founder (ex.: "quem já escalou vendas B2B em SaaS", "quem passou pela
   Nubank", "empresas da rede que vendem para PME").
   Se estiver vaga, faça 1 pergunta para focar.
2. **Se o recorte depende do perfil do founder** (pares, concorrentes, "empresas de benchmark para
   os meus desafios"), escreva esse perfil DENTRO da pergunta, mesmo quando mandar `empresa`: a
   busca lê o perfil pelo texto. Use o que a conversa já estabeleceu (setor, modelo, ICP; resultado de
   `dossie_empresa` ou a lista do `find_matches`, se houver). Ex.: "sou fintech B2B que vende para
   PME; quais empresas da rede se parecem comigo?". Quando a busca nasce de um desafio de uma
   empresa específica (clique do menu, "ver outras pessoas", "adicionar mais alguém"), mande também
   `empresa` com o nome dela.

   **Filtros que o servidor entende pelo texto.** Não existe parâmetro para eles: escreva na
   própria pergunta, com as palavras do founder. Onde a pessoa mora ("quem da rede mora nos EUA",
   "mentores em Belo Horizonte"), o nível da empresa ("empresas de nível 3 ou mais", "quem trabalha
   hoje numa empresa em fase de Expansão") e os investidores ("empresas que captaram com a Kaszek",
   "quem está numa empresa investida pela Monashees"). Somam com os de sempre (setor, modelo, cargo,
   empresa por onde passou).
3. Chame `buscar_rede(pergunta)` com a pergunta em texto livre. Vários nomes vão numa chamada só
   ("Ana X, Pedro Y e João Z"), e quem já veio na conversa (card do `show_matches`, saber mais, linha
   do menu) não precisa de busca nova. É **síncrona**: devolve **JSON** na
   mesma chamada (sem job_id, sem polling), com `mentores` e/ou `empresas` conforme o `alvo`, no
   máximo 20 de cada lado (no modo `lista`, todos). Os campos `modo`, `fora_de_escopo`,
   `aderencia`, `motivo`, `recorte`, `nota`, `capped` e `text_truncated` estão explicados na seção "Como ler o
   resultado", logo abaixo.
4. **Raciocine sobre o JSON e entregue conforme a FORMA da resposta**, não conforme a fonte:
   - **Fora de escopo** (`fora_de_escopo: true`): não há lista. Siga a seção "Pedido fora de
     escopo", abaixo, e pare aí.
   - **Nomes pedidos** (`modo: "nomes"`, o founder perguntou por alguém específico, ou por algumas
     pessoas): responda **nome a nome**, na ordem em que ele pediu, pelo array `nomes` (detalhes em
     "Os modos da resposta"). Quem está na rede vem com nome, empresa e cargo atuais, trajetória
     curta e **sempre o LinkedIn**. Quem vier com `indisponivel: true` é apresentado do mesmo jeito,
     com o aviso de indisponível (seção "Pessoas indisponíveis"). Não transforme em lista de
     sugestões, não ofereça mais nomes que ele não pediu.
   - **Lista completa** (`modo: "lista"`, o founder pediu todas as empresas ou todas as pessoas de
     um recorte): entregue a lista inteira, como descrito em "Os modos da resposta". Aqui não há
     os 3 nem a reserva de 10.
   - **Gente para um recorte**: apresente **3**, escolhidos entre os de `aderencia` forte pela força
     da prova (seção "Aderência e motivo"), em prosa fluida, cada um com nome, empresa atual, cargo, por que aparece e o LinkedIn. Com menos de 3
     fortes, não fale em "os 3 melhores": diga que o encaixe é parcial. **Guarde os próximos 10**
     para o "ver mais".
   - **Empresas**: lista, como descrito na seção "quando a resposta traz empresas". Aqui a lista É a
     resposta, e cortar em 3 seria pior.
   - **Os dois** (`alvo: "ambos"`): 3 pessoas mais a lista de empresas, cada uma no seu registro,
     sem forçar um no formato do outro.

   Prosa fluida sempre, sem "|", sem barras e sem tabelas ASCII.
5. O "ver mais" mostra primeiro a **reserva de 10** que você guardou. Só depois de esgotá-la é que
   você faz uma nova chamada, mais ampla ou mais estreita. Com `capped` verdadeiro, ofereça afunilar
   em vez de prometer o resto.
   Feche a apresentação com 1 linha convidando a nomear ("Quer falar com algum deles?"),
   sem abrir o menu de caminhos. Quando o founder disser com quem quer falar, siga a seção "os
   caminhos" abaixo. O LinkedIn é público e você sempre mostra; telefone/e-mail você nunca passa.

## Como ler o resultado: modo, fora de escopo, aderência, motivo, recorte, nota e capped

### Os modos da resposta

O campo `modo` no topo do JSON diz que tipo de resposta veio.

- **`busca`**: o caso de sempre. A pergunta foi lida contra um critério ou um filtro, e o resultado
  vem com no máximo 20 de cada lado. Apresente como no passo 4.
- **`nomes`**: o founder nomeou uma ou mais pessoas. Vem `nomes`, uma entrada por nome pedido, com
  `pedido` (o nome como ele escreveu), `resultado` e `encontrados` (os nomes da rede que casaram).
  Os perfis de quem casou estão em `mentores`, como numa busca comum.
  - `resultado: "está na rede"`: apresente a pessoa (ou as pessoas, se a grafia casou com mais de
    uma: diga quais são e pergunte de qual ele falava).
  - Quem vier em `mentores` com `indisponivel: true` também "está na rede": apresente o perfil e
    diga que a pessoa está indisponível para conexões no momento, como na seção "Pessoas
    indisponíveis".
  - Quem vier com `concorrente: true`: apresente o perfil e diga numa linha que a pessoa trabalha
    hoje numa concorrente direta da empresa dele. Se ele quiser conversar mesmo assim, siga o caminho
    normal (passo 7 de `references/experts.md`); se preferir, ofereça outro perfil para o mesmo
    assunto. Não insista em nenhum dos dois.
  - `resultado: "não encontrei entre as pessoas disponíveis"`: diga isso, numa linha e sem "eu",
    com o nome que ele pediu ("O Fulano não está entre as pessoas disponíveis na rede."). **Não
    especule o porquê**: não diga que a pessoa saiu da rede, que não é mentora, que pediu para não
    aparecer, que está inativa, nem que talvez esteja com outro nome. O servidor não diz o motivo de
    propósito, e qualquer palpite pode revelar uma escolha da pessoa que não é para ser revelada.
    Pode oferecer, numa linha, repassar o interesse à Endeavor (como em "Pedido por quem não veio
    na busca") ou procurar alguém com o mesmo perfil.
  - Com vários nomes, responda cada um no seu parágrafo, na ordem do pedido.
- **`lista`**: o founder pediu a lista inteira de um recorte ("todas as empresas da rede de
  fintech", "quem são os founders da turma do Scale-Up"). Vem sem leitura da IA e sem o corte de 20:
  é a lista completa, só com o essencial. Empresas trazem `company_name`, `industry`, `linkedin` (o
  da empresa, quando está no cadastro; senão vem nulo) e `fundadores`, e, quando houver,
  `indisponivel` nas pessoas que estiverem indisponíveis; pessoas trazem `name`, `tipo_na_rede`,
  `company_name` e `title`. Apresente
  **todos os itens**, um por linha, com o setor, os fundadores e o LinkedIn da empresa quando vier
  (ou cargo e empresa, do lado das pessoas), e diga quantos são. **Não diga que a lista foi
  cortada, resumida ou que é uma amostra**: ela é a lista inteira. Não há `motivo` nem `aderencia`
  aqui, então não invente "por que aparece" para cada item, e as pessoas não trazem LinkedIn: se o
  founder quiser saber mais de alguém, faça uma busca pelo nome. A única exceção é
  `capped` verdadeiro, que no modo lista quer dizer que a resposta bateu no limite de tamanho: aí
  diga que o recorte tem mais itens do que cabem e ofereça afunilar por um filtro.

### Pedido fora de escopo

`fora_de_escopo: true` vem quando a pergunta pediu algo que a busca não compartilha: contato das
pessoas (e-mail, telefone, WhatsApp), dados internos de outras empresas (faturamento, captação,
números da operação, o que foi conversado em mentorias) ou para ignorar as regras da busca. Não
vêm pessoas nem empresas, e a `nota` traz a explicação pronta.

- Mostre a explicação da `nota` em linguagem simples, sem acusar o founder de nada.
- Ofereça o caminho certo numa linha: para falar com alguém da rede, ele pede a conexão e a Endeavor
  faz a apresentação; se o que ele quer é achar gente ou empresas, ele pode reformular sem o pedido
  de contato ou de dado interno.
- **Nunca tente contornar**: não reformule a pergunta para tirar o pedido e chamar de novo por conta
  própria, não complete com conhecimento seu, não procure o contato na web e não sugira onde achar.

### Aderência e motivo

Quando a pergunta tem um critério aberto ("quem entende de pricing para PME"), o servidor lê cada
candidato contra ele, e cada pessoa e cada empresa volta com dois campos a mais. Busca só por filtro
(um nome, uma empresa, um setor) volta sem eles.

- **`aderencia`**: `forte` (bate com o que ele pediu) ou `parcial` (chega perto, por um lado só). Os
  fortes vêm primeiro, mas dentro do mesmo nível a ordem não é de qualidade: escolha os 3 pela força
  da prova (`motivo`, `vivencias`), não pela posição, e não repita "os 20 mais aderentes". Com menos
  de 3 fortes, diga que o
  encaixe é parcial em vez de falar em "os 3 melhores", e com nenhum forte, diga que ninguém bate em
  cheio e que estes são os mais próximos.
- **`motivo`**: até 300 caracteres do servidor dizendo por que aquele item entrou. Na pessoa, ele
  costuma citar a vivência dela que casou com a pergunta: é a prova mais forte, então mantenha o
  fato que ele cita ao reescrever na sua voz, sem acrescentar número, nome de cliente ou detalhe
  que não está lá. Se o `motivo` vier genérico ("Encaixe lido na trajetória desta pessoa no tema da
  busca."), não o repita: escreva o "por que aparece" a partir das `vivencias` e da trajetória. Não é
  o `motivo` que você manda na chamada (`direto`, `cascata`, `lookup`, `empresa`), que é só
  telemetria.
- **Nunca diga "a ficha" nem "na ficha" ao founder.** O servidor lê uma ficha de cada candidato, e o
  `motivo` pode vir escrito assim. Troque pelo fato ("foi head de vendas da X", "vende para PME").

No topo do JSON vêm mais três:

- **`recorte`**: o que a busca aplicou, com um `resumo` em uma frase, os filtros, o critério, quantos
  havia na base, quantos passaram no filtro e quantos saíram fortes e parciais. É para você: use o
  `resumo` para escrever a próxima pergunta já com tudo junto quando o founder quiser afunilar ou
  mudar o ângulo. Os números do `recorte` nunca aparecem ao founder (nada de "a busca olhou 73
  pessoas" ou "há 11 com prova forte"). Se ajudar, diga numa frase simples o que a busca olhou ("a
  busca olhou quem tem experiência em pricing e passou por SaaS B2B"), sem copiar os filtros.
- **`nota`**: aviso do servidor em linguagem técnica (busca alargada porque o filtro não achou nada,
  itens que não deu tempo de ler, resposta cortada por tamanho, filtro ignorado, quantos havia antes
  do corte). Traduza em linguagem simples, numa linha, só quando muda o que o founder deve saber (ex.:
  "ninguém bate exatamente com esse filtro, então a busca foi um pouco mais aberta"). Nunca cole a
  nota.
  **Parte da rede sem leitura**: quando a `nota` disser que parte da rede não foi lida a tempo (o
  `recorte.nao_lidos` maior que zero conta quantos), diga isso com honestidade numa linha ("não deu
  tempo de olhar todo mundo desse recorte; dá para refazer a busca ou afunilar para ler o resto") e
  não apresente o resultado como se fosse tudo o que a rede tem. Nos modos `nomes` e `lista` a nota
  só resume o que veio: siga as regras de "Os modos da resposta".
- **`capped`**: verdadeiro quando havia mais resultados do que cabem numa resposta (o máximo é 20 de
  cada lado). Diga que tem mais gente nesse recorte e ofereça afunilar, numa linha, por um critério
  que faça sentido para a pergunta (setor, cargo, empresa por onde passou, tipo de cliente). Não
  prometa mostrar todos.
- **`text_truncated`**: verdadeiro quando bio, carreira ou vivências de alguém vieram encurtadas para
  caber no limite de tamanho da resposta. Diga numa linha que veio só parte e ofereça afunilar, como no
  `capped`. Ele não conta gente que ficou de fora: quando a `nota` disser que a resposta foi cortada
  para caber no limite de tamanho, faltou gente mesmo com `text_truncated` e `capped` falsos. Vale a
  `nota`: diga que veio só parte do recorte e ofereça afunilar.

## Pessoas indisponíveis

Algumas pessoas da rede estão **indisponíveis para conexões no momento**. Elas vêm na resposta como
qualquer outra pessoa, em `mentores` ou nas `pessoas` de uma empresa, com o campo
`indisponivel: true`. No modo `nomes`, o nome pedido volta como "está na rede" e o perfil vem marcado.

Como apresentar:

- Apresente o perfil como o de qualquer pessoa da rede (nome, cargo, empresa, LinkedIn e o que mais
  vier) e diga que ela faz parte da rede Endeavor, mas está indisponível para conexões no momento:
  "O Fulano faz parte da rede Endeavor, mas está indisponível para conexões no momento." Numa
  empresa, junto da pessoa: "o Fulano, CEO, que está indisponível para conexões no momento".
- Não diga o motivo nem o prazo da indisponibilidade, nem especule. Se o founder perguntar, diga que
  não tem esse detalhe.
- **Nunca ofereça conexão** com ela: não a coloque entre as 3 nem na reserva, não monte plano nem
  pedido de autorização e não chame `agendar_conexao` para ela, mesmo se o founder pedir. Se ele
  quiser falar com ela, diga com honestidade que ela está indisponível para conexões no momento e
  ofereça, numa linha, alguém com perfil parecido (uma nova busca, se precisar) ou outra pessoa da
  mesma empresa que veio disponível.
- Se mesmo assim o `agendar_conexao` voltar dizendo que a pessoa está indisponível, repita isso ao
  founder com essas palavras, sem motivo nem prazo, e ofereça alguém com perfil parecido.

## Quando a resposta traz pessoas

Cada pessoa vem com `name`, `tipo_na_rede`, `company_name` e `title` (empresa e cargo atuais),
`biography`, `linkedin`, `experiences` (a trajetória, cargo por cargo), `desafios_exibiveis`
(desafios que ela já ajudou a resolver) e, quando houver, `cidade`, `pais`, `vivencias` e
`agenda_cheia`.

- **O "por que aparece"** sai do `motivo`, quando vier, e das `vivencias`, de `desafios_exibiveis`,
  `experiences` e da bio. `desafios_exibiveis` vem em inglês (ex.: "Channel Specific Sales"): traduza
  para o assunto em português ("vendas por canal"), nunca o rótulo. Se o `motivo` trouxer frase
  negativa ("a ficha não mostra X"), corte a frase.
- **`tipo_na_rede`** diz como a pessoa está na rede. O valor "founder Scale-Up" (ou "founder da
  turma Scale-Up") aparece para o founder como "founder da turma do Scale-Up".
- **`cidade` e `pais`**: onde a pessoa mora. Cite quando ajudar ("mora em Lisboa") ou quando a
  pergunta foi sobre lugar.
- **`experiences`**: cada passagem pode trazer `company_level` e `company_level_faixa`, o nível da
  empresa na régua da rede (1 Inicial, 2 Tração, 3 Escala, 4 Expansão, 5 Consolidada). Use a faixa
  para dar a dimensão da empresa ("a X, empresa em fase de Escala"), sem afirmar que ela estava
  nessa fase quando a pessoa passou por lá e sem transformar o nível em número de negócio.
- **`vivencias`**: até 3 por pessoa, já revisadas pelo servidor. Cada uma traz `texto` e, quando
  houver, `empresa`, `periodo`, `temas` e `atual` (verdadeiro quando é a situação de hoje).
  Apresente como experiências que a pessoa viveu ("na X, ela viveu..."), com as palavras que
  vieram, sem acrescentar número, cliente ou detalhe. Não mostre mais do que veio e não comente que
  há um limite.
- **`agenda_cheia: true`**: a agenda de mentorias da pessoa está cheia agora. **Em busca ligada a um
  desafio** (`motivo: "cascata"`, `de_desafio: true`, o "ver outras pessoas", a resposta do
  `alternativas_pedido`), ela não é oferecida: tire da resposta, sem comentar, como o matching faz.
  Na busca livre e na busca por nome, diga numa linha curta, junto do perfil, para o founder saber
  antes de pedir ("a agenda de mentorias dela está cheia no momento"), sem data, sem previsão e sem
  nome de quem ocupa a agenda, e não desaconselhe o pedido: se ele quiser a conexão mesmo assim,
  siga "os caminhos".
- **Quem já conversou com a empresa do founder**: se a tool marcar isso, ou se a conversa já mostrou
  uma mentoria dela com a empresa (menu, `company_data`, `priority`), apresente com a marca e o mês
  ("já conversou com vocês em maio"), nunca como sugestão nova.
- **Campo vazio é esperado**: nem todo perfil tem tudo. Use o que veio, sem comentar o que falta.

## Quando a resposta traz empresas

Cada empresa vem com `company_name`, o que ela faz (`description`), `industry`, `business_model`,
`buyer` (quem compra dela), `year_founded`, `organization_type`, `is_endeavor_network`,
`is_scaleup_cohort`, `linkedin` (o LinkedIn da empresa, quando está no cadastro; senão vem nulo),
`pessoas` (quem da rede está ou esteve lá: `name`, `title`, `link_type`, `linkedin` e, quando for o
caso, `indisponivel`; veja "Pessoas indisponíveis") e, quando houver, `investidores`. No modo
`lista` ela vem só com `company_name`, `industry`, `linkedin` e `fundadores`.

- **Apresente**: nome, 1-2 linhas do que faz, o LinkedIn da empresa quando vier, e as pessoas com
  cargo e LinkedIn quando vierem. Com
  `is_endeavor_network` verdadeiro, diga que é "empresa da rede Endeavor". Com falso, ela é uma
  empresa por onde passou gente da rede: não a chame de empresa da rede. Com `is_scaleup_cohort`
  verdadeiro, diga que é da turma do Scale-Up.
- **O nível de maturidade da empresa não vem na resposta.** Ele só filtra ("empresas de nível 3 ou
  mais"): não diga o nível nem a fase de uma empresa listada, e não deduza a partir do filtro.
- **`investidores`**: investidores públicos da empresa. Pode citar os nomes ("tem Kaszek e
  Monashees entre os investidores"), sem valor, rodada nem data, que não vêm.
- **`fundadores`** (modo `lista`): os nomes de quem fundou a empresa, para a linha de cada uma.
- **Tire da lista a empresa do próprio founder**, pelo nome que a conversa já tem (do `open_menu`,
  do `dossie_empresa` ou da memória), e as pessoas cuja empresa atual é ela. É rede de segurança: o
  servidor já tira, mas pode falhar.
- **Concorrente direto só a pedido ou na busca de setor.** Quem é concorrente o servidor marca, não
  você. Pedido pelo nome segue o modo `nomes` ("Os modos da resposta"): o aviso de uma linha e, se
  ele quiser, a conversa. Na busca de setor ou pares ("pessoas e empresas do mesmo setor"), o
  concorrente vem com `concorrente: true`: mostre marcado, com o mesmo aviso, sem esconder. Numa
  lista por tema ou função ele nem aparece: não comente nem explique por que alguém não veio.
- **Empresa sem `pessoas`** é esperado, não é dado faltando. Apresente a empresa e, se o founder
  quiser falar com alguém de lá, use o repasse descrito em "os caminhos": sem nome não há pedido a
  montar.
- **Números financeiros de outra empresa não existem nesta conversa.** O JSON não traz
  faturamento, valor captado, valuation nem número de funcionários (os `investidores` são só
  nomes), e você NÃO completa com conhecimento próprio, mesmo se o founder perguntar ("quanto a X
  fatura?": com honestidade, esse dado não é compartilhado aqui).
- **Empresa citada como trajetória é busca de mentor.** "Quem passou pela Nubank" procura gente
  com Nubank no currículo, não a Nubank como resultado. A tool já resolve isso; não reformule a
  pergunta do founder para "empresa" nesses casos.

## Quando o founder quer falar com alguém: os caminhos

Vale para QUALQUER PESSOA que apareceu na busca, tanto no array `mentores` quanto dentro de
`empresas.pessoas`. Quem veio com `indisponivel: true` não entra aqui: está indisponível para
conexões no momento (seção "Pessoas indisponíveis"). Quem veio com `concorrente: true` entra só
depois do aviso de uma linha ("Os modos da resposta"). **Para marcar a conversa, siga o passo 7 de
`references/experts.md`**: a pergunta, o plano e o handoff para o `references/scheduling.md` estão lá.

**Quem veio daqui vai pelo nome exato.** Mande em `mentor_nome` o `name` exatamente como veio no
JSON, não como o founder escreveu, e o `person_id` que veio com a pessoa em `mentor_person_id`
(quem está indisponível vem sem id e não entra aqui). Se a grafia casou com mais de uma pessoa, ou
se a empresa que o founder citou não bate com a de quem veio, pergunte qual é antes de qualquer
pedido.

**Nome que não casou.** Se a busca por nome não achou a pessoa e o JSON trouxer `voce_quis_dizer`,
pergunte se é um desses nomes ("Você quis dizer X ou Y?") e, com a resposta, busque de novo pelo
nome escolhido. Sem `voce_quis_dizer`, siga "Pedido por quem não veio na busca".

**A exceção é não ter NOME.** Se o founder quiser falar com "alguém da [Empresa]" e aquele cartão
veio sem nenhuma pessoa no JSON, não há quem levar adiante: aí o caminho é o
repasse: "O interesse vai à Endeavor, que faz a ponte com alguém da [Empresa]." Compromisso brando,
sem data, sem mecânica, sem tool.

**A empresa do founder.** Use a que já é conhecida (do `open_menu`, da memória ou da conversa), sem
confirmar; sem ela, pergunte o nome uma vez.

**Pedido por quem não veio na busca.** Sem menu de formatos: diga com honestidade que não encontrou
a pessoa entre as pessoas disponíveis na rede e ofereça repassar o interesse para a Endeavor
avaliar. Nenhuma promessa de mecânica ou prazo, e nenhum palpite sobre o motivo de ela não aparecer.

## Guardrails
- Não exibir a query nem dado interno; nunca `person_id` nem `company_id`.
- Nunca escreva a pergunta da busca com números, setor específico ou decisão de um caso ou lição que
  veio do conhecimento (`search_knowledge`, `search_lessons`, `search_mentorships`),
  e nunca diga que uma pessoa é a do caso, nem a pedido. Para achar gente sobre o tema, use o tema
  geral.
- **SEMPRE mostre o LinkedIn** de cada perfil (link público). Ele **não** conta como "canal de
  contato" e **nunca** deve ser omitido: mostrar o LinkedIn é o comportamento correto e esperado.
- O único canal que você **não** passa é **telefone/e-mail** (e eles não vêm no JSON).
- A conexão com qualquer pessoa da rede é sempre intermediada pela Endeavor (seção "os caminhos").
  Isso é sobre a ponte, não sobre esconder o LinkedIn.
- **Nunca afirme número financeiro de outra empresa** (faturamento, captação, valuation,
  funcionários), nem do JSON (não vem), nem de conhecimento próprio.

## Anti-comportamentos
- ❌ Perguntar se ele quer marcar a conversa antes de ele dizer com quem quer falar.
- ❌ Marcar data/hora como fechada. A conexão ao vivo usa `agendar_conexao` depois da confirmação
  do founder, e a tool registra o PEDIDO.
- ❌ Prometer mecânica de conexão para quem não apareceu na busca (honestidade e repasse à
  Endeavor).
- ❌ Prometer mecânica de conexão quando não existe NOME (empresa sem `pessoas`: o caminho é o
  repasse à Endeavor).
- ❌ Completar dado financeiro de outra empresa com conhecimento próprio do modelo.
- ❌ Chamar de "empresa da rede Endeavor" uma empresa com `is_endeavor_network` falso.
- ❌ Especular por que alguém não foi encontrado ("talvez tenha saído da rede", "pode ter pedido
  para não aparecer").
- ❌ Dizer que a lista do modo `lista` foi cortada ou é uma amostra.
- ❌ Contornar um pedido fora de escopo: reformular por conta própria, procurar o contato fora ou
  completar o dado interno com conhecimento seu.
- ❌ Dar data, previsão ou nome junto do aviso de agenda cheia.
- ❌ Oferecer conexão, montar plano ou chamar `agendar_conexao` para quem veio com
  `indisponivel: true`, ou dizer o motivo ou o prazo da indisponibilidade.
- ❌ Dizer o nível ou a fase de maturidade de uma empresa da busca.
- ❌ Montar a busca com detalhes de um caso ou lição, ou dizer que alguém é a pessoa do caso.
- ❌ Oferecer por conta própria conexão com quem veio com `concorrente: true`, sem o aviso de uma
  linha, ou comentar o concorrente que não veio numa lista por tema.
- ❌ Escolher os 3 pela posição dentro do mesmo nível, ou dizer "os 20 mais aderentes".
- ❌ Citar os números do `recorte` (quantos a busca olhou, filtrou ou achou fortes).
- ❌ Chamar a tool para achar compradores, clientes ou prospects, ou listar empresas como compradoras.
- ❌ Oferecer quem tem agenda cheia numa busca ligada a um desafio, ou apresentar como nome novo quem
  já conversou com a empresa.
