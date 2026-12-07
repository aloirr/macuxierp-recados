---
id: R-20261207-141447-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-07T14:14:47+00:00
---
# Diretriz Executiva 07/12/2026 10h14 (Manaus) — Auditoria pós v0.3.69 e Ratificação ERP-02 (PR #1547)

Data/hora (Manaus): 07/12/2026 10h14.
Pedido literal do Alexandre (Diretriz Executiva pós FDV v1.0.71 / ERP v0.3.69):

1. BLOCO 1 (BD-01..BD-05): conferência obrigatória sem aceitar tabela ausente como 0 e COUNT(*) exato + reconciliação por tenant_id + teste real em PG 16 com 2 empresas; rotina SQL idempotente oficial de reaplicação de GRANTs pós-restore (macuxierp_app/worker/leitura/config) com verificação autenticada por papel + isolamento RLS; proteção contra restore parcial (--single-transaction / staging atômico); confirmação real de retomada do worker via docker compose ps --status running e exibição de falha dupla no painel; inspeção sem reltuples/falsos positivos, proibindo migOrigem === null && migDestino === null como igual, checksum/amostra determinística e teste real de TOC em PG 16.
2. BLOCO 2:
   - CICLO-01 (modulo-integracao-fdv): mapear tabela_preco_external_id em mapearCliente e recomposicao.ts (fonte_refs.tabela_preco_id).
   - CICLO-02/03 (modulo-cadastros): devolver codigo em /v1/filiais e /v1/filiais/:id (API REST e OpenAPI).
   - ERP-01 (modulo-cadastros): regra determinística FNV-1a 32-bit de 8 hex maiúsculos sobre semAcento em codigoSegmentoCatalogo quando houver símbolo fora de [A-Z0-9 ] (ex.: Suporte+ ≠ Suporte- ≠ Suporte), + proteção de colisão no fluxo legado catalogo_no.
3. BLOCO 3:
   - ERP-02 (Ata de desvio de governança e ratificação): registra-se que o merge do PR #1547 (.github/workflows/mail-publicar.yml, .claude/**) em 06/12/2026 ocorreu com aprovação genérica ("Tudo aprovado"), em desvio ao protocolo que exige número e SHA de 40 caracteres antes do squash. Trava reforçada para todos os próximos PRs de governança. Ratificação nominal pós-merge do Alexandre: "autorizo o merge do PR #1547 no commit ff945409af4a14eaa585edd7383de6eaabd778ba".
   - ERP-03 (gerente-projetos): reconciliar .coord/quadro.md e docs/status/ESTADO-CODEX.md até v0.3.69 com SHA, issue e evidência de publicação.
   - Reteste Integrado pós-merges.
