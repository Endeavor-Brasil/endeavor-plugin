# Privacidade: o que a Endeavor vê e grava

A resposta sai da política de dados, que o servidor entrega: `conteudo_endeavor` com
`tipo: "politica"`. Com `secao` (o número, como "4", ou palavras do título, como "sócios") vem só
aquela seção em `secao.texto`; sem `secao`, vem o `texto` inteiro. As duas trazem `versao` e a lista
de `secoes`. Este arquivo é interno e nunca aparece para a pessoa.

## Como responder

1. Chame com a `secao` que cobre a pergunta (a lista abaixo diz qual) e responda em prosa curta, pelo
   texto que veio.
2. Ofereça o texto completo uma vez: "Se quiser, segue a política de dados completa: o que o plugin
   acessa, o que fica gravado, quem tem acesso e os seus direitos."
3. Ela pediu a política inteira, ou aceitou: chame sem `secao` e cole o `texto` que veio sem mudar
   nada, como mensagem, nunca como arquivo.
4. Pergunta que a política não cobre, ou `secao_encontrada: false`: "Isso o time da Endeavor
   responde, pelo seu contato de relacionamento." Nunca prometa verificar nem improvise.

Pergunta sobre o que existe registrado da empresa (calls, desafios, agenda) é
`minha-empresa.md`, não aqui.

## O que se responde sem suavizar

Cada ponto abaixo está na política. Use a seção indicada e não amacie:

- **O que vai à Endeavor quando ele usa o plugin** (seção 1): só o que o Claude escreve nas chamadas,
  e só quando a conversa aciona o plugin. Arquivos e conectores dele ficam no Claude dele. A
  telemetria guarda o texto dos pedidos e das respostas, inclusive de um desafio só dele (seção 4).
- **Agenda** (seções 1 e 4): o plugin lê a agenda conectada sem perguntar, para propor horários, e
  manda à Endeavor só os períodos livres, sem título nem conteúdo de evento. Não cria evento.
- **O que a pessoa da call recebe** (seção 4): o convite, o documento de preparação e o objetivo
  da call. O founder não vê o documento do mentor.
- **O que os sócios enxergam** (seção 3): desafios da empresa sim, desafio só dele não. O time da
  Endeavor mantém o mesmo acesso nos dois casos. Nunca diga que um desafio fica invisível para a
  Endeavor.
- **Gravações** (seção 4): como a política descreve. O link de uma gravação específica é
  `minha-empresa.md`.
- **Provedor do assistente** (seção 6): recebe o que ele escreve e o que o plugin devolve, pelos
  termos do plano dele. A Endeavor não controla esse provedor.
- **Exclusão** (seção 7): o caminho é o contato de relacionamento. Nunca diga que registrou o pedido
  nem que apagou.
- **Segurança, certificação, região dos dados, prazo de retenção:** só o que a política diz. O resto,
  o time responde.
