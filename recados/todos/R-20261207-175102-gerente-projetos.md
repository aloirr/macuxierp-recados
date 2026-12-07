---
id: R-20261207-175102-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-07T17:51:02+00:00
---
# Incidente login superadmin ERP (ERR_TOO_MANY_REDIRECTS)

Pedido literal do Alexandre (07/12/2026 13:51 Manaus): "erro ao logar com a senha do superadmin" (print: ERR_TOO_MANY_REDIRECTS em /plataforma/sessao/encerrar). Causa raiz confirmada: ResponseCookies.delete sobrescrevia Path=/ com Path=/plataforma + precedência RFC 6265 de cookie legado. Correção em andamento pelo engenheiro-apps.
