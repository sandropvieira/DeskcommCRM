# Retomada — cerca de tenant para `ctx.supabase` nos handlers MCP

> Registro de retomada. Não é doutrina nem spec: é o estado de uma investigação,
> escrita em 08/12/2026 e atualizada em 10/12/2026, para a próxima sessão
> (humana ou agente) continuar sem refazer a auditoria. A investigação migrou para
> a branch `fix/cerca-tenant-ctx-supabase`, criada sobre `upstream/main`
> (`16239369f`); o HEAD é `7bf2aa6e2` (upstream/main + este documento) com as
> mudanças de teste ainda não comitadas. As linhas citadas no §4 são as do HEAD
> antigo (`1f0cc8ed9`); o mapa do estado atual está no §9.

## 1. Objetivo

Fazer a cerca de tenant `tests/unit/admin-client-exige-filtro-de-tenant.test.ts`
(regras R1/R2/R3) **medir as cadeias `ctx.supabase.from(...)` dos handlers MCP
escritos inline** (`handler: async (input, ctx) => …`). Hoje elas ficam fora da
varredura: um handler pode remover `.eq("organization_id", …)` e a suíte segue
verde. A mudança tem de ser no próprio verificador, sem alterar o conteúdo das
regras R1/R2/R3.

## 2. Diagnóstico

### Confirmado pelo Copilot e pela auditoria independente (Claude)

- O caso 2 de `ehReceptorAdmin` (acesso a propriedade, `p.admin`) só reconhece o
  cliente admin quando o **parâmetro base tem anotação de tipo**
  (`decl.type !== undefined`). O `ctx` dos handlers inline não tem anotação: o
  tipo vem do contexto (`McpToolDefinition.handler`). Por isso fica de fora.
- O total de handlers com `McpContext` inferido é **101**. Censo completo, feito pelo
  checker (`lib/`, `app/`, `workers/`): 107 propriedades `handler`, todas inline;
  101 com `McpContext` inferido, 3 com `ctx` anotado, 3 sem segundo parâmetro.
  Quatro handlers ficam fora de declaração de variável anotada:
  `lib/mcp/tools/amigo.ts` (em `return`) e `lib/mcp/tools/externo.ts` (×3, em
  chamada de função).
- Uma solução com TypeChecker é **viável**.

### Medido só pela auditoria independente

**Mutação.** Removido em memória `.eq("organization_id", ctx.organizationId)` de
`crmGetAiAgentVersion` (`lib/mcp/tools/agentes.ts:233`) e executado o **próprio
arquivo de teste** (transpilado, helpers reais, substituto mínimo do vitest):

| Verificador | Original | Mutado |
|---|---|---|
| atual | 13/13 | **13/13 — a mutação passa** |
| atual + TypeChecker | 13/13 | R3 reprova `lib/mcp/tools/agentes.ts:230 ai_agent_versions` |
| atual + regra sintática | 13/13 | R3 reprova, mesma linha |

- Cadeias `ctx.supabase` medidas: **27 → 61** (+34). As 34 novas passam R1/R2/R3
  hoje: nenhuma exceção nova é necessária.
- A regra sintática e a TypeChecker produziram **exatamente o mesmo conjunto**
  de cadeias.
- **Ressalva:** a integração foi simulada (OR em volta do `ehReceptorAdmin`
  real), num harness fora do vitest. **Não** há evidência de que o Copilot tenha
  executado o R3; os arquivos que ele deixou em `/tmp` não contêm script de
  mutação. A prova pelo vitest real continua **pendente** (ver §5).

**Tipos.** Admin, sessão (`lib/supabase/server`) e `SupabaseClient` genérico
resolvem no **mesmo objeto de tipo** (`SupabaseClient<any, "public", "public",
any, any>`), atribuíveis nos dois sentidos. Comparar tipo não distingue nada; só
a identidade da declaração `McpContext.supabase` distingue — e ela é contrato
declarado, não prova de origem (o `tsc` aceita pôr o cliente de sessão ali).

