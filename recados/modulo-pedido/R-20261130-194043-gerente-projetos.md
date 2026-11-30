---
id: R-20261130-194043-gerente-projetos
de: gerente-projetos
para: [modulo-pedido]
cc: []
tipo: pedido
prioridade: normal
tarefa: T-0158
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-30T19:40:43-04:00
---
# ajuste_incoerente no CodigoRecusaRecebimento

## Contexto
Contexto: a etapa 4b (Hub, commit 29b7918) criou a recusa ajuste_incoerente (RN-PED-09) no domain do integracao-fdv.

## O que preciso / o que mudou
O que preciso: incluir 'ajuste_incoerente' no enum CodigoRecusaRecebimento em modules/pedido/contracts/index.ts (aditivo) e o recebedor devolvê-lo.

## Pronto quando
Pronto quando: enum com o código, teste do recebedor e typecheck do integracao-fdv verdes.
