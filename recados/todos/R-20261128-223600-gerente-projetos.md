---
id: R-20261128-223600-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0140
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-28T22:36:00+00:00
---
# Boletim ERP: subagentes, testes, PRs e Fila Dot

Atualizado em 28/11/2026, 18h36 (Manaus). Os horários de início e conclusão abaixo indicam o primeiro registro verificável quando o minuto exato da execução não consta em recado.

## Versões

- Produção: v0.3.33, SHA 13fb1c8, conforme R-20261128-131432-gerente-projetos.
- Em trabalho: v0.3.34, T-0140-B. A janela depende da correção, checagens e estimativas do caminho crítico.
- Próxima planejada: indefinida. Próximo marco do ERP: conferir a nova rodada de Acesso após provas do Web, contrato e revisões.

## Execução local e escopos reservados aos donos

| Agente ou papel | Tarefa, estado e escopo | Início (Manaus) | Previsão (Manaus) | Conclusão e evidência |
|---|---|---|---|---|
| gerente-projetos | T-0140-B, ativo. Integração, status, sequência de PRs por dono e cinco pareceres | 18h30, rodada atual | Após provas Web, contrato de leitura e nova rodada de pareceres; janela ainda indefinida | Em aberto; desenho e simulação aprovados no R-20261128-205823-gerente-projetos |
| engenheiro-software, implementação | T-0140-B, ativo. Contrato/ADR e montagem da API; remover incompatibilidade da lista acima de 500 sem acrescentar teto de cadastro | 18h35, retomada desta correção | Aguardando estimativa do dono e parecer do Banco | Em aberto. Primeira integração: SDK 46/46, API 18/18 com PG e 78 unitários verdes |
| banco-dados | T-0140-B, ativo. Migrations/rollback já implementados; verificar lista de mais de 500, ordem e compatibilidade | 18h35, novo parecer | Depende da análise de 0092/0093 e rollback | Em aberto no parecer; implementação 29/29 em PostgreSQL real com e sem superusuário |
| modulo-core | T-0140-B, concluído nesta rodada. Plugin, repositório e autorização | Em execução antes de 18h11 | Reteste depende do contrato/API congelados | Registrado concluído até 18h11; 72/72, SHA-256 7b902e0120b357182f156add2190deca089cf616c2d0a2eb51ae9bdbebe62a7a |
| engenheiro-apps | T-0140-B, ativo. Ações juntas, contraste, foco e navegação por permissões, somente Web | 18h32, correção registrada | 18h44–18h50, com margem sobre os 10–15 min informados pelo dono | Em aberto; rodada anterior Web 418/418, testes no Next/Chromium nos dois tamanhos em 28/11 |
| testes | T-0140-B, concluído nesta rodada. Teste integrado e inventário real de auditoria | Em execução às 18h11 | Nova rodada depende do congelamento SDK e Web | Registrado concluído até 18h30; 280/280 sem pulos em PG 16.15, 141/141 na fumaça, diff fb21a82df0e52b70d02a4fd3d07699f9b0f415187af3ceaafda2c8f94bfd9c89 |
| engenheiro-software, revisão independente | T-0140-B, bloqueado para liberação até alinhar leitura de equipes acima de 500 e composição Web/Testes | 18h30 | Cerca de 6 min com margem após provas do dono | Parecer registrado nesta rodada até 18h35, SHA-256 da árvore inicial 6d6bbfd34438c4ead868d65ec01b05ce5f3627df3b1f7b6f096c91e12437d65d; nova revisão em aberto |
| corretor-redundancias | T-0140-B, fila de reteste. Revisar deduplicação e esboço Web após correções dos donos | 18h30 | Após a revisão congelada de SDK e Web | Parecer de correções em 18h32, diff rastreado a9ef4e43; liberação em aberto |
| designer-ux | T-0140-B, fila de reteste. Teclado, foco, mensagem e conjunto das ações | 18h30 | Após capturas atualizadas em 1366 e 1920 | Parecer em 18h33, Chromium com API fictícia, SHA-256 3fb23bf62f3322b41ace830bb0cbb0ae3c4bb0c166f2e729438c126248ee4f0c; liberação em aberto |
| design-de-marca | T-0140-B, fila de reteste. Rótulo, cores e ações do formulário | 18h30 | Cerca de 6–10 min com margem após receber as correções | Parecer registrado até 18h35; duas larguras no Chromium, revisão Web 6e897ef9; liberação em aberto |
| gerente-projetos, Engenharia, Testes, Corretor, UX e Marca | Governança das skills, ativo. Quatro pares Codex/Claude, troca de conta e Fila Dot paralela | Em execução antes de 18h08 | Abertura depende do pré-push do commit final | Engenharia, Corretor, UX e Marca conferiram incremento do diff 92a1854e; Testes termina a rodada focal. Execução do pacote anterior: 6.471 aprovados, 6 pulados |
| engenheiro-software, modulo-cadastros e testes | T-0057, concluído no main. Contrato /v1/entrada, gravação e testes | Em execução antes dos PRs #1070–#1072 | Validação do usuário depende de ambiente isolado autorizado e massa fictícia pronta | Confirmado em 18h00 no R-20261128-220013-gerente-projetos. SHA 9e4bb586b6e3d50f18f93c6ce506aefad12de708. 43/43 ponta a ponta |

## PR, merge e publicação

- T-0057: #1070, #1071 e #1072 incorporados, CI verde em main. A referência do contrato para a análise do Simulador é o SHA final acima.
- T-0140-B: PRs ainda por abrir. Próximo passo é completar os ajustes e a verificação da sequência de lotes pelo controle de donos. A rota do Web e sua verificação de fumaça precisam de transição verde. Deploy e habilitação do menu seguem procedimento separado.
- Governança: PR separado em preparação. O merge depende do recado literal exigido pelo guardião para o número e SHA do PR.

## Fila independente reservada ao Dot

- DOT-T0057-MASSA-01, aguardando confirmação. Dono Dot, repositório aloirr/macuxifdv-simulador, análise em leitura da massa fictícia para regime_pis_cofins e CEST, ERP main 9e4bb586. Início: não confirmado. Previsão: aguarda aceite do Dot; validade da reserva até 18h41 Manaus. Conclusão: em aberto. Recados R-20261128-221140-gerente-projetos e R-20261128-221255-gerente-projetos.
- CAPACIDADE CODEX: desconhecida para este boletim. A fila admite outras reservas independentes apenas se houver autorização, disponibilidade e nenhum conflito. As frentes locais acima permanecem com seus respectivos donos.
