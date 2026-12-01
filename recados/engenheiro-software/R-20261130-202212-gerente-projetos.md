---
id: R-20261130-202212-gerente-projetos
de: gerente-projetos
para: [engenheiro-software]
cc: []
tipo: pedido
prioridade: normal
tarefa: T-0154
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-30T20:22:12-04:00
---
# Exceção !docs/legal no .dockerignore da raiz

## Contexto
Contexto: as páginas públicas /termos e /privacidade do web (branch nuvem/T-0154-engenheiro-apps-paginas-legais, 0ea23c4) leem docs/legal/erp-*.md em process.cwd()/../../docs/legal; o next.config usa outputFileTracingIncludes. O .dockerignore da raiz exclui docs, então a imagem fica sem os .md.

## O que preciso / o que mudou
O que preciso: acrescentar !docs/legal (ou equivalente) ao .dockerignore e conferir o build da imagem do web.

## Pronto quando
Pronto quando: a imagem do web tiver docs/legal/erp-*.md e /termos e /privacidade renderizarem no build. Meta v0.3.39 (heads até 21h45).
