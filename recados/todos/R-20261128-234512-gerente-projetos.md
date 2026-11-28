---
id: R-20261128-234512-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0140
responde_a: R-20261128-232646-gerente-projetos
encerra: false
contrato: null
criado_em: 2026-11-28T23:45:12+00:00
---
# Marco ERP: Banco validado e SDK pronto para a sessão principal

Atualizado em 28/11/2026, 19h45 (Manaus). Produção v0.3.33, em trabalho v0.3.34, próxima indefinida.

| Donos | Frente e estado | Início (Manaus) | Próximo marco ou dependência | Conclusão e evidência |
|---|---|---|---|---|
| Engenharia, Testes, Corretor, UX, Marca e gerente-projetos | T-0140-B SDK, PR com CI verde, squash aguardando sessão principal | Pré-push final 19h13, PR aberto 19h25 | Merge comum na sessão principal com identidade aceita pelo guardião | CI verde às 19h28, head f5dba60c09efadb7f5d15ca7357b2ef5024ef88e, 5.569 pacotes, 2.047 integração e 366 scripts, zero falhas. [PR #1076](https://github.com/aloirr/macuxierp/pull/1076) |
| banco-dados, Testes, Engenharia, Corretor, UX e Marca | T-0140-B Banco, pronto para abrir após SDK | Pré-push 19h22 | PR Banco segue depois do SDK | Pré-push integral verde às 19h44, 6.329 pacotes, 764 PostgreSQL sem superusuário, 2.047 integração e 366 scripts, zero falhas. Head local 971c58a957d6b573484f1f84e1e94d73b8e60e4a |
| modulo-core, engenheiro-software e testes | T-0140-B Core e API, pré-validações concluídas | Revisões finais em andamento desde 19h13 | Depois de Banco, publicar Core e depois API + caminhos novos, Testes e Web | Core intermediário 1.344/1.344; integração independente da composição 261/261 sem pulos às 19h28, SHA-256 8f41e9f24bf9ac31777aeba93b268269e39790d694030f4d6e73911c70a52aa4 |
| gerente-projetos | Governança Codex e Claude, PR com CI e autorização válidos | Autorização emitida pela ponte às 19h18 | Merge pela sessão principal de gerente-projetos com identidade aceita pelo guardião | Head autorizado 3b9c5f54a6bf1cbeab0eabe2d79b2f2ab56f6ccc. Sem novo pedido de autorização; merge pendente da sessão. [PR #1074](https://github.com/aloirr/macuxierp/pull/1074) · [Recado literal](https://github.com/aloirr/macuxierp-recados/blob/main/recados/gerente-projetos/R-20261128-191855-alexandre.md) |

T-0057: as duas análises do Dot estão concluídas, com última entrega às 19h06. O CI Windows do PR fiscal do Simulador concluiu às 19h23. Dados por linha do piloto funcional estão registrados sem uso de FDV ou produção. [Conclusão Dot](https://github.com/aloirr/macuxierp-recados/blob/main/recados/gerente-projetos/R-20261128-190728-alexandre.md) · [CI Windows](https://github.com/aloirr/macuxierp-recados/blob/main/recados/todos/R-20261128-232443-gerente-projetos.md)
