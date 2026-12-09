# Retomada — cerca de tenant para `ctx.supabase` nos handlers MCP

> Registro de retomada. Não é doutrina nem spec: é o estado de uma investigação em
> curso na branch `fix/cerca-tenant-cliente-admin-por-parametro`, escrito em
> 08/12/2026, para a próxima sessão (humana ou agente) continuar sem refazer a
> auditoria. Linhas citadas valem para o HEAD `1f0cc8ed9`; confira antes de usar.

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
