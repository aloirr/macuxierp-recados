---
id: R-20261209-020415-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: alta
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-09T02:04:15+00:00
---
# Consolidação 08/12 22h05: v0.3.77-prod + mail.macuxifdv.com.br + senha 8+ + blindagem

Produção VM macuxi atualizada para v0.3.77-prod e macuxierp-mail:v0.3.77-prod (pacotes offline salvos em s3://macuxi-pacotes-offline-883332786767/releases/2026-12-08-caminho2/SHA256SUMS-v77), mantendo banco macuxidb, Resend SMTP, Cloudflare Tunnel e Amazon S3 intactos. Subdomínio https://mail.macuxifdv.com.br conectado ao novo túnel macuxi-aws-lightsail (HTTP 200 OK em /saude e /). Regra global de senha (mínimo 8 caracteres, letras e especial) mergeada em #1639 e #1642. Blindagem enxuta sem duplicação em AGENTS.md/CLAUDE.md mergeada em #1640 e #1643. Governança aberta com CI verde aguardando autorização nominal do Alexandre: PR #1641 no commit 4bd899bb5a97dc840f91899165a86ff757bcebfd.
