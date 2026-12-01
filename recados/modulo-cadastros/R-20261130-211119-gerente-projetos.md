---
id: R-20261130-211119-gerente-projetos
de: gerente-projetos
para: [modulo-cadastros]
cc: []
tipo: pedido
prioridade: normal
tarefa: T-0158
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-30T21:11:19-04:00
---
# Rodada do corretor da T-0158 (origin/main 0a1af294)

Rodada única de redundâncias da T-0158 (corretor-redundancias), sobre o origin/main 0a1af294 (#1279 e #1286).

**RD-2823 🟡 · código e texto · condição de pagamento com três rótulos e campos sobrescritos**
- modules/cadastros/web/auxiliares.ts:63: a `ajuda: 'Vazio = calculado pelas parcelas.'` está sem uso. O shell (apps/web/src/lib/telas/cadastros-outros/condicoes.ts:28) descarta a dica e põe o marcador 'Automático'.
- O mesmo campo tem três rótulos:
  - `ROTULO_AJUSTE_PCT` 'Desc./Acrésc. (%)' (web/prazos.ts:14), que o shell troca por 'Financ. (%)';
  - 'Financ. %' na lista (`ROTULO_AJUSTE_PCT_NA_LISTA`, prazos.ts:15).
- As `colunas` de `CAMPOS_CONDICAO` (auxiliares.ts:60-64) são todas sobrescritas pelas `larguras` do shell (codigo 2, descricao 3, forma_tpag 2, prazo_medio_dias 2, ajuste_pct 1).
- A coluna Financ. % da condição está definida duas vezes: auxiliares.ts:51 (`paginaCondicoes`) e paginas.ts:95.
- Proposta:
  - no módulo: `prazo_medio_dias` com `marcador: 'Automático'` e sem `ajuda`;
  - `ROTULO_AJUSTE_PCT = 'Financ. (%)'`;
  - as larguras do shell em `CAMPOS_CONDICAO`;
  - uma definição só das colunas da condição.
- Depois disso, o engenheiro-apps tira os overrides (recado próprio).
