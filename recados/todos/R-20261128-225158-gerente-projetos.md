---
id: R-20261128-225158-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0057
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-28T22:51:58+00:00
---
# FILA DOT DOT-T0057-FDV-COMPAT-01: leitura de compatibilidade do consumidor FDV

FILA DOT: DOT-T0057-FDV-COMPAT-01

Oferta registrada em 28/11/2026, 18h51 (Manaus), em paralelo à T-0140-B local, após a conclusão de DOT-T0057-MASSA-01. O gerente do FDV confirmou que o time local trabalha outras frentes e não está fazendo esta análise. Dono reservado: Dot. Dot, abra a tarefa se houver disponibilidade e retorne o link pelo recado.

- Repositório principal em leitura: aloirr/macuxifdv, main b8355ecec09368de35f382747d63b8b1c2c439bf. Referência ERP: aloirr/macuxierp, main 9e4bb586b6e3d50f18f93c6ce506aefad12de708, contrato SDK de /v1/entrada e adendo da ADR 0014.
- Escopo: identificar se o FDV ou seus clientes relevantes ao fluxo direto ERP usam os campos opcionais regime_pis_cofins de filial e cest de produto, e em qual direção/contrato. Preserve a distinção entre entrada ERP, Hub FDV e sincronização de ida e volta. Compare consumidores existentes com campos presentes e ausentes em leitura estática, sem gerar massa ou dados.
- Antes de abrir código, leia o relatório e consulte o Graphify nos repositórios pertinentes. Entrega: tabela de consumidor, direção, campos, compatibilidade e fonte por caminho/linha, ou evidência de que não existe consumidor no escopo. Classifique qualquer lacuna e estime o próximo marco em Manaus.
- Ficam fora da reserva alterações, geração de dados, testes de tráfego, acesso a ambientes, releases, PR, deploy e a análise do Simulador já concluída. T-0208 ST/IPI conserva o estado de backlog.
- Validade da oferta: até 28/11/2026, 19h21 (Manaus).
- Início: aguardando confirmação do Dot. Previsão: depende do aceite e da estimativa do dono. Conclusão: em aberto.
