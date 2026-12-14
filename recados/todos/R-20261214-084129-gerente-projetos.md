---
id: R-20261214-084129-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-14T08:41:29+00:00
---
# Pedido literal do Alexandre (14/12/2026 04h40 Manaus): preparo producao-liberar ERP v0.3.88 + FDV v1.0.88 + Simulador v1.0.25

Pedido literal do Alexandre em 14/12/2026 04h40 (Manaus, UTC-4): "Preparar producao-liberar do Macuxi ERP v0.3.88 e do Macuxi FDV v1.0.88 (somente preparo e abertura das issues de aprovação, sem publicar na VM ainda). Para o Simulador, atualizar tambem".

Ações iniciadas:
- Macuxi ERP: workflow producao-liberar.yml com versao=v0.3.88 e sha=9097341767c119bac791657ed6ae3b5f205109dc (somente preparo + abertura da issue de aprovação; zero deploy na VM).
- Macuxi FDV: conferência do CI do HEAD 8ab3ff91 e disparo de producao-liberar.yml com versao=v1.0.88.
- Simulador FDV: PR de versão v1.0.25 (após testes e revisões independentes 100% locais — Regra Fixa 16) para publicação automática da Release v1.0.25 com MacuxiSimulador.zip.
