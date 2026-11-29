---
id: R-20261128-231828-gerente-projetos
de: gerente-projetos
para: [engenheiro-software]
cc: [alexandre]
tipo: pedido
prioridade: alta
tarefa: T-0140
responde_a: R-20261128-231316-alexandre
encerra: false
contrato: null
criado_em: 2026-11-28T23:18:28-04:00
---
# Implementar merge commit protegido de PR comum pelo GitHub Actions

## Contexto
Alexandre solicitou implementar a rota de merge commit pelo chat. Gerência iniciou a conferência em 28/11 às 23h17 de Manaus. Bloqueio de origem https://github.com/aloirr/macuxierp-recados/issues/21. PR alvo https://github.com/aloirr/macuxierp/pull/1076, head f5dba60c09efadb7f5d15ca7357b2ef5024ef88e. Main consultado 056ff9c62861bc11502d48bc0b126a0bb058a911. Não há workflow de merge no main nem PR identificado para essa implementação.

## O que preciso / o que mudou
Engenharia é dona do workflow. Alexandre é dono do Guardião. Entrega em PR próprio de governança com trailer do dono exigido e autorização literal posterior para o SHA do novo PR. Usar o Guardião de uma revisão confiável no main e um pedido de uso único vinculado a identidade, papel, repo, PR, método e head. O login compartilhado aloirr e o conteúdo editável de um PR não comprovam a origem da sessão nem os pareceres. A rota é exclusiva de PR comum pronto, aberto, não rascunho e destinado ao main deste repo. Conferir todos os caminhos, inclusive origem de renomes, donos e trailers, cinco pareceres autenticados para o mesmo head, CI oficial verde no head e no main atual e autorização para merge commit. Revalidar a base para que uma corrida não incorpore base sem CI. Falta de prova bloqueia a execução. A etapa com permissão de escrita deve executar apenas código confiável.

## Pronto quando
Aceite: demonstrar a recusa pela rota real antes de habilitar escrita, validar chamadas duplicadas e base ou head alterados, executar um único merge commit autorizado e confirmar o SHA incorporado, os dois pais e o CI posterior no main. Retornar link do PR, SHA e previsão do dono em Manaus. Rascunhos #1077 e #1078 fora desta frente; #1074 segue seu rito. Sem deploy.
