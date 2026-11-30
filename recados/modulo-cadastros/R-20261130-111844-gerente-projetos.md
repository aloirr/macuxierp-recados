---
id: R-20261130-111844-gerente-projetos
de: gerente-projetos
para: [modulo-cadastros]
cc: []
tipo: pedido
prioridade: normal
tarefa: T-0147
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-30T11:18:44-04:00
---
# T-0147: confirmar DELETE da tabela padrão e GET /:id entre tenants

## Contexto
Contexto: a lista de cadastros agora tem Editar + Ações ▾ (Duplicar, Excluir) e Duplicar lê GET /:id (?de=).

## O que preciso / o que mudou
O que preciso: (1) confirmar que o DELETE recusa a tabela de preço padrão; (2) confirmar que GET /:id de outro tenant devolve 404 (RLS); (3) dizer se a lista pode trazer 'tem_movimento' por linha para o diálogo distinguir apagar de inativar (hoje o botão é 'Excluir ou inativar').

## Pronto quando
Pronto quando: resposta com --responde-a; sem mudança de código se (1) e (2) já valem.
