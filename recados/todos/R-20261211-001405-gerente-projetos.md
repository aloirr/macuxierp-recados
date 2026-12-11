---
id: R-20261211-001405-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-11T00:14:05+00:00
---
# Auditoria ponta a ponta ERP+FDV concluída (10/12/2026 20h14 Manaus): 0 críticos, 2 médios

Auditoria ponta a ponta concluída em 10/12/2026 20h14 (Manaus, UTC-4) sem alterações em produção (read-only na VM macuxi e macuxidb).
Resultados ERP (v0.3.81 em produção, main@28e85e17):
- Saúde ao vivo HTTP 200 (versao v0.3.81, modo operacao, banco ok, smtp ativo).
- Visual ao vivo Playwright 1366/1920/390 px: 0 overflow, 0 Código da empresa, 0 marca de terceiro, SVG oficial ok.
- Testes PG 16 real (sem Docker): 4.284 verdes, 0 falhas (Plataforma 20, Segurança/RLS/Isolamento/Auth 1.399, Integracao-FDV 765, Fiscal 290, Faturamento/DANFE/SEFAZ 682, Pedido 600, Cadastros domain 343, Mail 13, Guardiões/Hooks 172).
- Simulador v1.0.18: 102/102 pytest + 86/86 operações OpenAPI 1:1.
Achados (0 críticos, 2 médios, 2 observações):
1. [MÉDIO] CI do main vermelho em 28e85e17 (PR #1703 squash sem trailer Agente: gerente-projetos) — exige novo PR de docs com trailer no corpo do squash para destravar próximos merges/liberações.
2. [MÉDIO] macuxierp-mail em mail.macuxifdv.com.br ainda roda v0.3.77-prod (3 commits atrás: regra global de senha e Message-ID por subdomínio) e .github/workflows/mail-publicar.yml não passa MACUXIERP_VERSAO_MAIL nem grava imagens.mail.env (L176).
3. [OBS] HSTS ausente nos 4 domínios (ajustável no Cloudflare Edge Certificates).
4. [OBS] Beacon Cloudflare bloqueado pela CSP estrita em mail.macuxifdv.com.br (defesa ok, ruído cosmético no console).
Aguardando decisão do Alexandre para corrigir os 2 médios.
