# Briefing de conexão: os dois documentos

Entra em cena no passo 3 do `scheduling.md`, antes do bloco do WhatsApp: componha o convite e
os dois briefings (com a pesquisa na web) antes de mostrar o bloco, para que depois do `Enviar
convite` só falte a chamada. Você compõe **dois documentos** que a Endeavor entrega antes da
conversa: um para o mentor e um para o founder. Eles vão nos campos `briefing_mentor` e
`briefing_founder` da mesma chamada de `agendar_conexao` (passo 4).

**Você não escreve HTML.** Você preenche campos, e o servidor monta o documento com a identidade
visual da Endeavor. Se você mandar markup, ele vai aparecer escapado no meio do texto.

## Regras que não se quebram

- **Os dois juntos ou nenhum.** Não existe pedido com um só. Se você não conseguir compor um dos
  dois, chame a tool sem nenhum dos campos: o pedido de conexão entra do mesmo jeito, e o servidor
  monta uma versão curta dos dois documentos.
- **O que o founder acrescentou no passo 3** (o campo livre: um detalhe do desafio, o que já
  tentaram, o que ele quer sair sabendo) entra no `contexto` ou nos `temas` do documento do mentor.
  É o lugar dele: o WhatsApp tem texto fixo.
- **Briefing nunca atrasa a conexão.** Se algo der errado na composição, o pedido vai sem os
  documentos. Não avise o founder que faltou briefing e não pergunte se ele quer. Recusa do servidor
  segue a regra única do passo 4 do `scheduling.md`.
- **Nada de meta-conversa dentro do documento.** Nenhuma etiqueta de origem, nenhuma nota de rodapé
  explicando de onde veio um dado, nenhuma frase que fale com o leitor sobre como o documento foi
  montado. O leitor não sabe que existe uma IA no meio, e não é papel do documento contar.
- **Nenhum número sobre a trajetória do mentor**, nos dois documentos. Nem valor, nem múltiplo, nem
  proporção, nem contagem de conta ganha. Vale papel, empresa, período, setor, mercado e a natureza
  do movimento. Detalhe em "o que nunca entra".
- **O documento do founder não afirma nada sobre a cabeça, o estilo ou o preparo do mentor.** Você
  não sabe como ele pensa, o que ele vai perguntar, nem se ele vai estudar a empresa antes.
- **Do founder, só o que ele falou NESTA conversa.** Nada que ele tenha dito em mentoria com outro
  mentor entra no documento do mentor, mesmo estando no dossiê.
- **Do dossiê e da varredura entram só fatos da empresa**: o que faz, modelo, porte, mercado,
  produtos. Nada de mentoria, nota de sessão, transcrição ou o que ele disse a outro mentor.
- **Sem travessão.** Vírgula, ponto, parênteses ou dois pontos.

## O que o servidor faz, e você não faz

- O HTML, o CSS, a paleta e a tipografia.
- A marca d'água com o nome do mentor.
- O logo e o rodapé.
- O cabeçalho com título, data e a nota de confidencialidade.
- A **abertura**: não mande `mentor_recorrente`. O servidor confere na base se o mentor já mentorou.
- O bloco **"Como funciona uma mentoria na Endeavor"**, que entra por padrão junto com a abertura.
- O **perfil do mentor no documento do founder**, lido do cadastro: as linhas "Hoje" e "Trajetória"
  do `mentor_resumo` e, quando você não manda `operou`, os papéis com empresa e período.
- O **formato da conversa**: com `intencao` fora de mentoria ou `participantes` acima de 1, a linha
  "Tipo de conversa" e a de participantes entram no topo dos dois documentos. Não as escreva; só
  deixe o `contexto` e os `temas` coerentes com o formato (numa conversa de parceria, o que o founder
  quer propor e o que a pessoa precisa saber para avaliar, não o que ele quer aprender).

**A formatação que os campos aceitam é só esta, e é o que o documento aprovado usa:**

- `**assim**` vira negrito. Serve para o termo que o documento inteiro gira em torno (uma vez por
  campo, no máximo) e para a frase de abertura de cada ponto do `preparar`.
- Linha em branco no `contexto` separa parágrafo. Use uma: o primeiro parágrafo apresenta, o
  segundo diz o que está em jogo.
- Qualquer outra tag ou marcação sai como texto na cara do leitor. Não tente.

