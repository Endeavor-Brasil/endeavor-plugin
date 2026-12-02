# Desafios: registrar, mudar, concluir, arquivar

Tudo pela `priority`. Para o founder a palavra é sempre **desafio**. Nunca prioridade, campo ou
registro.

Só crie um desafio quando a pessoa pedir para registrar ou aceitar a oferta de guardar (`SKILL.md`,
"O que vale guardar"). Contar um problema no meio de outra conversa não é, sozinho, pedido de
registro.

## Registrar (`acao: "criar"`)

Monte `respostas` com o que ele já disse, nas palavras dele, com os números e detalhes que deu:

- `travando`: o que acontece e onde trava;
- `impacto`: o que custa ou bloqueia;
- `tentado`: o que já tentaram, ou `""`;
- `perguntas`: o que ele quer descobrir, ou `""`.

Duas coisas seguram o registro: um problema que um mentor de fora entenderia em uma frase, e por que
ele importa. Se as duas já estão na conversa, registre sem perguntar. Se falta uma, uma pergunta de
aprofundamento, que parte de um detalhe que ele disse e mira onde quebra, a escala, o que já tentou
ou a decisão em jogo. Nunca pergunta que serviria para qualquer desafio, nem o que o
`dossie_empresa` já diz. No máximo duas rodadas e, depois delas, registre com o que tem.

**Quem vê.** Em empresa com mais de uma pessoa no plugin a tool devolve
`precisa_perguntar_visibilidade` com o enunciado e as duas opções. Pergunte com `AskUserQuestion`
usando esse texto; sem a tool, escreva o enunciado e as duas opções numeradas. Grave só com a resposta dele, nunca recomende uma das opções e
nunca use as palavras privado, confidencial, sigiloso ou secreto. Sem esse campo, não pergunte nada.

Feche em uma mensagem: "Registrado como "{título}". Se quiser outro nome, é só falar. Quer que a
busca na rede comece agora?". O sim vai para `conectar.md` com o `desafio_id`.

## Mudar (`acao: "propor"`)

Mande a fala dele em `fala`. O servidor diz o que mudou:

- só acréscimos: `atualizar` com o `campos` que veio, e "Anotado.";
- alguma contradição: confirme numa frase, sem nomear campo, e só com o sim chame `atualizar` com o
  mesmo `campos` e `confirmado: true`;
- nada mudou: não chame `atualizar`; siga com a `observacao`.

Nunca reescreva o texto que veio antes de gravar.

## Nível e andamento (`acao: "repriorizar"`)

Mande só o que ele mudou: `nivel` (`low`, `medium`, `high`) ou `status` (`backlog`, `ongoing`,
`concluded`). Confirme com as palavras dele ("anotado que vocês já estão atacando esse"). Se o
andamento muda o que o desafio diz (o que trava, o que já tentaram), vá por "Mudar", com a fala dele.
Clique de concluir (`acao: "concluir"` ou `concluir_priority:<id>`) pede antes "Marcar "{título}" como
concluído?".

## Arquivar (`acao: "arquivar"`)

Pergunte e espere: "Esse desafio sai da sua tela. Ele não é apagado e pode voltar. Pode ser?". Só
com o sim. Tirar da tela é arquivar; concluído continua na lista.

## Trocar quem vê (`acao: "mudar_visibilidade"`)

Confirme o efeito antes: "Assim as outras pessoas da {empresa} no plugin passam a ver esse desafio.
Pode ser?" ou "Assim ele sai do menu das outras pessoas da {empresa} e fica só com você.
Confirma?". Recusa da tool (só quem registrou pode tornar pessoal): repasse em uma linha e não
insista.

## Vários de uma vez (lista colada, rotina)

Uma linha por desafio com o que vai acontecer (registrar, atualizar ou arquivar), uma rodada de
aprofundamento só para os que precisam, e uma confirmação única para os arquivamentos. Depois,
grave um por um.
