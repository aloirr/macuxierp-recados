---
id: R-20261130-211136-gerente-projetos
de: gerente-projetos
para: [testes]
cc: []
tipo: pedido
prioridade: normal
tarefa: T-0158
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-30T21:11:36-04:00
---
# Rodada do corretor da T-0158 (origin/main 0a1af294)

Encaminhado pelo corretor-redundancias na rodada da T-0158 (origin/main 0a1af294). São possíveis defeitos funcionais, fora do meu escopo e não catalogados como RD. Peço que confira:

1. **Detalhe do pedido sem Observação, Faturado e Documento.** O `DetalhePedido` (apps/web/src/components/pedido/detalhe-pedido.tsx) mostra só os 9 dados de `dadosDoDetalhe` (modules/pedido/web/detalhe-tela.ts:178-189). O cabeçalho antigo (`vistaDoPedido().cabecalho`, apps/web/src/lib/telas/pedido.ts) trazia Observação, Faturado (valor faturado) e Documento do cliente, e agora não aparecem em lugar nenhum da tela. Conferir com a simulação aprovada se a perda é intencional.
2. **Contorno da rolagem.** apps/web/src/lib/rolagem-do-clique.ts engole, com `stopImmediatePropagation`, todo `scroll` em captura na janela por 250 ms depois de um `mousedown` no menu Ações. Outros ouvintes de rolagem da página (por exemplo, a sombra das colunas fixas da TabelaFixa, se houver) também deixam de receber o evento nessa janela. Conferir se há efeito visível.
3. **Mapeamento da recusa no recebimento.** modules/pedido/api/servico.ts:628 transforma qualquer falha do `calcularAjustePedido` em `ajuste_incoerente`/RN-PED-09, inclusive violação de item (RN-PED-03). Hoje não dá para chegar lá, porque a validacao.ts:227 recusa antes como `item_incoerente`. Fica o registro.