## Documento 1: o que o mentor recebe

Cinco blocos. A estrutura é a do briefing que a Endeavor já usa há tempo com mentores, e não é para
ser reinventada por conexão.

### `contexto`

Prosa, dois a quatro períodos. O que a empresa faz em uma frase, o momento dela em seguida, e o
paralelo com a trajetória do mentor fechando. Não abra com saudação: o servidor cuida disso.

O paralelo é o bloco que decide se o mentor lê o resto. Tem que ser específico daquele mentor. "Pela
sua experiência montando o time de vendas enterprise" serve. "Pela sua vasta experiência em gestão"
não serve para ninguém.

### `empresa_resumo`

De cinco a oito linhas, cada uma com `rotulo` e `valor`. As cinco primeiras são fixas, nesta ordem:

| `rotulo` | `valor` |
|---|---|
| Fundação | Ano e cidade |
| Modelo | O que vende e como cobra, em uma linha |
| Escala | Porte de operação: clientes, funcionários, perfil de cliente |
| Captação | Estágio, rodada e investidores, **só de fonte pública** |
| Produtos | Os produtos centrais e a sequência entre eles |

Da sexta em diante você nomeia, com a regra de "extras" mais abaixo. Numa fintech pode valer uma
linha de regulatório; numa empresa de infraestrutura, o motion de vendas. Não complete a tabela só
para ela ficar com seis linhas.

A linha **"Na Endeavor"** (se a empresa é Empreendedora Endeavor ou está no Scale-Up, com o ano em
que foi selecionada) é escrita pelo servidor, a partir do cadastro, e entra sozinha no topo da
tabela. Não escreva essa linha: se você mandar uma com esse rótulo, ela é descartada.

### `diferenciais`

De três a cinco itens, cada um com `titulo` e até dois `pontos`. O título é a afirmação, e os pontos
são a evidência. Isto não é lista de qualidades: é o que explica por que a empresa abriu espaço num
mercado que já tinha dono. Se um item serviria para qualquer concorrente dela, ele não é
diferencial.

### `temas`

Um ou dois. Cada um com `titulo` (o tema em duas ou três linhas, que aparece destacado) e
`valorizaria` (três a cinco pontos do que o founder valorizaria ouvir daquele mentor
especificamente).

Um tema é melhor que dois quando a conversa tem foco. Dois quando o desafio tem duas frentes e o
mentor cobre as duas. Nunca três: uma hora não dá.

Os pontos de `valorizaria` são as perguntas do founder traduzidas para a experiência do mentor.
Cada um tem que ser respondível por aquela pessoa, e por poucas outras.

### `pares`

De três a seis, cada um com `nome` e `porque` em uma linha. Empresas de referência no mercado da
empresa do founder, não necessariamente concorrentes. Serve para o mentor calibrar o tabuleiro em
dez segundos. Só de pesquisa pública.

## Documento 2: o que o founder recebe

Seis blocos. É o **espelho inverso** do documento do mentor: onde lá se descreve a empresa, aqui se
descreve o mentor, e os dois últimos blocos preparam o founder para a hora.

### `contexto`

Prosa, dois a três períodos. Abre nomeando o mentor, o que ele faz hoje e o vínculo com a Endeavor.
Depois, o paralelo, do lado de cá: o que o founder precisa agora e onde a trajetória do mentor
encosta nisso. É o mesmo cruzamento do outro documento, escrito para o outro leitor.

### `mentor_resumo`

Opcional, até oito linhas no total. "Hoje" e "Trajetória" o servidor monta pelo cadastro e abrem a
tabela; se você mandar uma linha com um desses rótulos, vale a do servidor. Mande só as linhas que o
cadastro não cobre, nesta ordem, e só as que têm dado na conversa:

| `rotulo` | `valor` |
|---|---|
| Expertise | As áreas em que ele tem repertório, não adjetivos |
| Setores onde operou | Os setores das empresas em que ele trabalhou |
| Perfil | Operador, founder, investidor, conselheiro. O que ele é, não como ele é |

Linha sem dado não vai, e nada é deduzido: perfil de cliente, geografia ou setor que a trajetória
não mostra ficam de fora. Com dado parcial, a linha fica no nível mais geral que ele mostra (por
exemplo, só o setor). Sem nenhuma das três, omita o campo.

