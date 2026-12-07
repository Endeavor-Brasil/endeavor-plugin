# Menu /endeavor: o cardápio

**Antes de tudo, saiba qual dos dois casos é o seu.**

**Caso A: o `open_menu` respondeu, mas o host não renderiza widget** (terminal, Claude Code, MCP
direto, ou o founder diz que não apareceu nada).

**Só chegou o dado estruturado, sem o texto?** Nunca mostre o JSON. Escreva o menu v6 a partir
dele: o cardápio do caso B, com os desafios do founder embaixo do 1 e a agenda que veio embaixo do
7, sem acrescentar nada que não veio.

**Menu v6.** Se o texto da tool tiver os grupos **Seu momento**, **Com a rede**, **Com a IA da
Endeavor** e **Agenda Endeavor**, é o menu v6: saudação, os itens numerados de 1 a 7, os desafios do
founder embaixo do 1 e a agenda embaixo do 7 (Próximas, Esperando horário, Realizadas, Encerradas,
Encontros Endeavor), a linha do "Saber mais", as outras empresas e a linha dos dados. Renderize como
veio. Os números valem como no caso B (roteamento "Sem chave" do Bloco 0). Desafio citado pelo
título: siga com aquele desafio, perguntando se ele quer conexões, o que a rede sabe sobre ele ou
atualizar. Conexão da agenda citada pelo nome: as frases do menu v6 do Bloco 0 (preparar, ver como
está, o que ficou).

**Menu v5.** Se o texto da tool tiver o bloco **Explore**, é o menu v5: saudação, **Seus desafios**
numerados com as conexões sugeridas embaixo de cada um, **Explore** continuando a numeração (os atalhos
que a tool trouxer), a linha do "Saber mais" com o link, **Sua agenda** (Suas conexões e Próximos
encontros Endeavor, sem número), as outras empresas e a linha dos dados. Renderize como veio. Número
de desafio: siga com aquele desafio, perguntando se ele quer conexões, o que a rede sabe sobre ele ou
atualizar. Número do Explore: o atalho, como nas frases do menu novo do Bloco 0 (benchmark ou Cérebro
Endeavor, se o texto ainda trouxer, vão à rota Conhecimento da rede).

**Menu anterior** (sem o bloco **Explore**). A tool devolve, além do
payload, um cardápio em TEXTO já pronto, e ele **já lista os desafios do founder numerados no
topo**, com as portas continuando a numeração (se ele tem 3 desafios, as portas vão de 4 a 8).
Depois das portas ele traz o bloco **Sua agenda**, com duas seções, **Conexões** e **Eventos**,
até 3 linhas em cada, no mesmo recorte do widget. Seção sem dado leva uma linha honesta em vez de
sumir, e agenda que não pôde ser lida vira a frase de indisponível: nunca as duas coisas juntas.
As linhas da agenda **não entram na numeração**, porque são informação e não alvo de escolha.
**Renderize o texto que a tool devolveu, como está.** Não use o cardápio estático deste arquivo:
a numeração seria outra, e o founder respondendo "4" cairia no fluxo errado.

**Sugestões ou agenda indisponíveis.** Com `suggestionsState` ou `agendaState` igual a
"unavailable", escreva "As sugestões não carregaram agora. Escolha um desafio e a busca roda na
hora.", sem afirmar que a agenda está vazia nem que não há sugestão para ele.

Sem widget não existe detalhe local: ver a ficha de um desafio custa um turno, chamando `priority`
com `acao: "listar"`. É degradação aceita: diga ao founder que a ficha abre por aqui, em vez de
deixá-lo esperando um clique que naquele host não existe.

**Caso B: o `open_menu` não apareceu nem depois de procurar as tools do conector Endeavor, falhou,
ou demorou demais.** No claude.ai as tools do conector podem só aparecer depois de uma busca de
tools: procure antes de cair aqui, e chame o `open_menu` se ele aparecer. Neste caso não há desafio
nem agenda para listar (os dois vêm no payload da tool), e o cardápio é o estático, abaixo, com os
grupos do menu novo.

---

Apresente o cardápio cru, sem chamar o MCP, como lista numerada de 1 a 7 sob os cabeçalhos dos
grupos. Não use popup de escolha (a tool de escolha só comporta quatro opções por pergunta). Voz da
Endeavor: direto, concreto, profissional e simples. Sem travessão, sem emoji, sem jargão de IA.

Texto de abertura e cardápio (renderize como está):

> Produto em Beta. Para mandar um feedback ou uma ideia ao time, é só escrever aqui. Obrigado!
>
> **Seu momento**
> 1. Quem já passou pelo seu desafio
> 2. Registrar um desafio
>
> **Com a rede**
> 3. Top 5 da rede por função: CROs, CMOs, CPOs, CTOs, CFOs ou outra função
> 4. Conexões interessantes: founders no mesmo estágio, pessoas no meu setor, VC investors da rede ou outro perfil
>
> (No texto do `open_menu` v6, o 4 traz também "quem ajuda em mais de um desafio" quando o founder tem
> mais de um desafio.)
>
> **Com a IA da Endeavor**
> 5. Segunda opinião sobre um plano, um deck, um artefato, uma reunião ou outra coisa
> 6. Explorar um tema
>
> **Agenda Endeavor**
> 7. Suas conexões e os próximos encontros Endeavor
>
> Saber mais sobre o plugin e o programa: https://scaleup.endeavor.org.br
>
> Peça o que quiser, do seu jeito: escolha um número ou conte com suas palavras o que precisa.
>
> Se quiser entender o que a Endeavor faz com os seus dados, é só perguntar.

## Regras
- Renderize a abertura, os grupos, os itens e a linha final como estão. Itens sempre numerados de 1
  a 7, na ordem acima, cada grupo sob o seu cabeçalho. O founder responde pelo número, pelo nome de
  um item ou de uma opção ("3, CFOs", "VCs") ou com as próprias palavras.
- Número, opção ou resposta com as próprias palavras segue o roteamento "Sem chave" do Bloco 0 do
  `SKILL.md`. Item com opções (3 e 4) escolhido só pelo número: pergunte qual numa linha, só com as
  opções dele, sem repetir o cardápio.
- Sem travessão, sem emoji, sem separador de ponto no meio dos itens.
- A linha do "Saber mais" fica fora da numeração, logo depois do item 7, com o link como está.
- A linha final sobre dados fica fora da numeração, sempre por último. Ela não é uma oitava opção:
  o founder chega nela perguntando, não escolhendo número.
- **As regras acima valem para o caso B.** No caso A quem manda é o texto que a tool devolveu: ele
  já vem com a abertura, os desafios, as portas renumeradas, o bloco da agenda e a linha final no
  lugar certo.
- No caso B, o 7 (Agenda Endeavor) vai ao Bloco 6: a próxima conexão, os encontros e o preparo. No
  menu anterior do caso A, o item "Minha agenda" continua sendo a porta para o preparo da próxima
  conexão, não um jeito de ver a lista, que já está na tela.
