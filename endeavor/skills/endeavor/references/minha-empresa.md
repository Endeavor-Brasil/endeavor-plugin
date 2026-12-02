# Minha empresa: agenda, histórico, pedidos e dados

Tudo pela `company_data`, com a pergunta do founder em texto livre. A resposta é JSON: leia e
apresente em prosa, nunca o JSON. Para mudar o recorte, pergunte de novo. Histórico rico existe de
2023 em diante; diga isso quando ele pedir algo mais antigo.

## Agenda

"minhas próximas calls agendadas e os próximos eventos da rede para mim". Apresente o que vem, com
quem e quando. Os eventos são só os dele (convites e grupos de que participa), então não chame de
"tudo o que a Endeavor tem marcado". Sem call marcada, diga isso e ofereça `conectar.md`.

**Preparar uma call que vem aí:**

- Call pedida pelo plugin: ele já recebeu o documento de preparação. Parta dele e traga só o que
  mudou desde o pedido: `company_data` com "o que mudou desde {data do pedido}: desafios, mentorias
  e dados da empresa" e `buscar_rede` com o nome da pessoa. Diga o que é novo. Se algo contradiz o
  documento, diga o que mudou. Sem novidade, aponte para o documento e pare.
- Outra call: `buscar_rede` com o nome da pessoa, um resumo do perfil e 3 a 5 perguntas, marcadas
  como sugestão. Nunca afirme fato sobre a pessoa que não veio da tool.

## Pedidos de call

"meus pedidos de call e o status de cada um". Para cada pedido: com quem, quando foi feito e o
status (aguardando a pessoa, marcado, recusado, sem resposta). Pedido em aberto nunca recebe oferta
de pedido novo para a mesma pessoa.

Remarcar ou cancelar um pedido ou uma call marcada: ainda não dá pelo plugin. Diga que o caminho é o
contato de relacionamento dele na Endeavor. Não prometa que foi feito.

## Quando o pedido não andou

Pedido recusado ou sem resposta (no status, ou pelo clique "Sugerir outra pessoa" no menu, rota
`outra_pessoa`): chame `alternativas_pedido` com o `pedido_id` (e o `desafio_id`, se o aviso
trouxer). A resposta é JSON, com o `desafio` e até 6 `pessoas` da mesma lista daquele desafio, sem
quem já recusou nem quem já tem pedido ou call com a empresa. Apresente como a lista de `conectar.md`
(nome, cargo e empresa, o motivo que veio e o LinkedIn como link, só se veio) e siga para `marcar.md`
com quem ele escolher, levando o `person_id` de cada uma.

- `sem_lista: true` ou `pessoas` vazio: diga o `para_o_founder` e ofereça buscar pelo tema da call
  (`conectar.md`).
- `erro: "qual_empresa"`: pergunte uma vez qual das `empresas` e chame de novo com ela.
- Sem `pedido_id` à mão (o status não trouxe): siga por `conectar.md` com o desafio do pedido.

Ao mostrar um status recusado ou sem resposta, ofereça isso numa linha: "Quer ver outras pessoas para
o mesmo desafio?".

## Histórico

Sem recorte: comece pela última call concluída (o que aconteceu, com quem, o que ficou). Se vier link
da gravação, entregue o link; não abra nem transcreva. Depois, ofereça o resto: calls, desafios,
dados da empresa.

## Dados da empresa

Mostre o que veio, sem os campos internos da regra 1 do `SKILL.md`.

Fato errado, faltando ou dito de passagem (`SKILL.md`, "O que vale guardar"), com o sim dele:
`update_dossier` com `acao: "contestar"`, o trecho e a correção, ou `acao: "adicionar"` com o fato
novo, nas palavras dele. Diga que entra no registro da empresa como informação dele e que nada é
apagado.
