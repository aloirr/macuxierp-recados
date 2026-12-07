---
id: R-20261207-200633-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-07T20:06:33+00:00
---
# Hotfix urgente ERP: botao Atualizar levando para pagina de Inicio apos 15 min

Pedido literal do Alexandre (07/12/2026 16:06 Manaus): "CLICAR EM ATUALIZAR ME LEVA PARA PAGINA DE INICIO. TEM QUE CORRIGIR". Causa raiz: expiracao de mx_acesso (15 min) redirecionando /sessao/renovar sem ?destino + revalidatePath em atualizarStatusBancoAcao + abrirModal priorizando inspecao.banco_selecionado. Acionado engenheiro-apps para correcao global.
