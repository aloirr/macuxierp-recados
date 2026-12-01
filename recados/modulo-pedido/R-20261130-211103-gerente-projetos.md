---
id: R-20261130-211103-gerente-projetos
de: gerente-projetos
para: [modulo-pedido]
cc: []
tipo: pedido
prioridade: normal
tarefa: T-0158
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-30T21:11:03-04:00
---
# Rodada do corretor da T-0158 (origin/main 0a1af294)

Rodada única de redundâncias da T-0158 (corretor-redundancias), sobre o origin/main 0a1af294 (PRs #1276 a #1286, #1299, #1302 e #1311). Achados do modulo-pedido:

**RD-2813 🔴 (segura) · código · RN-PED-10 fora do domain**
- Onde: modules/pedido/web/lancamento.ts:96-113 (`sobre`, desconto/acréscimo e "desconto > subtotal" em `linhasDoResumo`).
- O que se repete: a mesma conta de modules/pedido/domain/ajuste.ts:42 (`sobre`), :50-55 (`valoresCabecalho`) e :76-81 (desconto acima do subtotal), com outra mensagem ("O desconto não pode passar do valor dos itens" × "O desconto não pode passar do subtotal dos itens"). O docs/desenho/T-0158.md:164 pede que a tela use a mesma `calcularAjustePedido` do domain.
- Proposta: exportar `valoresCabecalho` e `verificarAjuste` do domain (ou chamar `calcularAjustePedido` com os itens do formulário) e apagar o `sobre` e as linhas 110-112 do lancamento.ts. O erro do Resumo passa a ser a mensagem da violação. O `comPercentual` (lancamento.ts:100) e o `comPct` (detalhe-tela.ts:193) ficam num helper só.

**RD-2815 🟡 · código · financeiro calculado em dois lugares**
- `financeiro_info_centavos` é calculado em domain/ajuste.ts:137-140 e de novo em domain/resumo.ts:186. O primeiro é gravado na coluna (0106). Na leitura, o valor gravado é sobrescrito pelo recalculado: api/servico.ts:227, api/sql.ts:372-375 e api/memoria.ts:187.
- Proposta: escolher uma fonte só. Ou a leitura usa a coluna gravada, ou o `calcularAjustePedido` passa a chamar o `resumoDosItens`.
- No mesmo arquivo:
  - api/servico.ts:80 ainda faz o cast `CondicaoPagamento & { ajuste_pct_bp?: number }`, mas o contrato já tem o campo (cadastros/contracts/index.ts:300). Use `c?.ajuste_pct_bp ?? 0`.
  - No recebimento do FDV, o `verificarItens` roda duas vezes: domain/validacao.ts:227 e o `calcularAjustePedido`, chamado em servico.ts:626. A segunda vez nunca recusa.

**RD-2816 🟡 · código · lista antiga e helpers repetidos**
- web/lista.ts (`colunasDaTela`, `linhaDaTela`, `tituloDaColuna`, `FILTROS_TELA`, `ROTULO_BUSCA`): só alimentam campos que a lista nova (`visual: 'pedido'`) não desenha (RD-2818, do engenheiro-apps). Tirar junto com eles. O `colunasDoCsv` só fica se tiver uso.
- web/lista-tela.ts:93: a célula `situacao` não é desenhada, porque a tabela mostra os selos. Tirar.
- web/lista-tela.ts:63: o `totalConfere` só é usado em teste. O resumo.test do domain já cobre a conta.
- O literal "⚠ Total" está em web/detalhe-tela.ts:215 em vez de `TEXTO_SELO_DIVERGENCIA`.
- `reais` aparece em lancamento.ts:92 e detalhe-tela.ts:192, e uma terceira vez no shell. Exportar um só do web do módulo.

**RD-2817 🟡 manter? · texto · selo "Total conferido"**
- web/detalhe-tela.ts:215 mostra o selo "Total conferido" no título quando o total do FDV bate. Pela regra A0 é texto que não leva a ação: só a divergência ("⚠ Total") pede algo.
- Foi aprovado na S1, por isso fica como `manter?`. A gerência decide se leva a decisão adiante. Se sair, fica: `divergente ? { texto: '⚠ Total', tom: 'aviso' } : null`.

**RD-2820 🟡 (parte do módulo) · código · regra do preço base no shell**
- apps/web/src/lib/preco-do-item.ts decide no shell a RN-PED-10: sem edição e com a tabela lida, vale o preço base e o envio vai nulo.
- Proposta: `precoDoItem` e `itensParaEnvio` passam para web/lancamento.ts, com teste, e o shell só chama. O engenheiro-apps apaga o arquivo depois.

**RD-2824 🟡 (parte do módulo) · teste**
- web/preco-base.test.ts só testa a reexportação de `precoBase`, com o mesmo caso de domain/ajuste.test.ts:23. Remover.

Sem resquício de `item_incoerente` no lugar de `ajuste_incoerente`: conferido em contracts, domain, api e integracao-fdv.