Nada aqui descreve comportamento. "Provoca muito", "chega preparado", "gosta de números" não entram.

### `operou`

Opcional, até quatro itens, cada um com `titulo` (papel, empresa e período) e até três `pontos`.
O seu, quando vem, substitui inteiro o do servidor, que traz os papéis do cadastro sem pontos. Então
mande só quando a conversa mostrou o movimento de pelo menos dois papéis; com menos, omita. Os
pontos dizem **o que a empresa era e o que mudou na gestão dele**, sem quantificar. "Montou a
máquina de vendas saindo da venda liderada pelos sócios" entra. "Multiplicou a receita por dez" não.

Este bloco é o que faz o founder confiar no encaixe, então prefira o movimento específico ao cargo
genérico. "CRO de SaaS B2B" diz menos que "entrou quando a venda era toda dos sócios e saiu com time
comercial rodando".

### `temas`

Um ou dois, cada um com `titulo` e de dois a quatro pontos em `explorar`. Mesmos temas do outro
documento, virados para a perspectiva do founder: o que **ele** deve levantar, não o que o mentor
sabe. "Como ele estruturou a passagem da venda dos sócios para o time" é do founder. "Ele pode
explicar sobre estruturação de time" é descrição.

### `levar`

De quatro a dez linhas, escolhidas pelo desafio e pelo objetivo da call. Cada uma com `pergunta` (o
que pode ser perguntado na call) e `levar` (o que o founder deve ter na cabeça).

**Nenhum número da base entra aqui.** A coluna `levar` é orientação em texto, e a razão é simples: o
founder pensa melhor nos números dele do que relendo os nossos, que podem estar velhos ou
divergentes. "Quanto os maiores clientes representam do total" está certo. "Seus três maiores
clientes são 40% da receita" está errado, mesmo que a base diga isso.

O critério é um só: cada linha é algo que o founder precisa ter na cabeça para tirar o máximo desta
call, dado o desafio e o que ele quer sair dela. Não existe lista fixa: uma call de captação, de time
ou de produto pede linhas diferentes de uma de vendas. Linha que serviria a qualquer call fica fora.

### `preparar`

Três ou quatro pontos. Orientação de como usar a hora, não sobre o mentor. Uma hora dá para uma
decisão, não para três. Feche com uma linha sobre onde o repertório do mentor é mais fundo, que é a
única parte deste bloco que muda por conexão.

Cada ponto abre com a instrução em negrito e o resto explica: `**Chegue com a pergunta de
verdade.** "Como eu escalo o time comercial sem comprimir a margem" rende muito mais que "como eu
vendo mais".`

## De onde vem o conteúdo

| Bloco | Fonte |
|---|---|
| Contexto e temas: o porquê da call | Com desafio, a ficha do `priority` `acao: "listar"` (título, contexto, perguntas-chave), lida antes do passo 3. Sem desafio, a pauta que o founder disse nesta conversa. Os dois, mais o que ele contou aqui |
| Paralelo, nos dois documentos | O que a lista e o saber mais do `match_feedback` mostraram da pessoa (ou o resultado do `buscar_rede`), mais o que o founder falou nesta conversa |
| Empresa: fundação, modelo, escala, produtos | `dossie_empresa`, sempre lido antes do passo 3 (uma vez por conversa) |
| Empresa: captação | **Só pesquisa pública.** Nunca o valor de captação que a base traz |
| Diferenciais competitivos e pares | Pesquisa na web no turno, ancorada no que a varredura e o dossiê dizem do modelo |
| Mentor: "Hoje" e "Trajetória" | O servidor, pelo cadastro. Você não manda |
| Mentor: o resto | O card do `show_matches`, o saber mais e a linha do menu, que já estão na conversa. Faltando dado para o paralelo, UMA chamada de `buscar_rede` com todos os nomes da fila juntos |

Sobre a captação: a base tem esse campo e ele erra com frequência, porque é cadastro e não é
atualizado a cada rodada. Fonte pública é mais correta e é dizível a um terceiro. Se a pesquisa não
achar nada confiável, deixe a linha com o estágio só ("Series A") ou omita.

Sobre a pesquisa: ela é a parte mais lenta da composição. Faça uma busca por bloco, não uma por
linha, e não vá atrás de número que você não vai usar.

