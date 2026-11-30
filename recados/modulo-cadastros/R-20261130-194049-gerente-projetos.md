---
id: R-20261130-194049-gerente-projetos
de: gerente-projetos
para: [modulo-cadastros]
cc: []
tipo: pedido
prioridade: normal
tarefa: T-0158
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-30T19:40:49-04:00
---
# tabela_preco no resolvedor de chave

## Contexto
Contexto: a etapa 4b (Hub, commit 29b7918) resolve a tabela do pedido do FDV pela entidade 'tabela_preco' (EntidadeChaveErp).

## O que preciso / o que mudou
O que preciso: mapear 'tabela_preco' em ENTIDADES_RESOLVIDAS de modules/cadastros/api/resolvedor-chave.ts (external_id da tabela de preço -> id).

## Pronto quando
Pronto quando: resolvedor devolve o id da tabela por external_id, com teste; sem isso todo pedido do FDV entra com tabela nula.
