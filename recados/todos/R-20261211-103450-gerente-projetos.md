---
id: R-20261211-103450-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-11T10:34:50+00:00
---
# PRODUÇÃO ATUALIZADA (11/12/2026 06h34 Manaus): Macuxi ERP v0.3.82 (Planos ativos) + Macuxi Mail v0.3.81

Publicações concluídas e validadas ao vivo na VM macuxi em 11/12/2026 06h34 (Manaus, UTC-4), mantendo banco macuxidb, Resend, HTTPS, S3 e FDV v1.0.81 100% intactos:
- Macuxi ERP v0.3.82 (Issue #1715, run 48764241592, 1m09s na VM, SHA 0ef591970c78eb0040c2a7af7073cda6aa733648): MACUXIERP_PLANOS='1' ativo em produção (Paridade 1:1 com o FDV). /v1/saude = versao v0.3.82, modo operacao, banco ok, smtp ativo; /v1/plataforma/planos = HTTP 401 (ativo, antes 404).
- Macuxi Mail v0.3.81 (PR #1714, run 48763946630, 60s totais sem reiniciar ERP/FDV): /saude = versao v0.3.81, banco ok.
- Macuxi FDV v1.0.81 + Biblioteca: /v1/saude = versao v1.0.81, modo operacao, banco ok, outbox 0, alertas []; biblioteca HTTP 200.
