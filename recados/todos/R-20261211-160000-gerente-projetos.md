---
id: R-20261211-160000-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-11T16:00:00+00:00
---
# Decisão Alexandre (11/12/2026 11h59 Manaus): T-0243 padronização external_id (chaves naturais limpas) + CHECK <= 200

Decisão literal do Alexandre registrada em 11/12/2026 11h59 (Manaus, UTC-4):

Aprovo a padronização de todos os external_id para o padrão de mercado (chaves naturais limpas do ERP de origem, sem prefixo de empresa THA-/BAP- e sem prefixo de tabela/entidade FIL-/CLI-/PRO-/VEN-/FOR-/PRZ-/TAB-/PRE-/EST-/PED-/NF-/TIT-).

Escopo coordenado (ERP T-0243 · FDV T-0255 · Simulador):
1. Padrão oficial de external_id: cadastros nativos do ERP e pré-cadastros do FDV mantêm external_id = NULL (RD-0317 / ADR 0010 / RN-CORE-59); pedidos offline do App mantêm pedido_uuid (UUID v4); registros externos usam chave natural limpa separada por '-' (Filial <codigo>, Vendedor <codigo_6d>, Forma <codigo_forma>, Prazo <codigo_condicao>, Produto/oferece_junto/similares <sku>, Tabela <codigo_tabela>, Preço <filial>-<tabela>-<sku>-<unidade> ou <tabela>-<sku>-<unidade>, Depósito <filial>-<deposito>, Estoque <filial>-<deposito>-<sku>, Cliente <codigo>-<loja>, Pedido histórico <filial>-<numero_pedido>, NF histórica <filial>-<serie>-<numero_nf>, Título <filial>-<serie>-<numero_nf>-<parcela>, Usuário plataforma <codigo_6d> ou GER-<slug>/SUP-<slug>).
2. Macuxi ERP (T-0243): migração aditiva (banco-dados) alinhando CHECK (length(external_id) <= 200) nas tabelas ainda em 64 (plataforma.* da 0003/0125, pedido.* e faturamento.* da 0013, ADR 0019) + documentação da convenção no guia da API REST /v1 e Conector (engenheiro-software) + validação em Postgres 16 local sem Docker, testes, lint, typecheck, coord.mjs verificar, corretor-redundancias e engenheiro-software.
