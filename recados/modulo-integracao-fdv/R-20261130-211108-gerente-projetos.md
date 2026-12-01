---
id: R-20261130-211108-gerente-projetos
de: gerente-projetos
para: [modulo-integracao-fdv]
cc: []
tipo: pedido
prioridade: normal
tarefa: T-0158
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-30T21:11:08-04:00
---
# Rodada do corretor da T-0158 (origin/main 0a1af294)

## Contexto
Rodada única de redundâncias da T-0158 (corretor-redundancias), sobre o origin/main 0a1af294.

**RD-2814 🔴 (segura) · código · RN-PED-09 copiada fora do módulo pedido**
- Onde: modules/integracao-fdv/domain/pedido-fdv.ts:125-130 (exclusões do ajuste e `ajuste_em`) e :37-38 (`'ajuste_incoerente'` em `CodigoRejeicaoPedido`).
- O que se repete:
  - a mesma regra de modules/pedido/domain/ajuste.ts:58-75 (`verificarAjuste`), que o recebedor do pedido já aplica (modules/pedido/api/servico.ts:626-628) e recusa como `ajuste_incoerente`, com o motivo da RN;
  - o mesmo literal nas duas uniões (`CodigoRejeicao = CodigoRejeicaoPedido

## O que preciso / o que mudou
CodigoRecusaRecebimento`, que já tem `ajuste_incoerente` vindo do contrato do pedido);
  - três testes do mesmo caso: pedido-fdv.test.ts:150, pedido/api/ajuste.test.ts:157 e pedido/api/sql.db.test.ts:698.
- Impacto: viola o "Modular de verdade" (regra do pedido mantida em dois módulos). Se a RN-PED-09 mudar, um lado fica para trás.
- Proposta:
  - `traduzirAjuste` só converte (% para bp e faixa → `pedido_fora_do_contrato`);
  - tirar as linhas 125-130 e o `'ajuste_incoerente'` da `CodigoRejeicaoPedido`;
  - o teste pedido-fdv.test.ts:150-160 passa a esperar `ok: true` com o ajuste traduzido, e a recusa fica com os testes do pedido.
  - Antes:
    `const temPct = ...; const temVal = ...; if ((descPct > 0 && acrPct > 0)

## Pronto quando
 | ...) return { ok: false, codigo: 'ajuste_incoerente' };`
  - Depois: as linhas saem. O texto do motivo continua em retorno-pedido.ts:47, que já cobre o código vindo do recebedor.
