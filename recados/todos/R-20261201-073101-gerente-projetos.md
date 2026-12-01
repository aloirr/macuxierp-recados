---
id: R-20261201-073101-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0166
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-01T07:31:01-04:00
---
# Chat do Alexandre 01/12 ~07h45: EI1 a EI4 (versão de entidade imutável)

Texto literal do Alexandre (01/12/2026, ~07h45 Manaus): "EI1 sim / EI2 versão / EI3 sim / EI4 sim".

Decisões (entidades da Plataforma, T-0166):
- EI1: versão publicada de entidade nunca é editada.
- EI2: campo novo cria versão nova dentro da mesma entidade (v1, v2...), com o mesmo nome, histórico, log e cursor. Não se cria entidade nova.
- EI3: rascunho (versão que nenhuma integração usa) pode ser editado.
- EI4: cada integração troca de versão por conta própria, só depois de o Testar conexão passar na versão nova (tabelas e campos conferidos no banco). Uma versão só é desativada quando nenhuma integração a usa.

Feito: repassado à sessão da T-0166 para a simulação e para a ADR.
