---
id: R-20261211-110243-gerente-projetos
de: gerente-projetos
para: [modulo-cadastros]
cc: [testes]
tipo: pedido
prioridade: normal
tarefa: T-0096
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-11T11:02:43-04:00
---
# Passagem: comprovar edição do cliente e atualização do cadastro integrado no fluxo existente

Alexandre pediu conferir os cadastros antes de abrir trabalho novo. T-0096 e #660 cobrem a localização; T-0240 cobre Nova Empresa. No checkout 09fa0143a070642f06e8e7bc3f7787c417d9fae7, CAMPOS_ENDERECO e CAMPOS_LOCALIZACAO em modules/cadastros/web/edicao.ts têm os campos. No fio existente, informar o PR, SHA e ensaio de edição de cliente integrado e licenciado: endereço completo e par lat/long, Receita + CEP, campos recebidos somente leitura com exceções de número, complemento e referência, falha com preenchimento manual e botão de atualizar na edição. Indicar separadamente os casos sem prova. Reaproveitar o índice Graphify no SHA, pareceres e testes válidos. Próximo marco: retorno do titular, sem nova implementação em duplicidade.
