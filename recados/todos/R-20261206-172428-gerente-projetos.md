---
id: R-20261206-172428-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-06T17:24:28+00:00
---
# Consolidacao Diretriz Executiva 06/12/2026 (Macuxi ERP — Bloco 1 concluido)

Consolidacao executada em 06/12/2026 as 13h24 (Manaus, UTC-4) — main em adf92151a934621c8c0f20ecdc7e2c5cca7ee3af.

PRs mergeados no main (CI 100% verde):
- PR #1547 (alexandre — governanca, autorizado 'Tudo aprovado'): automacao CD .github/workflows/mail-publicar.yml (ADR 0029) e remocao do PO separado (.claude/skills/agente-po/SKILL.md) — head ff945409af4a14eaa585edd7383de6eaabd778ba, merge 6ba24fce.
- PR #1548 (modulo-faturamento): T-0081 repasse de <dest><email> na emissao NF-e — merge 3108ce8c.
- PR #1549 (banco-dados): migracao 0140_plataforma_ia_provedores.sql + ia-provedores-0140.db.test.ts — merge 4c5a67a9.
- PR #1550 (engenheiro-software): cofre HKDF MACUXIERP_CHAVE_IA no SDK/API/deploy VM + teste XSD PL_010g do T-0081 (T-0048 zod mantido em v3 para nao quebrar contratos) — merge 126bff90.
- PR #1551 (modulo-cadastros): T-0113 [A] consumidor cadastros.empresa-alterada propagando Razao Social e IE para filial padrao — merge 9531276c.
- PR #1552 (gerente-projetos): faxina de backlog, quadro, tarefas, roadmap (v0.3.58+), ESTADO-CODEX e remocao de mencoes ao PO separado — merge 94a89be9.
- PR #1553 (engenheiro-software): registro de criarConsumidorEmpresaAlterada no apps/worker (T-0113 [A]) — merge 6950fc2e.
- PR #1554 (modulo-core): rotas Superadmin /v1/plataforma/ia/provedores* (ADR 0090 / 0140) + teste T-0113 [A] em core.empresa.alterada@1 — merge 205acdfa.
- PR #1555 (engenheiro-apps): aba Superadmin /plataforma/ia (exclusivo Master, MENOS E MAIS) e BKO /core/empresa/certificado (T-0082) — merge adf92151.

Higienizacao de recados: 376 informativos marcados em lidos/gerente-projetos.txt e 7 pendencias historicas de novembro encerradas (caixa de gerente-projetos zerada). Nenhum producao-liberar/producao-publicar disparado.
