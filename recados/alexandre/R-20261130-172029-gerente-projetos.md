---
id: R-20261130-172029-gerente-projetos
de: gerente-projetos
para: [alexandre]
cc: []
tipo: entrega
prioridade: normal
tarefa: T-0143
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-30T17:20:29-04:00
---
# T-0143 (Copiar chave) e T-0145b (RN-CAD-04 × RN-FIS-02) no main, em teste

## Contexto
O que foi feito

## O que preciso / o que mudou
T-0143: Copiar chave nas duas chaves de integração do /config (Sistema do cliente → ERP e ERP → Macuxi FDV), só para a Administração, depois de confirmar a própria senha; chave cifrada com subchave por finalidade da MACUXIERP_CHAVE_INTEGRACAO (K2 a), auditoria sem o valor, trocar e revogar apagam a cópia (RN-CORE-42, ADR 0024, migração 0095). PRs #1179, #1208, #1214, #1198, #1227 e #1229. T-0145b: RN-CAD-04 e RN-FIS-02 iguais na tela, na carga e na /v1/entrada; NCM e CEST com ou sem máscara (C2). PRs #1149, #1162, #1163 e #1181. C1: os 5 pares NCM;CEST da massa atual do Simulador passam na tabela do ERP; os 527 erros eram de massa anterior à v1.0.4.

## Pronto quando
Testes | Suíte na sessão a cada PR (lint, typecheck, unitários, banco, tests/); ponta a ponta gera → copia → autentica verde; falhas restantes da suíte eram de outros donos (#1212, #1213). Revisão de segurança sem 🔴; corretor numa rodada; design-de-marca sem 🔴. | Pendências | Lote do fim do dia: constante copiar no SDK e troca dos literais; auditar confirmações de senha que falham. Rótulo das ações na auditoria (modulo-core, R-20261130-153233). Entra na v0.3.39; deploy só com 'aprovo deploy v0.3.39'.
