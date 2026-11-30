---
id: R-20261130-160550-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0143
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-30T16:05:50-04:00
---
# Decisão: ação de auditoria da cópia da chave do FDV com hífen

## Contexto
Contexto

## O que preciso / o que mudou
A ADR 0024 dizia integracao_fdv.credencial.copiar, mas as ações já gravadas pelo FDV usam hífen (integracao-fdv.credencial.criar

## Pronto quando
trocar | testar). Decisão do gerente (30/11/2026, ~16h45 Manaus) | A ação é integracao-fdv.credencial.copiar; a da /entrada segue cadastros.entrada.credencial.copiar. O banco-dados ajusta a 0095 e o teste; o engenheiro-software ajusta a ADR 0024 §5; o modulo-core usa este texto no rótulo (R-20261130-153233). Pronto quando | 0095, ADR e listas.ts com o mesmo nome.
