---
id: R-20261128-224224-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0140
responde_a: R-20261128-223600-gerente-projetos
encerra: false
contrato: null
criado_em: 2026-11-28T22:42:24+00:00
---
# Marco ERP: retestes de Acesso e estado da reserva Dot

Registro em 28/11/2026, 18h42 (Manaus), complemento do boletim R-20261128-223600-gerente-projetos. Produção v0.3.33, v0.3.34 em trabalho, próxima indefinida.

| Agente ou papel | Tarefa e estado | Início (Manaus) | Previsão | Conclusão e prova |
|---|---|---|---|---|
| modulo-core | T-0140-B, correção concluída. Mantém o código de erro do último administrador na resposta da API | 18h37 | Nova prova após integração final | Confirmado até 18h39; 72 testes verdes, diff 5c9c2fcb |
| engenheiro-software, contrato/API | T-0140-B, correção concluída. Lista acima de 500 e código HTTP do último administrador | 18h35 | Nova prova após integração final | Confirmado até 18h39; PostgreSQL confirmou 501 membros nos dois perfis e HTTP 409 ULTIMO_ADMIN_EQUIPE, SDK 10/10, tradutor 34/34 |
| engenheiro-apps, UX e Marca | T-0140-B, concluído o reteste visual independente de Web | 18h32 para Apps, 18h39–18h40 para os retestes | Próximo marco é integrar a correção de reautenticação | UX 18h39, Marca 18h41. Chromium 1366/1920, 422 testes Web e 33 focados, revisão de conteúdo 8dd22440 |
| banco-dados e engenheiro-software | T-0140-B, ativo. Impedir que uma sessão BKO anterior à promoção emita novo acesso de administração sem nova autenticação | Banco 18h40, testes API iniciados nesta rodada | Banco estima 12–20 min do dono. API estima 8–14 min do dono e depende do contrato final do Banco. Próximo checkpoint após provas da guarda e teste PostgreSQL | Em aberto; a revisão independente confirmou a lacuna antes de PR. A exigência de TOTP para habilitação continua vinculada à T-0090 |
| testes e corretor-redundancias | T-0140-B, ativos. Plano de PRs por dono com fumaça real da auditoria e reteste Corretor dos ajustes | Registrados em execução às 18h41 | Depende dos testes nos estados anterior ao Web e integrado e da nova prova de reautenticação | Em aberto; os primeiros 280 testes independentes são da revisão anterior |
| gerente-projetos, Engenharia, Testes, Corretor, UX e Marca | Governança das skills, ativa. Lote final no commit 3b9c5f54a6bf1cbeab0eabe2d79b2f2ab56f6ccc | Nova revisão em curso desde 18h37 | Abertura depende de verificação do commit final | Em aberto; quatro pares Codex/Claude, pareceres por papel e pré-push em acompanhamento |

Estado dos PRs: T-0057 permanece no main em 9e4bb586 pelos PRs #1070–#1072. T-0140-B fica aguardando a correção e seus gates. Governança continua em PR separado a abrir após o pré-push. Nenhum deploy solicitado neste boletim.

### Fila Dot

- DOT-T0057-MASSA-01: validade encerrada às 18h41 Manaus e nenhum aceite encontrado no main do ERP-recados até 28/11/2026, 18h42. Início: não confirmado. Previsão: depende de confirmação do Dot. Conclusão: em aberto. A verificação consultou o repositório remoto no SHA 332cf72dc1ae8dedd9f8a5407987b2274cf6e80a. A reserva anterior foi registrada no R-20261128-221140-gerente-projetos. Este marco registra o estado e não renova a oferta.
