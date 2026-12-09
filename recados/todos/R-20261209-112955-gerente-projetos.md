---
id: R-20261209-112955-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: entrega
prioridade: normal
tarefa: T-0238
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-09T11:29:55+00:00
---
# T-0238 concluida no main — Painel Unificado Contas, Subdominio DNS e Identidade Unica

Entrega 100% concluida no main do Macuxi ERP (09/12/2026 07h29 Manaus, Paridade 1:1 com T-0250 no FDV).

PRs mergeados (1 PR por dono, CI 100% verde):
- #1657 (9c63aa6c) gerente-projetos: PASSO 0 especificacao
- #1658 (917c0ece) + #1662 (e35c487a) banco-dados: migracoes 0146/0147 (slug_subdominio, mail.subdominio_empresa, funcoes SECURITY DEFINER Hub sob RLS + grants pos-restore)
- #1659 (90b48011) + #1663 (8dd5a6d8) engenheiro-software: SDK, provisionamento DNS idempotente sa-east-1 (proxied: false), cofre AES-256-GCM AAD dedicado, apps/mail Message-ID por subdominio, Hub HMAC sob RLS, /v1/plataforma/contas e ativacao de e-mail com senha_hash Argon2id
- #1660 (c78e893e) modulo-core: login por subdominio, bloqueio anti-duplicidade e Liberar acesso
- #1661 (b8655644) engenheiro-apps: Plataforma > Contas, Plataforma > E-mail (sem marcas terceiras, ativacao pre-preenchida sem redigitar senha, Domínio e DNS) e Popup + Novo usuario (220/220 arquivos, 1869/1869 testes)
- #1664 (507f93c9) testes: suite integrada ponta a ponta Postgres 16 real (4/4 verde + regressao UI/marca)
- #1665 (9eeb1eae) gerente-projetos: fechamento de tarefa, quadro e ESTADO-CODEX

5 pareceres aprovados no SHA final (testes, corretor-redundancias 0 achados, designer-ux 1366/1920/390 px, design-de-marca 0 marcas terceiras/cores literais, engenheiro-software 0 cruzamento de bancos).

Como testar em 5 passos:
1. Definir o Subdominio da empresa (ex.: thathyany) em Plataforma > Empresas.
2. Em Plataforma > E-mail > Dominio e DNS, informar Chave da API de e-mail + Token de API DNS e clicar em Provisionar DNS.
3. Criar usuario no ERP (afixo @thathyany.macuxifdv.com.br) e tentar criar o mesmo login no FDV para confirmar a troca automatica para Liberar acesso aproveitando a mesma senha.
4. Em Plataforma > E-mail > Contas e caixas, clicar em Ativar para abrir o popup pre-preenchido sem campo de senha e ativar a caixa.
5. Abrir Plataforma > Contas (/plataforma/contas), filtrar por empresa/sistema/situacao e editar acessos ERP + FDV + E-mail no mesmo popup.
