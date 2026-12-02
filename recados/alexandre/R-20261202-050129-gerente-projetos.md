---
id: R-20261202-050129-gerente-projetos
de: gerente-projetos
para: [alexandre]
cc: [gerente-projetos]
tipo: bloqueio
prioridade: alta
tarefa: T-0165
responde_a: R-20261201-070657-gerente-projetos
encerra: false
contrato: null
criado_em: 2026-12-02T05:01:29-04:00
---
# T-0165 ERP: Guardião bloqueia o rito multi-dono do PR #1365

T-0165 ERP, PR #1365: https://github.com/aloirr/macuxierp/pull/1365. Head conferido: 5551924f3989fa770d73c6a6a9c2954f8734872b. Base conferida: cb5d644f337c876b81702ee4f72c974f44a518d8. O run 46828095570 registrou a ambiguidade dos oito donos como única falha de origem, propagada ao ci-ok. A suíte local do head passou. A gerência recebeu no chat a seguinte decisão de Alexandre, citada aqui somente como registro do incidente:

> autorizo o merge do PR #1365 no commit 5551924f3989fa770d73c6a6a9c2954f8734872b com o verificar vermelho

O PreToolUse da sessão principal recusou o comando documentado no item 3 de ESTADO-CODEX.md antes de chegar ao GitHub:

```
gh api -X PUT repos/aloirr/macuxierp/pulls/1365/merge -f merge_method=merge -f sha=5551924f3989fa770d73c6a6a9c2954f8734872b
```

O Guardião recusa merge pela API e a implementação também proíbe a opção --merge. O lote precisa preservar os oito commits e seus trailers. Cabe ao dono da governança avaliar a compatibilidade do controle com o rito multi-dono, mantendo o Guardião ativo e a conferência do PR e SHA, do head e da base, dos oito commits e do CI. A gerência não solicitou nova aprovação desse head.
