---
id: R-20261204-231215-gerente-projetos
de: gerente-projetos
para: [alexandre]
cc: []
tipo: entrega
prioridade: normal
tarefa: T-0054
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-04T23:12:15+00:00
---
# T-0090 (MFA/TOTP + macuxierp_config) e T-0054 (Planos A+D + Piloto) concluidas no main (8cae14f7)

Concluida em 04/12/2026 (Manaus) a implementacao completa de T-0090 (ADR 0012 §7-A) e T-0054 (ADR 0022), apos aprovacao da simulacao visual pelo Alexandre.

PRs mergeados via squash no main (CI 100% verde, 1 dono por PR):
- #1410 (banco-dados, 09cdd15a): migracoes 0125 (planos/licencas/trava DB/seed 5 planos) e 0126 (ALTER ROLE macuxierp_config LOGIN + TOTP/recuperacao + exigir_sessao_fator).
- #1411 (engenheiro-software, c0f7bddd): SDK planos/totp/pg/portal-config, pool macuxierp-api-config + rotas TOTP na API, compose e scripts de producao (--zerar-totp, --destravar).
- #1412 (modulo-core, 9f08f080): 5 rotas de planos no /plataforma, GET /v1/core/assinatura, travas de usuarios/adicionais atras de MACUXIERP_PLANOS=1.
- #1413 (modulo-cadastros, cd8e6fb0): trava de filiais emissoras (RN-PLA-04) atras de MACUXIERP_PLANOS=1.
- #1414 (engenheiro-apps, 050decc8): tela /plataforma/segundo-fator (T-0090), bloco de plano/assinatura/isencao no /plataforma e bloco Plano da empresa no BKO (T-0054), com regras MENOS E MAIS e botoes embaixo e juntos.
- #1415 (gerente-projetos, af711879): quadro, backlog e RN-PLA-01..06 no doc 03 atualizados.
- #1416 (testes, 8cae14f7): testes E2E no Postgres real + Fastify real, RLS 0126 e fumaca-rotas.json (179/179 verdes).

Seguranca em producao:
- T-0054 nasce desligada (MACUXIERP_PLANOS ausente ou != 1).
- T-0090 so exige pool dedicado + TOTP quando MACUXIERP_SENHA_CONFIG e MACUXIERP_CHAVE_TOTP forem configuradas no .env da VM.
- Proxima versao candidata para producao-liberar: v0.3.48 (main 8cae14f7, CI de push verde).