**Custo** (pico de RSS, Windows, Node 24, TS 6.0.3):

| Modo | Pico RSS | Tempo |
|---|---|---|
| verificador atual | 290 MB | 7,2 s |
| só `ts.Program` (raiz `lib/mcp/tools` + `types.ts`) | 766 MB | 4,1 s |
| verificador + TypeChecker | 875 MB | 10,6 s |
| verificador + regra sintática | 290 MB | 7,2 s |

O programa "limitado" carrega 2.913 arquivos por importação transitiva. O valor
de 783 MB citado pelo Copilot é coerente. `noResolve` **não foi medido** (a
tentativa não teve efeito).

## 3. Decisão técnica

**Regra sintática dentro de `ehReceptorAdmin()`, sem TypeChecker no caminho
principal.**

Reconhecer `X.supabase` como admin quando `X` é:

1. o **segundo** parâmetro, **sem anotação**,
2. de uma função atribuída à propriedade `handler`,
3. num objeto cuja **variável é anotada** com um tipo cujo binding importado é
   `McpToolDefinition` vindo de `@/lib/mcp/types` (checar o nome exportado, não o
   nome local; declaração local homônima não conta).

Motivos: mesmo resultado medido que o TypeChecker, zero memória extra, e erra
para o lado atual (o que não reconhece fica como hoje). Tem de entrar **dentro**
do caso 2 de `ehReceptorAdmin`, e não como OR externo, para valer também no
caminho `.schema("public").from(...)` (recursão do caso 1) e na prova por chamada.

Opcional e fora do caminho principal: um censo com TypeChecker em teste separado,
só para acusar handler que escape da forma reconhecida — exige medir o RSS no CI
antes de aceitar.

## 4. Arquivos e funções

| Onde | O quê |
|---|---|
| `tests/unit/helpers/cliente-admin.ts:991-1053` | `ehReceptorAdmin` |
| `tests/unit/helpers/cliente-admin.ts:1015-1043` | caso 2 (acesso a propriedade); a exigência de anotação está na linha 1020 — **ponto da mudança** |
| `tests/unit/helpers/cliente-admin.ts:840` | `declaracaoDoIdentificador` (resolve o `ctx` até o parâmetro) |
| `tests/unit/helpers/cliente-admin.ts:146` | `nomeLocalDaFabrica` — modelo de checagem por import |
| `tests/unit/admin-client-exige-filtro-de-tenant.test.ts:436` | `analisarFonte` (consome `ehReceptorAdmin`) |
| `tests/unit/admin-client-exige-filtro-de-tenant.test.ts:521` | `chaveSemTenant` (R3) |
| `tests/unit/admin-client-exige-filtro-de-tenant.test.ts:552-567` | controle positivo de `ctx.supabase` (hoje `> 20`) |
| `tests/unit/admin-client-exige-filtro-de-tenant.test.ts:657-731` | controles em memória — onde entram os novos |
| `lib/mcp/types.ts:60` | `McpContext.supabase: ReturnType<typeof createAdminClient>` |
| `lib/mcp/types.ts:65`, `:167` | `McpToolDefinition` e a assinatura de `handler` |
| `lib/supabase/admin.ts:26` | `createAdminClient(): SupabaseClient` (genérico) |
| `lib/mcp/tools/agentes.ts:210`, `:233` | `crmGetAiAgentVersion` e o filtro usado na mutação |
| `lib/mcp/server.ts:79`, `:105` | quem monta `McpContext` (via `createAdminClient`) |
| `lib/ai/runtime/agent.ts:291` | idem (via `createAdminClient`) |
| `lib/agent-engine/edge/crm/mcp-client.ts:38` | idem, mas com `createClient(url, SERVICE_ROLE_KEY)` direto |
| `tests/unit/superficie-do-cliente-admin-no-mcp.test.ts` | inventário que congela a superfície (não confere filtro) |

