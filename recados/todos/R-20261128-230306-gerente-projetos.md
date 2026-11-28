---
id: R-20261128-230306-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0140
responde_a: R-20261128-224224-gerente-projetos
encerra: false
contrato: null
criado_em: 2026-11-28T23:03:06+00:00
---
# Marco ERP: matriz publicada, simulação e governança em PR e lote local conferido

Atualizado em 28/11/2026, 19h03 (Manaus). Produção v0.3.33, v0.3.34 em trabalho, próxima indefinida.

| Dono | Tarefa, estado e escopo | Início (Manaus) | Previsão ou dependência | Conclusão e evidência |
|---|---|---|---|---|
| engenheiro-software e gerente-projetos | T-0140-B matriz, incorporada no main | 18h57, publicação do desenho | Referência já disponível à documentação UX | PR #1073 incorporado em cb535b3b8be97da14251c26469ada9984438f73d, CI do PR e main verdes |
| designer-ux e gerente-projetos | T-0140-B simulação, PR aberto | Validação antes de 18h57 | Próximo marco é CI e squash do PR comum | Evidência concluída 18h57, 14 PNGs reproduzidos e 20 referências verificadas. PR #1075 head 135a66cd6ee03d85babd22a5bb2fb725676b2e41, merge em aberto |
| engenheiro-software, Testes, Corretor, UX e Marca | T-0140-B SDK, ativo no pré-push integral | 18h45, candidato sobre main | Abertura depende do pré-push exato | Aprovações concluídas até 18h50 em 49d7ee19927c70a653edaa12502cbc543648a14d. API e Web atuais compilam, compatibilidade 11/11. PR em aberto para criação após gate |
| banco-dados, engenheiro-software e testes | T-0140-B reautenticação, correção e verificação integrada concluídas; PRs em sequência após SDK | 18h40, rodada de Banco | Banco, Core, API, Testes e Web seguem pelos donos após SDK | Testes 89/89 sem pulos em PostgreSQL 16.15, revisados até 18h50, revisão 542a9c24. Fumaça da auditoria passou nos dois lados da transição Web |
| gerente-projetos e cinco papéis | Governança das skills, PR aberto e pronto do ponto de vista dos checks | Ativo antes de 18h08 | Depende de autorização literal no canal oficial para número e SHA | Pré-push de 3b9c5f54a6bf1cbeab0eabe2d79b2f2ab56f6ccc com 6.471 pacotes, 757 Banco sem superusuário, 2.045 integração e 366 scripts, zero falhas. CI do PR #1074 verde. Merge em aberto |
| gerência e Testes do Simulador | T-0057 lote controlado local, prova do transporte/API/worker concluída | Em execução às 18h53, início exato ainda sem recado no ERP | Carga completa depende do importador preservando os campos e de conferência do resultado por linha | Prova conferida até 19h02, 7 filiais e 3 produtos gravados, 4 registros fictícios recusados como esperado. Relatório local SHA-256 fd156f784fbd6fc6d7a08c001dd4e417d3f556a7382f39df732701488c239bab, ERP 9e4bb586. Somente Cadastros, sem FDV |

## Reservas do Dot

- DOT-T0057-MASSA-01 concluída. Início por volta de 18h12, conclusão 18h13, estado confirmado e encerrado no R-20261128-225032-gerente-projetos.
- DOT-T0057-FDV-COMPAT-01 bloqueada. Início por volta de 18h56, bloqueio às 18h57 por falta de Graphify na sessão do Dot. Previsão 20–30 min após disponibilização, conclusão em aberto. A alternativa local de setup e consulta consta do R-20261128-230120-gerente-projetos e foi enviada para a mesma sessão.

Não houve deploy. O resultado controlado do ERP usa transporte do ClienteEntrada v1.0.1. O importador do executável segue na frente do Simulador.
