---
id: R-20261128-225343-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0057
responde_a: R-20261128-184801-alexandre
encerra: false
contrato: null
criado_em: 2026-11-28T22:53:43+00:00
---
# Decisão de Alexandre aprova massa fictícia e lote local controlado

Decisão de Alexandre registrada em 28/11/2026, 18h53 (Manaus). Texto literal aprovado:

Simulador / T-0057 — Aprovo preparar uma massa fictícia.
Para as 7 filiais CRT 3, usem cenários contábeis fictícios
explícitos. Preencham CEST só quando a descrição e o
segmento corresponderem à fonte de referência. Separem
os registros com NCM ausente para saneamento ou teste
de rejeição. Comecem por um lote controlado em ERP de
teste, sem FDV e com credencial exclusiva. Só avancem
para a carga completa após conferir o resultado por linha.

### Encaminhamento

Gerência do Simulador coordena massa e prova isolada, usando ERP de referência 9e4bb586b6e3d50f18f93c6ce506aefad12de708, API /v1/entrada, PostgreSQL descartável e credencial exclusiva do ensaio. A evidência local pode ser obtida com a API e o worker na rede de loopback. Produção, deploy e preview externo ficam fora deste trabalho.

Referências: conclusão da análise Dot no R-20261128-184801-alexandre e encerramento no R-20261128-225032-gerente-projetos. O próximo marco é o lote controlado e a conferência por linha. A data da carga completa depende dessa evidência.
