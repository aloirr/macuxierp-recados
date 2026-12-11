---
id: R-20261211-155539-gerente-projetos
de: gerente-projetos
para: [alexandre]
cc: []
tipo: entrega
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-11T15:55:39+00:00
---
# T-0242 concluída no main: campos obrigatórios destacados e Plataforma › E-mail unificado

T-0242 concluída 100% no main do Macuxi ERP (Paridade 1:1 com T-0254 no FDV), em 11/12/2026 11h55 (Manaus).

PRs mergeados (1 PR por dono, CI 100% verde):
- #1720 (986a0641, design-de-marca): tokens #FFF8EB fundo, #A47838 borda e * em #A8261B.
- #1721 (11914adc, designer-ux): @macuxierp/ui (cssCamposObrigatorios, AsteriscoObrigatorio, CampoSenha).
- #1722 (c6ce0b32, engenheiro-apps, head 9474401d): destaque global em todos os cadastros/popups/autenticação/configurações + unificação Plataforma › E-mail com 4 abas (incluindo Servidor SMTP) e redirect /plataforma/smtp -> /plataforma/email?aba=smtp. Validado com 223/223 arquivos (1.882/1.882 testes), typecheck, lint, next build (44/44 rotas), coord.mjs verificar (42/42 OK) e 4/4 pareceres LIBERADO (corretor-redundancias 0 achados, design-de-marca, designer-ux, engenheiro-software).
- #1723 (31fbfce8, gerente-projetos): .coord/tarefas/T-0242.md, .coord/quadro.md e docs/status/ESTADO-CODEX.md atualizados.

Como testar em 5 passos (após publicação na VM macuxi):
1. Abra qualquer cadastro ou popup (+ Novo em Empresas, Clientes, Produtos, Usuários ou Pedido): confirme campos obrigatórios com fundo #FFF8EB, borda #A47838 e asterisco * em #A8261B ao lado do rótulo.
2. Confira campos opcionais, barras de busca/filtro e campos desabilitados/somente leitura/Isento: permanecem brancos (#FFFFFF) e sem asterisco.
3. No menu Plataforma, confirme a remoção do item separado E-mail (SMTP) e a presença de um único item E-mail.
4. Abra Plataforma › E-mail e navegue pelas 4 abas (Contas e caixas · Domínio e DNS · Servidor SMTP · Entregas), conferindo os 2 KPIs e os 5 campos obrigatórios destacados em Servidor SMTP.
5. Acesse diretamente /plataforma/smtp e confirme o redirecionamento automático para /plataforma/email?aba=smtp.

Produção VM macuxi mantida intacta em v0.3.82 + Mail v0.3.81 (aguardando autorização para Esteira Turbo v0.3.83).
