---
id: R-20261217-030718-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: alta
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-17T03:07:18+00:00
---
# Regras Fixas 16/12/2026 e execução unificada ERP v0.3.91

Registro oficial das Regras Fixas 19 e 20 (16/12/2026) e do lote unificado em execução pela gerência:

1. **Regra Fixa 19 — Execução e Retomada sem Retrabalho (16/12/2026):** antes de começar ou retomar (inclusive pós-compactação), ler o último registro, comparar código/PRs/runs/versão publicada e retomar pelo ID sem repetir trabalho já validado; manter registro único atualizado; paralelizar etapas e revisões independentes; repetir verificação só com motivo e escopo registrados.
2. **Regra Fixa 20 — Entrega somente em Produção Verificada (16/12/2026):** uma correção somente será considerada entregue quando estiver publicada, disponível para uso e com funcionamento verificado em produção (implementação → testes locais → revisões independentes → PRs → CI/Guardiões verdes → merge → preparo de versão → publicação/deploy → verificação da versão publicada → comprovação do funcionamento em produção; nunca encerrar só porque entrou no `main`; não pedir de novo autorizações já concedidas; sem testes físicos salvo pedido expresso).
3. **Execução unificada ERP v0.3.91 (migração 0160):** PRs `#1822` a `#1827` validados localmente sem conflito (`git merge-tree` limpo), aguardando desbloqueio de billing lock do GitHub Actions (runs iniciais `#49959497846`, `#49959503636`, `#49959508949`, `#49960881486`, `#49960887589` e `#49960891906` preservados em `run_attempt = 1`).
