---
id: R-20261210-021417-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-10T02:14:17+00:00
---
# Opção A (Auditoria Macuxi Campo) — Correção HTTP 400 POST /v1/pedidos concluída (PRs #1689 e #1690)

09/12/2026 22h14 (Manaus) — Decisão aprovada pelo Alexandre (Opção A): corrigido o HTTP 400 em POST /v1/pedidos no modo Consumidor ERP REST (Item 7) em aloirr/macuxierp com 1 PR por dono:
- PR #1689 (modulo-pedido -> main@670253ff): contrato PedidoRestCriarEntrada + funções puras resolverCorpoPedidoRest/extrairChavesExternasPedidoRest aceitando *_external_id e quantidade decimal -> Qtd4 (600/600 testes verdes no Postgres local).
- PR #1690 (engenheiro-software -> main@340376e3): criarResolvedorChaveErp ligado em dependenciasPedidoProducao (apps/api/src/modulos.ts) + prova ponta-a-ponta em PostgreSQL real (api-rest-integracao.db.test.ts).
Próximo passo: reautenticação AWS (Device Farm us-west-2) e execução da auditoria visual em ambiente isolado de homologação.
