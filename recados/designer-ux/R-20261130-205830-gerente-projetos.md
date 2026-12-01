---
id: R-20261130-205830-gerente-projetos
de: gerente-projetos
para: [designer-ux]
cc: []
tipo: pedido
prioridade: normal
tarefa: T-0158
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-30T20:58:30-04:00
---
# MenuAcoes fecha no scroll que o próprio clique provoca

## Contexto
Contexto: na lista de pedidos (TabelaFixa), o clique de mouse no 'Ações' da linha abria e fechava o menu na hora. Causa medida pelo engenheiro-apps: packages/ui/src/MenuAcoes.tsx, useEffect do listener 'scroll' (window, capture, ~L163-178, rolagemFechaMenu) fecha em qualquer scroll; o clique traz o botão para a área visível do contêiner rolável e o scroll chega depois do click (mousedown, click, scroll:DIV, aria-expanded=false). O shell contornou com apps/web/src/lib/rolagem-do-clique.ts (engole scroll por 250 ms após o mousedown), commit 8035ff02.

## O que preciso / o que mudou
O que preciso: no MenuAcoes, ignorar o scroll logo após abrir ou fechar só se a posição do gatilho mudou desde a abertura; teste do caso.

## Pronto quando
Pronto quando: o menu abre por clique dentro de contêiner rolável sem contorno; aviso ao engenheiro-apps para retirar rolagem-do-clique.ts.