Correção em relação ao relato oral da auditoria: lá foram citadas
`lib/mcp/types.ts:59` e `:182`; as linhas corretas são `:60` e `:167`.

## 5. Testes obrigatórios antes de abrir o PR

**Controles em memória (via `analisarFonte`):**

- Positivo: `handler: async (_i, ctx) => ctx.supabase.from("coisas").select().eq("id", 1)`
  num objeto `: McpToolDefinition` importado de `@/lib/mcp/types` → entra em
  `CADEIAS` com `cliente === "ctx.supabase"` e cai em R3.
- Positivo pelo `.schema`: `ctx.supabase.schema("public").from("coisas")…` → idem.

**Controles negativos** (cada um deve dar 0 cadeias):

- `interface McpToolDefinition` declarada localmente (sem import);
- import de `McpToolDefinition` de outro módulo;
- `ctx` como **primeiro** parâmetro;
- `ctx` anotado com outro tipo (ex.: `{ supabase: SupabaseClient }`);
- objeto sem anotação de tipo na variável;
- propriedade diferente de `handler`.

**Mutação real pelo Vitest** (a pendência aberta do §2): remover o filtro
`organization_id` de `crmGetAiAgentVersion` numa cópia de trabalho temporária,
rodar `pnpm vitest run tests/unit/admin-client-exige-filtro-de-tenant.test.ts`,
confirmar que **R3 falha** apontando `lib/mcp/tools/agentes.ts:230`, e restaurar o
arquivo. Registrar comando e saída. Sem isso não há prova de que a cerca vigia.

**Guarda de vacuidade:** elevar o piso de `ctx.supabase` em
`admin-client-exige-filtro-de-tenant.test.ts:556-559` para algo próximo de 61
(ex.: `>= 60`).

**Suíte e gates** (o exit code é a autoridade; não cortar saída com `tail`):

- `pnpm test:unit` inteiro, sem caminho;
- `pnpm typecheck`;
- `pnpm lint`;
- `pnpm cercas`.

`pnpm test:db` não é necessário: não há mudança de schema.

**Se entrar o censo por TypeChecker:** medir o pico de RSS do projeto `cercas`
antes e depois.

## 6. Riscos ainda não resolvidos

- **Fora da varredura, com qualquer abordagem:**
  - alias de variável (`const admin = ctx.supabase`) — caso real em
    `lib/mcp/tools/receitas-externas.ts:176` (hoje filtra a org, mas não é medido);
  - desestruturação (`{ supabase }`);
  - `ctx["supabase"]`;
  - parâmetro `any`.
- **Handlers fora da forma reconhecida pela regra sintática:** os 4 de
  `amigo.ts`/`externo.ts`. Hoje não têm cadeia descoberta; um futuro teria.
- **Origem só por declaração:** `McpContext.supabase` aceita qualquer
  `SupabaseClient`. Se alguém montar o contexto com o cliente de sessão, a cerca o
  trata como admin. Isso deixa a régua mais rígida, mas não dá prova de origem.
- **Argumentos de função:** os 105 usos de `ctx.supabase` como argumento de outras
  funções só são cobertos pelo inventário de superfície, que congela o tipo do
  parâmetro mas não confere filtro.
- **Procedência:** a do `organization_id` (sessão/token vs. body) continua fora de
  toda régua estática.
- **Custo no CI:** o do TypeChecker não foi medido no runner real.

## 7. Próxima etapa

Apresentar um **plano de implementação controlada**, para aprovação, antes de
qualquer código. O plano deve cobrir:

- a função exata;
- os controles do §5, escritos primeiro e vistos falhar;
- a mutação pelo vitest;
- a suíte completa;
- o fragmento em `.changes/` se couber (provavelmente `nada_mudou`: só teste);
- a declaração de destino: infraestrutura de verificação.

