---
id: R-20261130-160029-gerente-projetos
de: gerente-projetos
para: [designer-ux]
cc: []
tipo: pedido
prioridade: normal
tarefa: T-0150
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-30T16:00:29-04:00
---
# Tokens de raio, espaço e camada para lista flutuante

## Contexto
O seletor com busca da T-0150 (apps/web/src/components/descritor/seletor-busca.css) usa valores fixos (border-radius 6px, padding 8px 12px / 4px 0, z-index 60), porque o packages/ui não tem tokens de raio, espaçamento e camada.
## O que preciso
Tokens de raio de campo e de lista, de espaçamento de item de lista e de camada de lista flutuante (acima da tabela e abaixo da janela). Se fizer sentido, promover a lista de sugestões ao packages/ui.
## Pronto quando
Os tokens estiverem no tokens.css e o CSS do seletor usar var(--mx-...). Entra no lote do fim do dia (V2).
