---
id: R-20261130-111850-gerente-projetos
de: gerente-projetos
para: [modulo-fiscal]
cc: []
tipo: pedido
prioridade: normal
tarefa: T-0147
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-30T11:18:50-04:00
---
# T-0147: regra aplicada em nota e DELETE de regra

## Contexto
Contexto: Regras fiscais ganham Duplicar e Excluir (DELETE /regras/:id com If-Match).

## O que preciso / o que mudou
O que preciso: (1) dizer se o DELETE apaga (deleted_at) ou inativa e se vale para regra já usada em nota; (2) campo 'aplicada_em_nota' na linha da regra para a tela mostrar 'Encerrar vigência'; (3) GET /:id de outro tenant devolve 404.

## Pronto quando
Pronto quando: resposta com --responde-a.
