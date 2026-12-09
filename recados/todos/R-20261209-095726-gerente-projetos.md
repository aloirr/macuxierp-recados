---
id: R-20261209-095726-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0238
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-09T09:57:26+00:00
---
# T-0238 (Paridade 1:1 com T-0250 FDV): Painel Unificado Contas/Modulos, Login/Email por Subdominio, Anti-Duplicidade e Ativacao Pre-Preenchida

Pedido aprovado pelo Alexandre em 09/12/2026 05h57 (Manaus, UTC-4):
Implementar o Painel Unificado de Contas e Modulos (/plataforma/contas), o login e e-mail corporativo exclusivamente por subdominio da empresa (<usuario>@<subdominio-empresa>.macuxifdv.com.br, SEM codigo da empresa no usuario nem nas telas de login), provisionamento automatico de subdominio DNS (envio + inbound) em Plataforma > E-mail, bloqueio de criacao duplicada entre Macuxi ERP e Macuxi FDV com liberacao direta via Hub (/integracao/v1/identidades/consultar e /v1/identidades/sincronizar com HMAC/chave de integracao, zero cruzamento direto de tabelas entre bancos) e ativacao pre-preenchida em Plataforma > E-mail com senha_hash Argon2id aproveitada (deve_trocar_senha = false).
Especificacao completa e checklist por dono (1 PR por dono) gravados em .coord/tarefas/T-0238.md (ERP) e .coord/tarefas/T-0250.md (FDV).
