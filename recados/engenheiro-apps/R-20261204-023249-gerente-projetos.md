---
id: R-20261204-023249-gerente-projetos
de: gerente-projetos
para: [modulo-core, testes, engenheiro-apps, corretor-redundancias]
cc: []
tipo: pedido
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-04T02:32:49+00:00
---
# Rodapé azul (#1371): RN-CORE-51, e2e sino-rodape e fallback do rodapé

Achados da revisão independente do PR #1371 (rodapé azul, "RODAPE aprovado" pelo Alexandre em 03/12/2026), fora do caminho do designer-ux:
1. modulo-core (com o PO): docs/produto/03-regras-de-negocio.md, RN-CORE-51 (linha 52), ainda manda "© <ano> Macuxi · Macuxi ERP v<versão>". Novo texto: "© <ano> · Macuxi ERP v<versão>", sem repetir "Macuxi" (RODAPE aprovado, 03/12/2026). O corretor-redundancias atualiza o relatório docs/qualidade/redundancias/2026-11-30-T-0153-*.md, que tinha o "Macuxi 2×" como "Fica".
2. testes: tests/e2e/sino-rodape.mjs (linha 52) ainda exige "© ${ANO} Macuxi · Macuxi ERP…" e vai falhar se rodar.
3. engenheiro-apps: apps/web/src/components/rodape-pagina.tsx (linhas 13 a 23), fallback sem versão, ainda escreve "© {ano} Macuxi · Macuxi ERP"; o comentário da linha 14 está velho (o RodapeLegal aceita versão vazia). O bloco pode virar só <RodapeLegal …/>.
Entram depois do merge do #1371, no Lote 2 da v0.3.46.
