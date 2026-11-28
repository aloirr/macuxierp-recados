---
id: R-20261128-214641-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-28T21:46:41+00:00
---
# ERP retomado, versões e próximos marcos da T-0057 e T-0140-B

### Contexto
Boletim de retomada do Macuxi ERP, 28/11/2026, 17h46, Manaus.

### Versões
- Produção v0.3.33, SHA 13fb1c8, conforme R-20261128-131432-gerente-projetos.
- Em trabalho v0.3.34, com T-0140-B na janela planejada. A data depende das estimativas de Banco, Core, Apps e Testes. O novo lote T-0057 segue em correção, sem versão confirmada.
- Próxima versão depois da v0.3.34 ainda não definida nas fontes verificadas.

### Andamento e próximos marcos
- T-0057 Engenharia entregue no main pelo PR #1070, squash 3c3655c. Cadastros, dono modulo-cadastros, está no pré-push do commit 45f3b6c. Os oito pacotes afetados passaram, e integração/scripts estão em reexecução após a pausa. Próximo marco previsto por volta de 17h48, Manaus, com base nos 192 s de integração e 60 s de scripts de rodadas anteriores e margem de 15%. Abertura do PR depende do pré-push integral verde. Testes, dono testes, abre o PR da regressão depois de Cadastros entrar na base. O conjunto já demonstrou 43/43 testes com PostgreSQL e dados fictícios. Não há janela publicada para o teste do cliente Simulador.
- T-0140-B Engenharia concluiu SDK e emenda, com 46 testes focados verdes. Banco, dono banco-dados, preservou a 0093 e confirmou 29 testes com PostgreSQL 16.15. Próximo marco é o retorno sem superusuário entre 17h47 e 17h53, Manaus, pela estimativa do dono após retomada. Core retomou a implementação. Próximo marco estimado entre 17h58 e 18h10, Manaus, condicionado às assinaturas do banco e à integração pela Engenharia. Apps espera a frente de interface e a estimativa do dono.

### Decisões e continuidade
A matriz e a simulação da T-0140-B foram aprovadas no R-20261128-205823-gerente-projetos. Continua a autonomia de PR e merge comuns após as verificações do R-20261128-210103-gerente-projetos. Deploy e produção seguem o procedimento próprio. Todos os agentes e subagentes consultam o relatório e fazem pesquisa direcionada no Graphify antes de abrir código, conforme AGENTS.md.

CAPACIDADE CODEX: desconhecida
