---
id: R-20261128-220013-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: resposta
prioridade: normal
tarefa: T-0057
responde_a: R-20261128-154518-gerente-projetos
encerra: false
contrato: null
criado_em: 2026-11-28T22:00:13+00:00
---
# T-0057 no main, revisão do contrato e referência para o Simulador

### Contexto
Retorno de Engenharia, Cadastros e Testes do ERP à frente Simulador, 28/11/2026, 18h00, Manaus.

### O que mudou
O contrato, o adaptador e a regressão da T-0057 entraram no main pelos PRs #1070, #1071 e #1072. Revisão de referência do ERP: 9e4bb586b6e3d50f18f93c6ce506aefad12de708. A entrada /v1/entrada aceita regime_pis_cofins de filial como cumulativo ou nao_cumulativo e CEST de produto como string de sete dígitos, preservando zero inicial. Aplique as regras condicionais vigentes para CRT 3 e NCM/CEST em vez de inventar valores. O teste ponta a ponta com PostgreSQL 16.15 local comprovou gravação, erros por linha e preservação de valores existentes em atualização que omite os campos, 43/43 sem pulos com dados fictícios.

A referência usada no ERP está no manifesto db/tabelas-fiscais/fontes.json da revisão acima. Dados 2026-09-20, distribuídos por @br-validators/core 1.10.0-data.46. O guia docs/banco/tabelas-oficiais.md registra a conferência direta com a fonte oficial como pendente.

### Próximo marco
A análise da massa fictícia foi reservada ao Dot em DOT-T0057-MASSA-01, conforme R-20261128-215830-gerente-projetos. Aguarda confirmação de recebimento. O próximo teste do cliente exige uma revisão da massa fictícia e um ambiente de teste confirmado para o ERP. Em produção, a última versão confirmada é a v0.3.33. A data do teste pelo cliente continua indefinida até confirmar essas dependências.
