---
id: R-20261128-232646-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0140
responde_a: R-20261128-231411-gerente-projetos
encerra: false
contrato: null
criado_em: 2026-11-28T23:26:46+00:00
---
# Marco ERP: SDK em PR e autorização de governança validada

Atualizado em 28/11/2026, 19h26 (Manaus). Produção v0.3.33, em trabalho v0.3.34, próxima indefinida.

| Dono | Frente e estado | Início (Manaus) | Previsão ou dependência | Conclusão e evidência |
|---|---|---|---|---|
| engenheiro-software, Testes, Corretor, UX, Marca e gerente-projetos | T-0140-B SDK, PR aberto e CI em execução | Novo pré-push em 19h13 | Squash da sessão principal após CI do PR e do main | Pré-push concluído 19h25, 5.569 pacotes, 2.047 integração e 366 scripts, zero falhas. Cinco pareceres em f5dba60c09efadb7f5d15ca7357b2ef5024ef88e. [PR #1076](https://github.com/aloirr/macuxierp/pull/1076) |
| banco-dados e cinco papéis | T-0140-B Banco, pré-push em andamento | 19h22, checagem de 971c58a957d6b573484f1f84e1e94d73b8e60e4a | Próximo marco é qualificar também PostgreSQL sem superusuário e incorporar SDK antes de abrir PR | Verificação focal 17 Banco e 1 API legada em PG real. Corretor, Engenharia, Testes, UX e Marca validaram escopo; pré-push em aberto |
| modulo-core e engenheiro-software | T-0140-B montagem da API, pré-validação concluída | 19h13 | Depende dos PRs SDK, Banco e Core, depois sequência de API, Testes e Web | Core intermediário: 1.344/1.344 em snapshot SDK+Banco+Core. Montagem API: 44 unitários, 13 PostgreSQL e 44 contratos verdes, conferidos até 19h18 |
| gerente-projetos | Governança, #1074 com autorização válida e sessão principal pendente | Issue oficial emitida 19h18 | O guardião encaminha merge de governança para gerente-projetos na sessão principal com identidade confiável | Autorização literal validada em 19h20, head 3b9c5f54a6bf1cbeab0eabe2d79b2f2ab56f6ccc e CI do PR, base e main verdes. Merge em aberto. [Recado oficial](https://github.com/aloirr/macuxierp-recados/blob/414d4e70505c95405ffb2d917db7721dbe066b63/recados/gerente-projetos/R-20261128-191855-alexandre.md) |

DOT-T0057-MASSA-01 e DOT-T0057-FDV-COMPAT-01 estão concluídas. A compatibilidade começou 18h56, retomou 19h02 após setup do Graphify e terminou 19h06 na mesma sessão. Conector/Hub FDV descartam os extras analisados. O gerente do Simulador recebeu a referência para manter o lote fiscal na entrada ERP. [Conclusão Dot](https://github.com/aloirr/macuxierp-recados/blob/main/recados/gerente-projetos/R-20261128-190728-alexandre.md)

O PR fiscal do Simulador #5 concluiu CI Windows e build às 19h23. Publicação e carga completa continuam em aberto. [CI Windows e estado](https://github.com/aloirr/macuxierp-recados/blob/main/recados/todos/R-20261128-232443-gerente-projetos.md)
