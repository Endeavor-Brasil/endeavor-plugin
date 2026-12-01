# Conhecimento da rede: a conversa

Quem quer saber o que a rede já aprendeu, sem pedir gente: pergunta, desabafo ou troca de ideias. A
frase do founder vai direto à tool, sem pergunta antes; só pergunte o que ele quer saber quando a
frase vier vazia. Se o que ele quer é gente, e não conhecimento, é o Bloco 1. A oferta de conexão vem
no fim, numa linha, uma vez (com `search_knowledge`, é a de `outros_caminhos`).

## Qual tool

- **Com `search_knowledge` no catálogo, ela é a porta.** Escolha o `modo` sem perguntar ao founder:
  `criticar` quando ele traz um plano, ideia, hipótese, deck ou decisão (com prioridade); `casos`
  quando pede exemplos de como outras empresas fizeram; `aprender` no resto. Escreva a `pergunta` com
  o desafio e o perfil da empresa (modelo, comprador, momento), no nível do desafio. Siga as
  `instrucoes` e feche com a linha de `outros_caminhos`. Em `criticar` sem o plano escrito, a única
  pergunta é "Cola aqui o plano como está hoje.". Pedido de casos vai por ela, com `modo: casos`, e
  não pelo `search_mentorships`.
- **Sem `search_knowledge`:** pedido de casos ("como outras empresas resolveram", "como alguém fez")
  vai ao `search_mentorships`, se estiver no catálogo, em duas chamadas como no contrato abaixo, sem
  oferecer o Cérebro Endeavor na resposta; se ela disser que a rede não tem mentoria sobre o tema, use
  o `ask_gtm_insights`. O resto vai ao `search_lessons`, se estiver no catálogo, com o desafio em
  texto e o contexto da empresa, ou ao `ask_gtm_insights`, com o `desafio_id` quando a conversa for
  sobre um desafio registrado. Escreva a partir do que voltar, seguindo as `instrucoes`.

## Chaves da tela do Cérebro Endeavor

- `perguntar_inteligencia`: esta rota, com a frase do founder.
- `aprofundar_priority:<id>`: esta rota, com a frase do founder e esse desafio.
- `aprofundar_topico:<ids>`: `ask_gtm_insights(pergunta: a frase do founder, empresa, abrir: [<ids>])`.
  Os ids vêm separados por vírgula: cada um vira um item de `abrir`. Esses ids são do material da
  Biblioteca e só valem no `ask_gtm_insights`.
- `aprofundar_conteudo:<id>`: `ask_gtm_insights(pergunta: a frase do founder, empresa, abrir: [<id>])`,
  pelo mesmo motivo.

## O que cada tool pede (além da description)

O `open_library` está no `SKILL.md`, porque também é chamado direto do menu.

- `search_knowledge(pergunta, modo, origem_modo?, limite?, abrir?, excluir?)`: síncrona, só existe com
  a Memória da Rede (ambiente de teste). `modo` `aprender` (o que a rede aprendeu), `casos` (mentorias
  inteiras, em duas chamadas como o `search_mentorships`) ou `criticar` (um parecer sobre o plano do
  founder: o que a rede confirma, o que contesta, o que falta testar). `origem_modo` diz se o modo foi
  `inferido`, `oferta_aceita` ou `pedido`. Não recebe empresa nem `desafio_id`: o perfil da empresa
  vai escrito na `pergunta`, no nível do desafio (guardrail dos argumentos do `SKILL.md`). Termine com
  `outros_caminhos`, o único convite do fecho. Nunca diga quem respondeu um caso nem ofereça conexão
  com essa pessoa.
- `search_lessons(pergunta, limite?, modo?)`: síncrona, só existe com a Memória da Rede. Lições e
  casos vividos das mentorias, na versão que pode chegar ao founder. Devolve `aprendizados` (`texto`,
  `temas`, `mecanismos`, `motivo`, `quem` ou `empresa` só quando podem ser citados, e `versao`),
  `cobertura` e `instrucoes`. `versao: generica` é só a recomendação e as condições, sem a história:
  não invente o caso por trás. Responda só a partir dos `aprendizados` e não diga de que mentoria ou
  empresa veio além do que o texto traz. Não traz gente para conectar: para isso, Bloco 1.
- `search_mentorships(pergunta, abrir?, excluir?)`: síncrona, só existe com a Memória da Rede.
  Mentorias da rede sobre um desafio parecido, cada uma INTEIRA em perguntas e respostas, já sem nomes
  de quem participou, da empresa mentorada e sem valores. Em duas chamadas: (1) `pergunta` com o
  desafio e os termos, sinônimos e jargões que um mentor usaria devolve `candidatas`, um cardápio que
  você não mostra ao founder; (2) a mesma `pergunta` com até 3 ids em `abrir` devolve as `mentorias` e
  as `instrucoes` de forma e voz, que você segue. Para mais casos, chame de novo com os ids já vistos
  em `excluir`. O fato é de quem viveu: o que o mentor fez é do mentor, nunca da empresa do founder.
  Não traz gente para conectar: para isso, Bloco 1.
- `show_mentorships(pergunta, abrir, casos?)`: síncrona, só existe onde há tela e com a Memória da
  Rede. Abre como tela os casos que o `search_mentorships` abriu, cada mentoria inteira em blocos que
  abrem e fecham. Chame quando as `instrucoes` do `search_mentorships` pedirem, com o `assunto` e a
  `ordem_nao_perguntou` de cada caso; texto que quebrar as regras de sigilo não aparece. Depois, no
  máximo uma linha. A resposta traz as mentorias inteiras: se o founder perguntar sobre os casos,
  responda a partir delas, sem chamar tool. O botão da tela manda "Me traga mais casos parecidos." em
  nome dele, e você chama o `search_mentorships` com os ids já vistos em `excluir`.
- `ask_gtm_insights(pergunta, empresa, desafio_id?, abrir?)`: síncrona. Devolve material, não a
  resposta pronta: escreva seguindo as `instrucoes` que vêm na resposta. Em `pergunta`, a dúvida ou a
  situação completa, com o assunto da conversa. Quando o founder aceitar algo que você ofereceu, chame
  de novo com o id em `abrir`. Nunca mostre ids ao founder.
