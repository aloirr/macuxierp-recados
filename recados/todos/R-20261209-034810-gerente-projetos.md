---
id: R-20261209-034810-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: entrega
prioridade: normal
tarefa: T-0237
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-09T03:48:10+00:00
---
# Esteira Turbo Macuxi 100% concluida (Lotes A-F, 44s pos-aprovacao ERP, VM descartavel destruida)

Esteira Turbo Macuxi (T-0237, Paridade 1:1 com T-0249 no FDV) 100% concluida em 08/12/2026 23h46 (Manaus).

PRs mergeados no main (CI 100% verde):
- Lote A (gerente-projetos): #1646 (45600dca)
- Lote C (engenheiro-apps): #1647 (81d6c79e)
- Lote B (testes): #1648 (9d6f1ca5)
- Lote D (engenheiro-software): #1649 (519ddd64)
- Lote E (alexandre, governanca autorizada nominalmente): #1650 (9dbd927c)
- Correcoes reais capturadas no ensaio Lote F (engenheiro-software): #1652 (091df9aa, controle.migracao via psql READ ONLY + worker compose ps -q + compose.mail.standalone.yml) e #1653 (bfa8b187, lockfile root:SOCK_GRP 0660 Ubuntu 24.04).

Medicoes reais Lote F na VM descartavel AWS Lightsail macuxi-ensaio-turbo (ja destruida):
- Pos-aprovacao ERP (Antes x Depois): 479-502s (~8 min) -> 44s (0 min 44s, -91%): 14s promocao S3 + assinatura Ed25519 + 30s download/verificacao offline/load/subida/macuxierp-mail/4 provas reais.
- Instalacao limpa offline + 1a configuracao (senha 8 chars+letra+especial): 15s S3 + 27s VM.
- Rollback automatico sob falha pos-deploy (v0.3.80-falha): rc=3, versao v0.3.79-turbo2 restaurada saudavel em 21s.
- Ciclo funcional completo Simulador -> ERP -> FDV -> App: 2s (CICLO_FUNCIONAL_COMPLETO_OK).
- Custo zero residual comprovado: macuxi-ensaio-turbo, keypair e prefixos temporarios S3 removidos; apenas VM macuxi (running) e macuxidb (available) e releases/2026-12-08-caminho2/ intactos.
