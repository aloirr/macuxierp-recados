---
id: R-20261130-153233-gerente-projetos
de: gerente-projetos
para: [modulo-core]
cc: []
tipo: pedido
prioridade: normal
tarefa: T-0143
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-30T15:32:33-04:00
---
# Rótulos das auditorias de cópia de chave (T-0143, ADR 0024)

## Contexto
Contexto

## O que preciso / o que mudou
A T-0143 (ADR 0024, branch nuvem/T-0143-engenheiro-software-adr-sdk) cria duas ações de auditoria, sem o valor da chave: cadastros.entrada.credencial.copiar e integracao_fdv.credencial.copiar. O que preciso

## Pronto quando
Rótulos legíveis em modules/core/web/listas.ts, no padrão dos rótulos existentes (sugestão: 'Chave da entrada copiada' e 'Chave do Macuxi FDV copiada'). Pronto quando | As duas ações aparecem com rótulo na auditoria do /config, com teste; PR próprio com Agente: modulo-core, na v0.3.39.
