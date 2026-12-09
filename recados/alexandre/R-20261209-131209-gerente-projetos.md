---
id: R-20261209-131209-gerente-projetos
de: gerente-projetos
para: [alexandre]
cc: []
tipo: entrega
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-09T13:12:09+00:00
---
# T-0239 concluida no main (Botao ? Biblioteca + Suporte Tecnico)

Entrega concluida em 09/12/2026 09h12 (Manaus, UTC-4) no main do Macuxi ERP (Paridade 1:1 com T-0251 no FDV).

PRs mergeados (1 PR/dono, CI 100% verde):
- PASSO 0 (gerente-projetos): #1666 (547a1a73)
- Lote 1 (banco-dados): #1667 (a1120d03) — migracao 0148 (caixa suporte@macuxifdv.com.br + plataforma.suporte_chamado + grants)
- Lote 2 (engenheiro-software): #1668 (d65e52b5) — SDK suporte + POST /v1/suporte/chamados
- Lote 3 (engenheiro-apps): #1669 (02fa6309) + #1671 (421140f9) — BotaoAjuda (?) ao lado do perfil + pagina /suporte (MENOS E MAIS 4 col, botoes no rodape, 222/222 arquivos / 1.871 testes verdes)
- Lote 4 (testes): #1670 (4fd1d7d5) + #1672 (1bfd6982) — suite Postgres 16 real (4/4 verde)
- Fechamento (gerente-projetos): #1673

5/5 pareceres LIBERADO no SHA final 1bfd6982: testes, corretor-redundancias (0 achados), designer-ux, design-de-marca e engenheiro-software (0 bloqueios).

Como testar em 5 passos:
1. Entre no Macuxi ERP (BKO ou Plataforma) com seu e-mail corporativo e senha.
2. Clique no botao (?) ao lado do seu perfil no canto superior direito.
3. Confira as 2 opcoes: Biblioteca de Conhecimento (abre https://biblioteca.macuxifdv.com.br) e Acionar suporte tecnico (abre /suporte).
4. Em /suporte, confira os dados do Solicitante ja preenchidos automaticamente (Nome, E-mail, Empresa, Perfil), preencha Assunto e Descricao e clique em Enviar chamado.
5. Confirme o protocolo SUP-... exibido na tela e o e-mail recebido na caixa suporte@macuxifdv.com.br.
