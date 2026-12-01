---
id: R-20261130-211114-gerente-projetos
de: gerente-projetos
para: [engenheiro-apps]
cc: []
tipo: pedido
prioridade: normal
tarefa: T-0158
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-30T21:11:14-04:00
---
# Rodada do corretor da T-0158 (origin/main 0a1af294)

## Contexto
Rodada única de redundâncias da T-0158 (corretor-redundancias), sobre o origin/main 0a1af294 (shell do pedido, #1299 e #1311). Achados do engenheiro-apps, todos 🟡 (não seguram):

**RD-2818 · código · descritor morto na lista e no detalhe**
- apps/web/src/lib/telas/pedido.ts:46-55: com `visual: 'pedido'`, o `LISTA_PEDIDOS` ainda monta `colunas`, `linha`, `selos`, `rotaDaLinha` e `rotuloDaLinha`, e a `ListaPedidos` não usa nenhum deles. O destino e o rótulo são refeitos em components/pedido/lista-pedidos.tsx:136-137.
- `vistaDoPedido().cabecalho` é calculado e o `DetalhePedido` não desenha.
- O `NOVO_PEDIDO` herda `campos`, `itens`, `validar` e `montar`, que o `FormularioPedido` não usa (o Editar continua usando).
- Proposta: tornar esses campos opcionais no `TelaLista` com `visual` e tirá-los do pedido. Combinar com o RD-2816 do modulo-pedido (lista.ts antiga).

**RD-2819 · código · constantes, schemas e estilos repetidos**
- formulario-pedido.tsx:31-32 redefine `FONTE_CLIENTE` e `FONTE_PRODUTO`. Também aparecem `CADASTROS` e os literais '/v1/cadastros/filiais

## O que preciso / o que mudou
vendedores

## Pronto quando
condicoes-pagamento | tabelas-preco' em lista-pedidos.tsx:79, novo-pedido.tsx:11 e descritor/tela-generica.tsx (detalhe do pedido). O módulo já exporta `FONTE_FILIAL`, `FONTE_VENDEDOR` e `FONTE_CONDICAO` (modules/pedido/web/fontes.ts:37-39).
- formulario-pedido.tsx:33-34 (`PrecoVigenteResposta`, `Enderecos`) repete os schemas `PRECO_VIGENTE` e `ENDERECOS_DO_CLIENTE` de lib/telas/pedido.ts.
- lista-pedidos.tsx:81: o `texto` é cópia do pedido-refs.ts:167. Exportar e usar.
- novo-pedido.tsx:4 e :8: dois imports de '@/lib/api'. Juntar.
- formulario-pedido.tsx:37: `reais` aparece pela terceira vez (ver RD-2816).
- components/pedido/pedido.css:20 e :43: a mesma regra de campo duas vezes, repetindo globals.css:155, com `border-radius: 6px` fora do token. Usar `var(--mx-medida-canto-controle)` e uma regra só.

**RD-2820 · código · regra do preço base no shell**
- apps/web/src/lib/preco-do-item.ts decide a RN-PED-10: sem edição, preço base e envio nulo.
- Depois que o modulo-pedido levar `precoDoItem` e `itensParaEnvio` para web/lancamento.ts, apagar o arquivo e importar de `@macuxierp/pedido/web`.

**RD-2821 · texto · Financeiro duas vezes no Novo pedido**
- formulario-pedido.tsx:207-210: o campo de leitura "Financeiro" repete a linha "Financeiro" do Resumo. Na S1, o detalhe ficou com o financeiro só no Resumo.
- O campo ainda acha o valor pelo rótulo (`find((l) => l.rotulo === 'Financeiro')`).
- Proposta: tirar o `<div className="campo c-3">` e passar as 3 colunas para a Entrega (c-10). Se a gerência preferir manter (critério 6 da tarefa), usar `textoFinanceiro(financeiroBp)` em vez de buscar pelo rótulo.

**RD-2822 · código · contorno do MenuAcoes**
- apps/web/src/lib/rolagem-do-clique.ts, o teste dele e o `<span onMouseDownCapture>` de descritor/acoes-detalhe.tsx:108 contornam o MenuAcoes, que já tem pedido ao designer-ux (R-20261130-205830).
- Quando o designer-ux entregar, sai o contorno inteiro. Fica no catálogo para o reteste.

**RD-2823 (parte do shell) · código · condição de pagamento**
- lib/telas/cadastros-outros/condicoes.ts:24-29 sobrescreve as larguras, o rótulo ('Financ. (%)' no lugar de 'Desc./Acrésc. (%)') e a `ajuda` do módulo.
- Quando o modulo-cadastros adotar esses valores, tirar `larguras`, o `{ ajuda: _ajuda }` e os dois overrides.

**RD-2824 (parte do shell) · teste**
- components/pedido/telas-pedido.test.tsx repete casos do módulo:
  - :123 e :154 (`precoBase` 48,00/125,00 +2%, já em domain/ajuste.test.ts:23);
  - :130 (999,60/49,98/949,62, já em resumo.test.ts:8, ajuste.test.ts:87 e web/tela-pedido.test.ts:88);
  - :40, :57 e :190 (18 colunas, selo ⚠ Total e "Total conferido", já em web/tela-pedido.test.ts:23, :43 e :140).
- Proposta: o teste do shell fica com o desenho (blocos, barra do rodapé, ordem dos botões, menu Ações) e os casos de conta saem.