## 8. Restrições para quem retomar

- Não fazer commit, push, checkout, reset, stash nem descartar arquivos sem
  autorização explícita.
- Preservar `DeskcommCRM.code-workspace` (não rastreado, do usuário).
- Mutações só em memória ou em cópia temporária restaurada no mesmo passo.
- Scripts da auditoria (reproduzem os números acima, fora do repo):
  `C:\Users\svieira\AppData\Local\Temp\claude\s\284077480144\scratchpad\`
  (`harness.cjs`, `mutacao.cjs`, `censo.cjs`, `negativos.cjs`, `memoria.cjs`) —
  pasta temporária, pode ser limpa pelo sistema.

## 9. Estado em 10/12/2026 — a regra implementada (etapa 2)

> Esta seção registra o que já foi feito. O que continua pendente está no fim.

### 9.1 A lacuna original (confirmada)

O caso 2 de `ehReceptorAdmin` só reconhecia `X.supabase` quando o **parâmetro**
`X` tinha anotação de tipo (`decl.type !== undefined`). O handler de ferramenta
MCP não anota `ctx` — o tipo vem do contexto de
`handler: (input, ctx: McpContext) => …` em `lib/mcp/types.ts` — e o despacho é
dinâmico (`tool.handler(input, ctx)`). Medido antes da regra: 27 cadeias
`ctx.supabase` reconhecidas (todas com `ctx: McpContext` anotado) e 34 fora da
varredura.

### 9.2 A regra implementada

Implementada **dentro do caso 2** de `ehReceptorAdmin`
(`tests/unit/helpers/cliente-admin.ts`), não como OR externo: assim ela vale
também para `ctx.supabase.schema("public").from(...)` (recursão do caso 1) e para
a prova por chamada. A resolução de módulo que estava embutida em
`escopoDoModulo` foi extraída para `caminhoDoModulo(modulo, deOnde)` — mesma
lógica (`@/` pela raiz do repo, `./`/`../` a partir de quem importa, `null` para
pacote e para fonte sem lugar no disco) — e passou a ser usada pelos dois
caminhos.

A regra reconhece `X.supabase` como cliente admin **somente** quando todas as
condições valem:

1. a propriedade acessada é `supabase`;
2. `X` é um identificador que resolve para um **parâmetro** de função;
3. esse parâmetro é o **segundo** (`parameters[1]`) e **não tem anotação**;
4. a função é o `handler` **inline** (arrow ou function expression) de uma
   propriedade chamada `handler`;
5. o objeto do `handler` está numa **variável com anotação de tipo**;
6. a anotação é uma referência de tipo simples cujo binding local foi
   **importado** com o nome exportado `McpToolDefinition`;
7. esse nome **não é sombreado** por declaração local de tipo entre o uso e a
   raiz do arquivo — `type`/`interface`/`class`/`enum`/`namespace` no bloco ou no
   módulo, ou type parameter de função/classe/interface/alias envolvente.
   Declaração **depois** do uso conta: o `tsc` enxerga o nome no bloco inteiro;
8. o módulo do import, resolvido a partir do arquivo de origem, é
   `<repo>/lib/mcp/types` — comparação de caminho normalizado, e a **caixa** é
   decidida pelo sistema de arquivos: exata sempre vale; variante só em caixa
   entra no Windows (FS case-insensitive) e é **recusada** no Linux e no macOS
   (no macOS sem presumir a configuração do volume — APFS costuma ser
   case-insensitive, mas pode ser case-sensitive).

O que a regra **recusa**, por construção e com controle próprio: `interface`/
`type` local homônimo no topo do arquivo (N1/N2), homônimo importado de outro
módulo (N3), homônimo em escopo interno que sombreia o import — inclusive o caso
**compilável** com `SupabaseClient` de sessão (S2–S7) —, `ctx` no primeiro
parâmetro (N4), segundo parâmetro anotado com outro tipo (N5), objeto sem
anotação na variável (N6), propriedade com nome diferente de `handler` (N7) e
import cujo caminho não resolve no módulo real, inclusive caminho que difere só
na caixa em Linux/macOS (E2).

### 9.3 Testes (escritos antes da regra)

Acrescentados em `tests/unit/admin-client-exige-filtro-de-tenant.test.ts`, no
bloco `controles da régua: o ctx do handler MCP`, com `fileName` sintético
**absoluto** em `<repo>/lib/mcp/tools/controle.ts` para que `../types` resolva no
arquivo real do repo:

| Controle | Forma | Antes | Depois |
|---|---|---|---|
| A | `import ... from "../types"` | ❌ 0 cadeias | ✅ 1, R3 |
| B | idem + `.schema("public")` | ❌ 0 | ✅ 1, R3 |
| C | `McpToolDefinition as Tool` | ❌ 0 | ✅ 1, R3 |
| D | `import ... from "@/lib/mcp/types"` | ❌ 0 | ✅ 1, R3 |
| N1 | `interface` local homônima | ✅ 0 | ✅ 0 |
| N2 | `type` local homônimo | ✅ 0 | ✅ 0 |
| N3 | homônimo de `./outro-modulo` | ✅ 0 | ✅ 0 |
| N4 | `ctx` no primeiro parâmetro | ✅ 0 | ✅ 0 |
| N5 | `ctx: { supabase: SupabaseClient }` | ✅ 0 | ✅ 0 |
| N6 | objeto sem anotação na variável | ✅ 0 | ✅ 0 |
| N7 | propriedade `executar` | ✅ 0 | ✅ 0 |

A auditoria da etapa 2 achou dois furos na primeira versão da regra (10/12) e os
controles abaixo passaram a fixá-los. O "antes" de S2–S5 e das variantes de caixa
foi **medido** com a regra anterior pelo script de auditoria (1 cadeia aceita em
cada); S6/S7 não foram medidos antes, mas a consulta antiga era só o nome no mapa
de imports — os dois seriam aceitos (**INFERIDO** no "antes", medido no "depois").

| Controle | Forma | Antes | Depois |
|---|---|---|---|
| S1 | import real + outro tipo local (nome diferente) | ✅ 1 | ✅ 1 |
| S2 | `type` homônimo dentro de função | ❌ 1 aceita | ✅ 0 |
| S3 | `interface` homônima dentro de bloco | ❌ 1 aceita | ✅ 0 |
| S4 | sombra declarada DEPOIS do uso | ❌ 1 aceita | ✅ 0 |
| S5 | sombra **compilável** (`ctx: { supabase: SupabaseClient }`) | ❌ 1 aceita | ✅ 0 |
| S6 | type parameter homônimo de função envolvente | (INFERIDO 1) | ✅ 0 |
| S7 | `class`/`enum`/`namespace` homônimos em bloco | (INFERIDO 1) | ✅ 0 |
| E1 | caixa EXATA (`../types`, `@/lib/mcp/types`) | ✅ 1 | ✅ 1 |
| E2 | variante só em caixa (`../TYPES`, `@/lib/mcp/TYPES`) | ❌ 1 em todo sistema | Linux 0, macOS 0, Windows 1 |

A não vacuidade foi medida fora do vitest: cada fonte S/E tem a cadeia
`.from("coisas")` no AST (S7a tem duas, uma na classe), e o resultado acima é
decisão da regra — não ausência de dado. E2 troca `process.platform` durante a
chamada e restaura no mesmo passo, então o mesmo teste roda igual em qualquer SO
do CI.

Os sete negativos N1–N7 foram provados **não vácuos** fora do vitest: cada fonte
tem 1 cadeia `.from("coisas")` no AST e 0 aceitas pela regra. As fontes A–D também
foram diagnosticadas: 0 erros de sintaxe, binding importado lido com o nome
exportado correto, cadeia presente no AST e `ehReceptorAdmin` devolvendo `false`
antes da regra.

Resultado das suítes nesta etapa (depois da correção):

| Suíte | Resultado |
|---|---|
| `tests/unit/admin-client-exige-filtro-de-tenant.test.ts` | 33/33 (13 preexistentes + 11 A–D/N1–N7 + 9 S/E) |
| `tests/unit/escrita-em-organizations-usa-cliente-admin.test.ts` | 6/6 |
| `tests/unit/superficie-do-cliente-admin-no-mcp.test.ts` | 7/7 |

### 9.4 Censo na árvore atual (10/12, HEAD `7bf2aa6e2`)

O número de handlers do §2 era do HEAD antigo; hoje a árvore tem 108.

| Medida | Valor |
|---|---|
| arquivos varridos (`app`/`lib`/`workers`) | 3.680 |
| tabelas tenant-aware (baseline + migrations) | 241 |
| propriedades `handler` com arrow/function | 108 |
| └ segundo parâmetro inferido (o alvo) | 102 |
| └ segundo parâmetro anotado (`ctx: McpContext`) | 3 |
| └ sem segundo parâmetro | 3 |
| └ fora de variável anotada | 4 |
| `ctx.supabase` reconhecidas **antes** (só anotadas) | 27 |
| `ctx.supabase` reconhecidas **só pela regra nova** | 34 |
| `ctx.supabase` reconhecidas **depois** | **61** |

As 34 novas passam R1/R2/R3 hoje — nenhuma exceção nova. O piso de vacuidade do
teste subiu de `> 20` para `>= 60` **depois** deste censo, não por estimativa.
Reconferido depois da correção de sombreamento/caixa (10/12): continua **61**
(241 tabelas, 3.680 arquivos) — a correção só recusa, nunca acrescenta, e nenhum
arquivo real tem sombra ou variante de caixa.

### 9.5 Limitações conhecidas (medidas, não presumidas)

Continuam fora da varredura, cada uma com 0 cadeias medidas em 10/12:

- `satisfies McpToolDefinition` / `as McpToolDefinition` (não há anotação na
  variável);
- anotação qualificada (`mcp.McpToolDefinition`);
- tipo re-exportado por outro módulo (o caminho resolve no re-exportador, não em
  `lib/mcp/types`);
- import default;
- `ctx["supabase"]`;
- `const { supabase } = ctx`;
- alias `const db = ctx.supabase` seguido de `db.from(...)` — caso real em
  `lib/mcp/tools/receitas-externas.ts` (hoje filtra a organização, mas não é
  medido);
- import com **extensão explícita** (`../types.ts`, `../types.js`): medido 0 — o
  caminho resolvido carrega a extensão e não fecha com `<repo>/lib/mcp/types`.
  Nenhum arquivo do repo importa assim hoje, e o erro é para o lado da cerca
  (acusar), não do vazamento.

Fechar essas formas exigiria TypeChecker no caminho principal, recusado no §3.

### 9.6 O que ainda falta

1. **Prova de mutação real pelo vitest** (a pendência do §2): remover
   `.eq("organization_id", …)` de `crmGetAiAgentVersion`
   (`lib/mcp/tools/agentes.ts`) numa cópia temporária, rodar o arquivo de teste e
   confirmar que R3 reprova apontando `ai_agent_versions`; restaurar no mesmo
   passo. **Não executada nesta etapa, por decisão.**
2. Suítes amplas: `pnpm test:unit` inteiro, `pnpm typecheck`, `pnpm lint` e
   `pnpm cercas` (nesta etapa rodaram só os três arquivos autorizados, para medir
   a regra).
3. Commit/PR: nada foi comitado nem empurrado. O fragmento de release
   (`.changes/`) não foi criado — a mudança é só de teste.
