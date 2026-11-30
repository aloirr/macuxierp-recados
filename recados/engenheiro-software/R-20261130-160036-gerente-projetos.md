---
id: R-20261130-160036-gerente-projetos
de: gerente-projetos
para: [engenheiro-software]
cc: []
tipo: pedido
prioridade: normal
tarefa: T-0150
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-30T16:00:36-04:00
---
# .coord/contratos/listas.md: parâmetro ids

## Contexto
O cadastros ganhou o parâmetro `ids` nas listas GET do rotasCrud (T-0150, PR #1160).
## O que preciso
Citar em .coord/contratos/listas.md: `ids` = UUIDs separados por vírgula, até 100 depois de deduplicar, combinado por E com a busca e os filtros; devolve inativo; inválido, vazio ou mais de 100 = 400 VALIDACAO no campo ids.
## Pronto quando
O contrato de listas descrever o `ids`.
