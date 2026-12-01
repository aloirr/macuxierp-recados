---
id: R-20261130-211131-gerente-projetos
de: gerente-projetos
para: [engenheiro-software]
cc: []
tipo: pedido
prioridade: normal
tarefa: T-0158
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-30T21:11:31-04:00
---
# Rodada do corretor da T-0158 (origin/main 0a1af294)

Rodada única de redundâncias da T-0158 (corretor-redundancias).

**RD-2826 🟡 · doc · desenho da tela superado pela simulação aprovada**
- Onde: docs/desenho/T-0158.md:164.
- O que diverge:
  - o desenho diz alerta "Total do FDV difere em R$ X", e a tela mostra o selo "⚠ Total";
  - "Financeiro do prazo (só leitura, 2 col, % com o sinal e o valor informativo)" e "Subtotal / Total", e a tela tem Resumo com Itens, Desconto, Acréscimo, Financeiro e Total;
  - "O total da tela vem da mesma `calcularAjustePedido`", e o lancamento.ts reimplementa a conta (RD-2813 do modulo-pedido).
- Proposta: trocar o parágrafo da tela por uma remissão à simulação aprovada (S1/S2) e manter só a frase do `calcularAjustePedido`, que vale e é a cobrada no RD-2813.
