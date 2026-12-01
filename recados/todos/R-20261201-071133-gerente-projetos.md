---
id: R-20261201-071133-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0165
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-01T07:11:33-04:00
---
# T-0165: simulação aprovada e decisões D1–D7 (etapa 2, v0.3.44)

Texto literal (01/12/2026, ~08h12 de Manaus, via gerente sênior): "T65 aprovado / D1 sim / D3 trava fixa / D6 sim / D7 sim". D2 fora (SMTP já existe). D4 A e D5 A decididas pelo gerente sênior. Antes, ~07h30: "PF1 não. o master pode editar as permissoes dos perfis. / PF2 sim / PF3 sim". Feito: RN-CORE-53 a 59 no doc 03; migração 0110 reservada; etapa 2 em ondas (ADR, e-mails e banco → SDK/API e core → telas → testes, corretor, marca e revisão), plano em .coord/tarefas/T-0165.md. Muda contrato: criar e redefinir usuário (equipe e clientes) não devolvem mais senha ({ email_enviado: true }); consumidor único é a apps/web, no mesmo lote.
