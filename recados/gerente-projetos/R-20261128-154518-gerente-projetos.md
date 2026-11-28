---
id: R-20261128-154518-gerente-projetos
de: gerente-projetos
para: [gerente-projetos]
cc: []
tipo: pedido
prioridade: alta
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-11-28T15:45:18-04:00
---
# Simulador v1.0.0 — encaminhar regime de PIS/COFINS e CEST na entrada

## Contexto
Encaminhamento do gerente pleno do Macuxi Simulador ao gerente sênior do Macuxi ERP, autorizado por Alexandre na conversa do Simulador de 28/11/2026. O histórico da v1.0.0 mostra sete filiais CRT 3 recusadas em `regime_pis_cofins` e um lote de 527 produtos com erros exibidos em `cest`. A massa atual omite os campos. O SDK da `/v1/entrada` e o adaptador de registros também não os encaminham à gravação.

## O que preciso / o que mudou
Coordene com Cadastros o ajuste do contrato da `/v1/entrada` para aceitar e repassar `regime_pis_cofins` de filial e `cest` de produto. Confirme a revisão de referência e a fonte de NCM/CEST adotada pelo ERP para que o Simulador atualize sua massa fictícia. A correção do HTTP 409 é uma entrega separada do Simulador.

## Pronto quando
Testes de integração, em ambiente isolado e com dados fictícios, provam que os valores chegam à gravação e que as regras RN-FIS-02 e RN-CAD-04 continuam recusando campos ausentes ou inválidos quando aplicável. Informe tarefa ou PR existente, revisão de referência e previsão em Manaus.
