# Marcar: da agenda ao pedido enviado

O founder já escolheu com quem quer a call: uma pessoa ou a lista aprovada inteira. São três passos e ele responde uma vez, no cartão. Para cada pessoa existem só duas
saídas: pedido enviado ou pessoa tirada.

O servidor faz o pesado: confere se cada pessoa existe e está disponível, escolhe os horários dentro
da janela da Endeavor sem repetir horário entre pessoas, escreve os convites e os documentos, e monta
o cartão. Você lê a agenda, mostra o cartão e envia.

## 1. Ler a agenda

Antes de qualquer pergunta, leia a agenda do founder pelo conector de calendário dele. Procure a
ferramenta pelo que ela faz: primeiro a que sugere períodos livres, depois a que lista eventos.
Pegue os períodos livres de 1 hora das próximas 3 semanas, em horário comercial, com o fuso da
agenda dele.

Só diga que não conseguiu ler a agenda depois de chamar a ferramenta e receber erro. Resposta sem
lista de eventos não é agenda lida.

## 2. Preparar

Chame `preparar_conexao` uma vez para toda a fila, com `pessoas`: uma entrada por pessoa, cada uma com

- `person_id` (de `para_conectar`, do `buscar_rede`, de `alternativas_pedido` ou do aviso do menu);
- `objetivo` e, se houver, `participantes` (`conectar.md`, passo 6).

E, para a fila toda: `desafio_id` ou `desafio` (o que ele contou), `livres` (os períodos livres que
você leu, em ISO 8601 com fuso; só início e fim, nunca o título ou o conteúdo de um evento) e
`job_id`, quando as pessoas vieram de uma lista.

`preparar_conexao` não cria nada. Para cada pessoa ela devolve uma de quatro situações, e um cartão
só para as que podem seguir:

- **pronta:** entra no cartão.
- **`recusa`:** a pessoa não está na rede, está indisponível, é de um concorrente ou o nome é
  ambíguo. Diga o motivo em uma linha, com as alternativas que vieram. Nunca tente outro nome por
  conta própria.
- **`ja_existe`:** já há pedido aberto com ela. Diga o status que veio e não peça de novo.
- **`precisa_horarios`:** a agenda não foi lida ou está cheia. Repasse o `para_o_founder` (ele traz
  as datas da janela) e, com os horários que o founder der, prepare de novo com `horarios`.

## 3. O cartão

O `cartao` é a pergunta. Ele traz, para cada pessoa, para quem, objetivo, horários e duração, e o
texto exato do WhatsApp que vai a ela, só para leitura, com a linha que explica que o convite segue
um modelo aprovado pela Meta. Mostre o cartão inteiro, sempre.

Com `AskUserQuestion`, o texto do cartão é o enunciado. Uma pessoa: `Enviar convite`,
`Trocar horários`, `Cancelar`. Mais de uma: `Enviar todos`, `Trocar horários`, `Tirar alguém`.
Sem a tool, mostre o cartão e termine com "Confirma o envio?".

Nunca mostre o cartão em pedaços, nunca pergunte "envio assim?" e nunca resuma o cartão com as suas
palavras.

- **Enviar:** passo 4.
- **Trocar horários:** `preparar_conexao` de novo com o que ele pediu em `observacao`, e o cartão
  novo.
- **Tirar alguém ou cancelar:** prepare de novo sem quem saiu. Sem insistir, sem perguntar o motivo.
- **Corrigir um fato** (número errado, cliente que não pode aparecer, objetivo diferente): prepare de
  novo com `correcao` e mostre o cartão novo.
- **Reescrever ou acrescentar do jeito dele** (primeira pessoa, o texto dele, um recado à pessoa):
  prepare de novo com `palavras_founder`. Elas vão para o documento que a pessoa vê quando topar,
  nunca para o convite. Diga: "O convite segue um modelo aprovado pela Meta. O que você escreveu vai
  no documento que {nome} vê quando topar." e mostre o cartão novo.
- **Pulou a pergunta:** nada foi enviado. Diga isso em uma linha. Um "pode enviar" depois vale, se o
  cartão ainda estiver válido; se tiver vencido, prepare de novo.

## 4. Enviar

`enviar_conexao` com o `preparo_id` do cartão aprovado. Mais nada.

- **Deu certo:** escreva o `para_o_founder` que voltou (o que acontece daqui para frente e por onde
  chega a confirmação). Não prometa prazo, não diga que a pessoa já foi avisada, não crie evento na
  agenda dele.
- **Falhou:** diga que nada saiu e ninguém foi avisado. Siga a instrução que veio sobre tentar de
  novo. Nunca escreva que o pedido vai ser registrado à mão, que a Endeavor encaminha nos bastidores
  ou que o convite chega mesmo assim.

Depois do envio, sem perguntar se ele quer chamar mais alguém.

## Se ele perguntar

- **Bloqueios na agenda dele:** quem reserva os horários é o agendamento da Endeavor, depois do
  pedido. O Claude só lê a agenda.
- **O que a pessoa vai saber dele:** o que está no cartão e o que ele escreveu para o documento. Para
  o resto, `privacidade.md`.
