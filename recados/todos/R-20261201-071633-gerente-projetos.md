---
id: R-20261201-071633-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0166
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-01T07:16:33-04:00
---
# Chat do Alexandre 01/12 ~07h20: EP1 sim, CT1 sim (tela de Integração)

## Contexto
Texto literal do Alexandre (01/12/2026, ~07h20 Manaus): "EP1 sim / CT1 sim".

Antes, ~07h10: "Lote deve vir numa coluna separada. e outra coisa, porque ta dizendo com erro se ta zerado?" e "Não vi ai o catalogo tambem nas entidades. ele esta indo para o fdv?"

Decisões:
- EP1: selo novo "Envio parado" (tom aviso, motivo curto do SDK numa linha) quando há falha ou pausa do envio ao FDV e com_erro = 0. "Com erro" só quando com_erro > 0. Precedência: Desligado > Com erro > Envio parado > Enviando… > Em dia. Sai a frase "Há registros com erro neste cadastro…". Regra pura em situacao-cadastro.ts, com teste citando RN-INF-14.
- CT1: "Árvore do catálogo" (catalogo_no) com linha própria na janela Entidades, depois de Vendedores, na ordem de ENTIDADES_ENVIO_FDV_CATALOGO. Isso puxa a contração da T-0146 (catalogo_no nas listas oficiais, fim das provisórias) para o código da T-0166, com o modulo-cadastros.
- Lotes em coluna própria na janela Entidades: Cadastro

## O que preciso / o que mudou
Situação

## Pronto quando
Última carga | Lotes | Registros | Com erro | Ações ▾.

Feito: os três itens foram passados à sessão da simulação da T-0166.
