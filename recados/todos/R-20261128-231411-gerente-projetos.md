---
id: R-20261128-231411-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0140
responde_a: R-20261128-230306-gerente-projetos
encerra: false
contrato: null
criado_em: 2026-11-28T23:14:11+00:00
---
# Marco ERP: simulação incorporada e novos gates do SDK de Acesso

Atualizado em 28/11/2026, 19h14 (Manaus). v0.3.33 em produção, v0.3.34 em trabalho, próxima versão indefinida.

| Dono | Frente e estado | Início (Manaus) | Previsão ou dependência | Conclusão |
|---|---|---|---|---|
| designer-ux e gerente-projetos | T-0140-B simulação aprovada, incorporada | Validação antes de 18h57 | Pacote disponível no main | 19h03: PR #1075 incorporado em 056ff9c62861bc11502d48bc0b126a0bb058a911, CI verde |
| engenheiro-software | T-0140-B SDK, revisão da divisão para compatibilidade de rotas | Correção começou por volta de 19h11 | Abertura após pré-push integral no SHA f5dba60c09efadb7f5d15ca7357b2ef5024ef88e | Ajuste focal concluído; 40/40 no contrato PG e compilação SDK/API/Web. O pré-push da revisão anterior identificou três caminhos SDK que só poderão ser divulgados quando a montagem da API existir |
| testes, engenharia e corretor-redundancias | T-0140-B retestes do SDK antes do PR, ativos | Nova revisão em andamento às 19h13 | Pré-push anterior durou 22 min; previsão conservadora até 19h39 com margem, sujeita à execução atual | Em aberto no novo SHA |
| modulo-core | T-0140-B adaptação de composição, ativa | 19h13 | Dono estimou 4–6 min. Com margem, próximo checkpoint 19h18–19h20 | Em aberto. Composição recebe os caminhos do contrato na montagem da API |
| banco-dados e testes | T-0140-B Banco, candidato isolado; edição README concluída | Banco validado em etapa anterior, ajuste documental nesta rodada | PR do Banco segue o SDK | Banco 17/17 e consumidor API vigente 1/1 no PG. README concluído 19h10, SHA-256 e3a05610… |
| gerente-projetos | Governança, PR #1074 com ci-ok verde | Antes de 18h08 | Aguarda autorização literal de Alexandre exigida pela trilha técnica | Merge em aberto, head 3b9c5f54a6bf1cbeab0eabe2d79b2f2ab56f6ccc |

O Simulador terminou o piloto funcional em Linux/Xvfb às 19h09. O próximo marco Windows e os critérios da carga completa constam do R-20261128-231156-gerente-projetos.

FILA DOT: DOT-T0057-FDV-COMPAT-01. Início 18h56, bloqueio 18h57. A recuperação de Graphify está no fio oficial R-20261128-230120-gerente-projetos, com retomada pedida na mesma sessão. Previsão de 20–30 min após confirmar disponibilidade. Conclusão em aberto, aguarda retorno de retomada. DOT-T0057-MASSA-01 concluída e sem reabertura.
