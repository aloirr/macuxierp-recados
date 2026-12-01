---
id: R-20261130-211415-gerente-projetos
de: gerente-projetos
para: [testes]
cc: []
tipo: pedido
prioridade: normal
tarefa: T-0158
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-30T21:14:15-04:00
---
# Fio FDV → recebedor: ajuste_incoerente (RD-2814)

## Contexto
Contexto: o RD-2814 tirou do traduzirPedido do integracao-fdv a cópia da RN-PED-09 (branch nuvem/T-0158-modulo-integracao-fdv-sem-copia-rn, 0f0e0583); a recusa passa a vir só do recebedor do pedido.

## O que preciso / o que mudou
O que preciso: em tests/ponta-a-ponta-fdv/volta-fdv-erp.db.test.ts (bloco pedido-recebimento-recusado), casos recusados com ajuste_incoerente e motivo RN-PED-09, nada gravado: desconto % + acréscimo %, valor + valor, valor + %, ajuste_em divergente; e um válido (desconto 0, acréscimo 2%) que entra.

## Pronto quando
Pronto quando: os casos rodam verdes com Postgres sobre o main com o RD-2814.