**Não entram como fonte:** o `company_data` (mentorias, notas de sessão e pedidos são histórico; ele
serve só para conferir pedido repetido no `scheduling.md`) e a memória do Claude (pode trazer coisa
de outra conversa, que ninguém conferiu).

**Desafio e dossiê ausentes não são motivo para pular o documento.** Sem desafio, a pauta dá o
contexto; sem dossiê, o cadastro que o servidor junta dá o resumo da empresa. Se mesmo assim faltar o
que dizer, mande o pedido sem os dois campos: o servidor monta uma versão mais curta pelo cadastro,
pelo dossiê e pelo desafio ou pela pauta. Nunca diga ao founder que o documento não foi, nem por quê.

## O que nunca entra no documento do mentor

Esta lista **não tem rede de segurança do lado do servidor**. Se passar aqui, chega ao mentor.

- ❌ **Nome de cliente do founder.** O dossiê cita clientes nomeados em casos de valor entregue.
  Contar isso a um terceiro entrega quem compra dele.
- ❌ **Penetração da carteira da Endeavor.** Coisas como "trinta das trinta e nove empresas do
  programa já são clientes" são leitura interna, e algumas empresas nem podem usar isso comercialmente.
- ❌ **Nome de outro mentor.** O dossiê cita quem já mentorou e atribui fatos por autor. Um mentor
  saber quem mais conversou com aquela empresa entrega o envolvimento de gente que não autorizou.
- ❌ **Nome de pessoa da rede citada em prioridade.** Founders, executivos e mentores aparecem
  nominalmente nos registros de desafio. Nenhum deles vai para o documento.
- ❌ **Leitura interna da Endeavor.** Status na rede, classificação de faixa, nota de mentoria,
  quantidade de mentorias, notas de relacionamento, nome do gerente da conta, e qualquer avaliação.
  A única exceção é a linha "Na Endeavor" do resumo da empresa, que o servidor escreve; você não
  escreve nada disso.
- ❌ **Número marcado com ⚠ no dossiê.** O dossiê sinaliza dado divergente, desatualizado ou com
  erro de transcrição de propósito. Quando há dois números para a mesma coisa, não escolha: prefira o
  que o founder falou nesta conversa, ou não cite número nenhum.
- ❌ **Qualquer coisa que o founder tenha dito em mentoria com outro mentor**, nota de sessão ou
  trecho de transcrição. Está no dossiê porque é memória da Endeavor, não porque é dizível a
  terceiros.
- ❌ **E-mail ou telefone de qualquer pessoa**, mesmo que venha num retrato da empresa.
- ❌ **Tabela, JSON ou trecho colado de saída de tool.** Você reescreve em prosa. A saída do
  `dossie_empresa` é memória de trabalho sua.

## O que nunca entra no documento do founder

- ❌ **Quantificação da trajetória do mentor.** Nem "de dez para cem milhões", nem "multiplicou por
  dez", nem "cortou o ciclo pela metade", nem "nove das dez maiores do setor", nem percentual, nem
  valor de aquisição ou de saída.
- ❌ **Caracterização de pessoa ou de conduta.** Estilo, viés, temperamento, conflito de interesse,
  o que ele costuma fazer em mentoria. Nada disso.
- ❌ **Previsão de comportamento.** "Ele vai perguntar", "ele vai reenquadrar", "ele chega tendo
  estudado a empresa". Você não controla o que o mentor faz, e prometer isso ao founder cria
  expectativa que a Endeavor não sustenta.
- ❌ **Nota, avaliação ou quantidade de mentorias do mentor.** Nem a que a própria empresa deu: no
  chat ela pode ver as próprias avaliações (`references/my-data.md`), mas o documento não as leva.
- ❌ **Nome de outra empresa que ele mentorou.**

## Extras: quando vale trazer coisa nova

A parte fixa dos blocos existe para o documento ser reconhecível. Os extras existem porque cada
conexão é diferente.

**A regra de entrada é uma só:** um extra entra se mudar o que o leitor precisa preparar para **esta**
conversa. Se ele serviria em qualquer briefing daquela empresa, ou em qualquer briefing daquele
mentor, é currículo e fica fora.

**Teto de três extras por bloco.** O documento tem três páginas e parte do motivo de ele ser lido é
isso. O servidor descarta o excedente sem avisar.

