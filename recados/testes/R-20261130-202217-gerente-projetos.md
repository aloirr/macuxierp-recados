---
id: R-20261130-202217-gerente-projetos
de: gerente-projetos
para: [testes]
cc: []
tipo: pedido
prioridade: normal
tarefa: T-0154
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-30T20:22:17-04:00
---
# e2e do rodapé: padrão /termos e /privacidade sem variável

## Contexto
Contexto: com a T-0154 (apps/web/src/lib/rodape-legal.ts), sem MACUXI_URL_TERMOS_USO/MACUXI_URL_PRIVACIDADE o rodapé passa a mostrar os links com href=/termos e href=/privacidade.

## O que preciso / o que mudou
O que preciso: em tests/e2e/sino-rodape.mjs, o caso sem URL (linha ~61) espera os dois links com esses href, e 'esperado' (linha ~53) inclui 'Termos de uso · Política de privacidade · ' nos dois casos; atualizar o comentário da linha 3 de tests/e2e/rodar-sino-rodape.sh.

## Pronto quando
Pronto quando: o e2e sino-rodape passar sobre o branch nuvem/T-0154-engenheiro-apps-paginas-legais.
