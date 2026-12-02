# Endeavor — Plugin para Claude

Plugin de distribuição para o **Claude do founder**. O servidor MCP (no projeto
`scaleup-ai`) expõe as tools e roda o agente; este plugin é o que o founder
instala no Claude para **consumir** essas tools.

Este repositório é, ao mesmo tempo, um **marketplace de plugins do Claude Code**
(`.claude-plugin/marketplace.json`) e contém o plugin `endeavor` em
[`./endeavor`](./endeavor).

## Instalação (Claude Code)

No Claude Code, adicione este marketplace e instale o plugin:

```
/plugin marketplace add Endeavor-Brasil/endeavor-plugin
/plugin install endeavor@endeavor
```

> `/plugin install <plugin>@<marketplace>` — aqui tanto o plugin quanto o
> marketplace se chamam `endeavor`.

Depois de instalado, o Claude do founder passa a ter:

- o conector MCP **endeavor** (HTTP) apontando para o servidor;
- a skill concierge `endeavor`, que roteia conexão com a rede, meus dados, agenda e desafios.

## Conteúdo

```
endeavor-plugin/
├── .claude-plugin/
│   └── marketplace.json          # manifesto do marketplace (lista o plugin endeavor)
├── evals/
│   └── casos.yaml                # testes da skill (critério de troca de versão); não vai ao founder
└── endeavor/                      # o plugin
    ├── .claude-plugin/plugin.json # manifesto do plugin (nome, versão, autor)
    ├── .mcp.json                  # conector MCP → URL do servidor
    └── skills/
        └── endeavor/
            ├── SKILL.md           # menu concierge /endeavor
            └── references/        # roteiros por capacidade
```

As skills são **client-side**: não acessam dados diretamente, apenas orientam o Claude do
founder. A skill `endeavor` (`/endeavor`) é a porta de entrada. O diagnóstico de GTM saiu do
produto; a skill responde a quem pedir e oferece registrar o desafio ou a conexão com a rede.

## Checklist de release

A cada versão nova do plugin, confira antes do PR:

1. **Versão do plugin** nos quatro lugares: `endeavor/.claude-plugin/plugin.json`,
   `.claude-plugin/marketplace.json` (dois campos) e a frase "Esta skill é a **X**" no fim do
   `endeavor/skills/endeavor/SKILL.md`. Procure a versão antiga com grep e confirme que não sobrou.
2. **Política de dados e rotinas** moram no servidor desde a 1.0.0: a skill as lê pela tool
   `conteudo_endeavor` (`tipo: "politica"` e `tipo: "rotinas"`), e mudar uma delas não pede versão
   nova do plugin. O que fica aqui é `references/privacidade.md` (como responder, com as seções da
   política): se a numeração das seções mudar no servidor, ele muda junto.
3. **Servidor**: depois do merge aqui, o `scaleup-ai` aponta o submódulo `endeavor-plugin` para o
   commit novo.
4. **Testes**: `evals/casos.yaml` é o critério para trocar de versão (segurança sem nenhuma falha,
   cada jornada com nota igual ou maior que a da versão anterior, média acima de 4).
5. **Tabela `references/`** do `SKILL.md` lista todo arquivo da pasta `references/`, e nenhum que
   não existe.

## Conector (`endeavor/.mcp.json`)

Aponta para o servidor MCP rodando em modo `streamable-http`:

```json
{ "mcpServers": { "endeavor": {
  "type": "http",
  "url": "https://mcp-qa.endeavor.org.br/mcp",
  "oauth": { "clientId": "endeavor-mcp-plugin" }
} } }
```

### Autenticação (OAuth com Keycloak)

Quando o servidor roda com `MCP_AUTH_ENABLED`, o founder vê a tela de login do
Keycloak ao conectar. O bloco `oauth` declara um **client público + PKCE**
(`endeavor-mcp-plugin`, sem secret — por isso é seguro distribuir).

Pré-requisitos no Keycloak (realm `mcp`):

- Client **público** `endeavor-mcp-plugin` (Client authentication **Off**, Standard
  flow On, PKCE **S256**).
- Redirect URI do callback do cliente MCP.
- Client scope `mcp` (com o Audience Mapper → `aud` = URL pública do servidor)
  atribuído como **Default** a este client, senão o `aud` do token não bate.
