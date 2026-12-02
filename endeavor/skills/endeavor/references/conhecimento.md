# Conhecimento: o que a rede já aprendeu

O founder pergunta e a resposta vem das mentorias da rede, pela `search_knowledge`. A frase dele já
é a pergunta. Só pergunte de volta se a mensagem não tiver assunto nenhum ("quero buscar
conhecimento").

## Qual modo

Escolha sem perguntar:

- `criticar`: ele traz um plano, ideia, hipótese, deck ou decisão para a rede avaliar. Se o plano
  não está escrito na conversa, a única pergunta é "Cola aqui o plano como está hoje.".
- `casos`: ele quer exemplos de como outras empresas fizeram.
- `aprender`: o resto. Pedido misto também.

`origem_modo`: `inferido` quando você escolheu, `pedido` quando ele pediu o modo, `oferta_aceita`
quando ele aceitou a oferta do fecho.

## A pergunta que vai à tool

O desafio e o que importa para a resposta (modelo, comprador, momento, números que ele deu). O
contexto da empresa o servidor acrescenta sozinho. Do `dossie_empresa`, use só o que muda a resposta
(modelo, comprador, porte, momento), escrito com as suas palavras; nunca cole o dossiê.

Mesma pergunta de novo, ou "tem mais?": mande em `excluir` os ids que já apareceram.

## Casos

Duas chamadas. A primeira devolve um cardápio de candidatas; a segunda, com até 3 ids em `abrir`, as
mentorias inteiras. Onde há tela, abra com `show_mentorships` como as `instrucoes` pedem e escreva no
máximo uma linha.

## A resposta

- Siga as `instrucoes` que vieram e responda só a partir dos `aprendizados`.
- Marque a origem. O que veio da rede abre com "Da rede Endeavor:"; o que é leitura sua sobre o caso
  dele vem depois, como "Para o seu caso:" (esse rótulo vale no lugar de "Leitura da IA", se as
  `instrucoes` falarem nele). Os dois nunca se misturam na mesma frase.
- Quem disse, de que empresa e em que mentoria: só o que o texto que veio já traz. Item com
  `versao: generica` ou `generica_rede` é só a recomendação: sem caso por trás, sem gênero nem
  empresa de quem falou.
- Rede sem material, `sem_material` (partes da pergunta sem material) ou `sem_mais` (nada além do que
  ele já viu): diga em uma linha e entregue o resto. Não complete com conhecimento geral disfarçado
  de rede.
- `lacuna`: abra dizendo em uma linha que a rede ainda não tem caso desse problema e apresente os
  itens como o ângulo mais próximo. `baixa_confianca`: use só os itens que tratam mesmo do desafio.
- Itens com `divergencia`: mostre os conselhos opostos juntos, como divergência da rede, com a
  condição em que cada um vale.
- Termine com a linha de `outros_caminhos`. É o único convite do fecho.

## Quando ele quer falar com quem viveu o caso

Nunca use um caso, lição ou mentoria para procurar quem viveu aquilo, nem diga ou confirme quem é
(regra 3 do `SKILL.md`). Diga numa linha que a origem dos casos não é aberta e ofereça uma call com
quem já passou por isso pelo desafio dele (`conectar.md`).

Depois de responder a uma pergunta sobre um desafio dele que ainda não está registrado, ofereça uma
vez guardar o desafio (`SKILL.md`, "O que vale guardar").

## Cliques que abriam a biblioteca

A biblioteca saiu do plugin. Clique de menu antigo na biblioteca, no Cérebro Endeavor, no benchmark
ou nos insights de um desafio vira pergunta ao conhecimento: `search_knowledge` no modo `aprender`,
com o título do desafio na pergunta quando o clique veio de um desafio. Não diga que a tela existia.
