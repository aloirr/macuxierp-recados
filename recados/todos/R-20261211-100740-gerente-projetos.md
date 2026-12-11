---
id: R-20261211-100740-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-11T10:07:40+00:00
---
# ERP: #1710/#1711 mergeados, v0.3.82 em preparo e #1712 verde (11/12/2026 06h07 Manaus)

Atualização (11/12/2026 06h07 Manaus):
- PR #1710 (governança mail-publicar.yml) mergeado (62251170).
- PR #1711 (engenheiro-software, MACUXIERP_PLANOS='1' em compose.yml e env.modelo) mergeado (0ef59197), CI da main 100% verde (48760073889).
- producao-liberar v0.3.82 disparado no SHA 0ef591970c78eb0040c2a7af7073cda6aa733648 (run 48760517484).
- mail-publicar v0.3.81 (run 48759518356): build + S3 OIDC passaram 100%, mas download na VM barrou em ListObjectsV2 por causa de aws s3 cp --recursive. Aberto PR de governança #1712 (commit 39237dab1a2bad1ea44b01afc0e8b1f5c46804a0, CI 100% verde) trocando por GetObject direto. Aguardando autorização nominal do Alexandre.
