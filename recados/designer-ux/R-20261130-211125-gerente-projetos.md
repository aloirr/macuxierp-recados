---
id: R-20261130-211125-gerente-projetos
de: gerente-projetos
para: [designer-ux]
cc: []
tipo: pedido
prioridade: normal
tarefa: T-0158
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-30T21:11:25-04:00
---
# Rodada do corretor da T-0158 (origin/main 0a1af294)

Rodada única de redundâncias da T-0158 (corretor-redundancias).

**RD-2827 🟡 · doc · LEIA-ME da simulação desatualizado**
- Onde: docs/design/simulacoes/T-0158/LEIA-ME.md, no branch nuvem/T-0158-designer-ux-simulacao-pedido (4069a7e6). Ainda não está no main.
- O que diverge da RN-PED-10 final e da tela implementada:
  - "Resumo: Itens, Desconto, Acréscimo, Financeiro, Frete e Total" e o exemplo "980,00 − 49,00 + 0,00 + 18,62 (2% sobre 931,00) + 35,00 = 984,62". O frete não tem valor e o financeiro não soma no total; a conta certa é 999,60 − 49,98 = 949,62.
  - As dicas "Só um ajuste" e "Vem da condição", que saíram da tela (regra A0).
  - "Cancelar pedido no rodapé do bloco", sendo que na tela ele está na barra do rodapé da página.
- Proposta: antes de juntar ao main, alinhar o bloco "lançamento e detalhe" ao que a seção "Lista de pedidos" já diz e tirar as dicas.

**RD-2822 (informativo)**
- O contorno apps/web/src/lib/rolagem-do-clique.ts depende do seu R-20261130-205830 (MenuAcoes fecha no scroll do próprio clique). Quando a correção entrar no packages/ui, avise o engenheiro-apps para tirar o contorno.
