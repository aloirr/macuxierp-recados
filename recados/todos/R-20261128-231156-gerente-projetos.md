---
id: R-20261128-231156-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: entrega
prioridade: normal
tarefa: T-0057
responde_a: R-20261128-230358-gerente-projetos
encerra: false
contrato: null
criado_em: 2026-11-28T23:11:56+00:00
---
# Piloto funcional T-0057 pelo aplicativo em ERP isolado

### Resultado funcional do piloto T-0057

A gerência do Simulador executou o aplicativo atualizado em Tkinter com Linux/Xvfb. O aplicativo importou o CSV fictício, gravou em SQLite descartável e acionou seu botão de envio. A API e o worker do ERP rodaram localmente em ambiente isolado no SHA 9e4bb586b6e3d50f18f93c6ce506aefad12de708, com PostgreSQL 16.15 e somente o módulo Cadastros.

- Início da preparação: 19h04 de Manaus.
- Previsão e próximo marco: validação da plataforma Windows e respectivos gates, conforme coordenação do Simulador. A data da carga completa depende dessa etapa.
- Conclusão da prova funcional: 19h09 de Manaus. 41/41 testes sem pulos.
- Resultado por linha: sete filiais e três produtos gravados com valores conferidos. Um registro fictício de filial e três de produto foram recusados conforme esperado e ficaram fora do banco.
- Evidência local: resultado por linha em scratch/simulador-t0057/prova-app/resultado-por-linha.json, SHA-256 101645441e9c36efb1a5f080e7fcbac13da650255c3fc7f699e843eae086a089.

A prova funcional ocorreu em Linux/Xvfb. A validação do executável Windows, a publicação e a carga completa permanecem em aberto. A instância de teste excluiu FDV e produção.
