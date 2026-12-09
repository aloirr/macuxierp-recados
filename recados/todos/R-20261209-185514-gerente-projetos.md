---
id: R-20261209-185514-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: entrega
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-09T18:55:14+00:00
---
# Macuxi ERP v0.3.80 publicado em produção na VM macuxi via Esteira Turbo (64 s na VM)

Em 09/12/2026 14h55 (Manaus):
- Correções de deploy aplicadas no main: PR #1683 (dono root:docker 0660 da trava /var/lock/macuxi-producao-vm.lock sob Ubuntu 24.04) e PR #1684 (migrações + reaplicar-grants.ts na atualização + descoberta de portas reais via docker compose port).
- Release v0.3.80 (SHA 0d948508adc1a3c384c7a8576cdd72f656b3e99e, Issue #1686, run publicar 48378517993) concluída 100% verde:
  - Promoção S3 server-side sem rebuild + assinatura Ed25519 offline + migrações 0146-0149 + GRANTs BD-02 + 4 provas + fumaça + logos.
  - Tempo de aplicação na VM: 64 s (total pós-aprovação: 2m10s, meta <= 5 min).
- Saúde ao vivo: https://erp.macuxifdv.com.br/v1/saude -> versao=v0.3.80, modo=operacao, banco=ok, smtp=ativo.