## Exemplo hipotético, para calibrar extensão e ritmo

Empresa e mentor inventados, com o mesmo grau de detalhe que se espera de um caso real.

**Documento do mentor, `contexto`:**

> A Nortis vende software de gestão de frota para transportadoras de médio porte, em assinatura por
> veículo monitorado. Cresceram com a venda na mão da fundadora e chegaram a algumas dezenas de
> contas, e agora estão montando o primeiro time comercial: o processo que funcionava com ela não
> está passando para os vendedores novos, e o ciclo de venda alongou. É a virada que você operou na
> Vext, e é sobre isso que ela quer te ouvir.

**Documento do mentor, `temas[0]`:**

> `titulo`: Passar a venda da fundadora para um time, sem perder a taxa de fechamento que ela tinha
> na mão. O produto é técnico e o comprador é operacional, então o vendedor novo precisa de
> repertório que hoje só existe na cabeça dela.
>
> `valorizaria`:
> - Como você separou o que era processo do que era a pessoa, quando montou o time comercial da Vext
> - Que primeiro papel você contrataria aqui, vendedor ou pré-vendas, e por quê
> - Como você mediria os primeiros noventa dias de alguém nessa posição

**Documento do founder, `contexto`:**

> Esta é uma nota de contexto antes da sua call com Helena Braga, hoje sócia da Vext e mentora da
> rede Endeavor. O que vocês precisam agora é tirar a venda da sua mão sem perder a taxa de
> fechamento no caminho. A Helena entrou na Vext quando a venda era toda dos sócios e saiu de lá com
> time comercial rodando, num produto técnico vendido para comprador operacional, que é o seu caso.

**Documento do founder, `operou[0]`:**

> `titulo`: Vext, diretora comercial, 2018 a 2023
>
> `pontos`:
> - SaaS de gestão de operação industrial, vendido para indústria de médio porte
> - Entrou quando a venda era toda dos sócios e saiu com time comercial próprio rodando
> - Estruturou pré-vendas e passou o repertório técnico dos fundadores para material de venda

**Documento do founder, `levar[3]`:**

> `pergunta`: Concentração da receita
>
> `levar`: Quanto os seus maiores clientes representam do total. Se não estiver à mão, é o primeiro
> número a levantar antes da call.

## Anti-comportamentos

- ❌ Escrever HTML, markdown ou qualquer marcação dentro dos campos.
- ❌ Mandar um dos dois documentos sem o outro.
- ❌ Segurar o pedido de conexão porque a composição do briefing não fechou.
- ❌ Avisar o founder que o briefing não saiu, ou perguntar se ele quer um.
- ❌ Deixar a composição para depois do `Enviar convite`.
- ❌ Mandar `mentor_recorrente`.
- ❌ Mostrar ao founder o conteúdo do documento do mentor antes de enviar. O bloco do WhatsApp e a
  caixa do passo 3 já são a autorização, e o documento não vira preview.
- ❌ Colocar número da base no `levar`.
- ❌ Quantificar a trajetória do mentor em qualquer campo dos dois documentos.
- ❌ Afirmar estilo, viés, humor ou preparo do mentor.
- ❌ Prever o que o mentor vai perguntar ou fazer na conversa.
- ❌ Dizer no documento de onde veio um dado, ou explicar como o documento foi montado.
- ❌ Levar ao mentor nome de cliente do founder, de outro mentor, ou de pessoa da rede.
- ❌ Usar valor de captação que veio da base em vez de fonte pública.
- ❌ Usar número que o dossiê marca com ⚠, ou escolher entre dois números divergentes.
- ❌ Usar no documento do mentor algo que o founder disse em mentoria com outro mentor.
- ❌ Completar a tabela de resumo com linha que não muda nada, só para dar seis ou oito.
- ❌ Mandar no `mentor_resumo` linha sem dado, deduzida, ou com os rótulos "Hoje" e "Trajetória".
- ❌ Mandar no `levar` linha que não serve ao desafio e ao objetivo da call só para completar a lista.
- ❌ Escrever nos documentos a linha "Tipo de conversa" ou o número de participantes.
- ❌ Propor três temas.
- ❌ Usar jargão vazio: sinergia, ecossistema de inovação, jornada transformadora, empoderar,
  trajetória brilhante, referência no mercado.
