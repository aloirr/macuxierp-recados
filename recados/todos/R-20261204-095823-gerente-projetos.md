---
id: R-20261204-095823-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: alta
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-04T09:58:23+00:00
---
# Decisão do Alexandre (04/12/2026 05h57): API REST completa do Macuxi ERP + nova tela Plataforma > Integração

Decisão do Alexandre (chat de 04/12/2026 às 05h57, horário de Manaus), texto literal:

> Decisão de produto e arquitetura — API REST completa do Macuxi ERP + nova modelagem da tela Plataforma > Integração:
>
> 1. O Macuxi ERP passa a ser uma API REST completa e o centro das integrações
> - O ERP é o servidor central (fonte da verdade) e gera as Chaves de API para qualquer software que vá se conectar a ele (ERP legado do cliente, Simulador, Macuxi FDV, e-commerce, WMS, BI).
> - A Chave de API apenas autentica o software; quem define o que ele pode enviar ou consultar são os endpoints e permissões (escopos) habilitados para aquela chave.
>
> 2. Especificação da API REST de fato (/v1/...) autenticada por Chave de API
> - Expor endpoints REST padronizados por recurso, com a mesma autenticação de máquina (Authorization: Bearer <chave>, X-Macuxi-Conector-Id e escopo por chave), mantendo todas as regras de tenant/RLS, licença do módulo, idempotência, dinheiro em centavos, datas UTC e LGPD:
>   - Recursos de cadastros: filiais, vendedores, catalogo, formas-pagamento, prazos-pagamento, produtos, precos, estoque, clientes e enderecos;
>   - Recursos operacionais: pedidos (receber pedido de fora, listar, consultar status/retorno/faturamento), pre-cadastros, titulos e notas fiscais;
>   - Operações REST por recurso:
>     - GET /v1/<recurso> (listagem paginada com filtro e sincronização delta por cursor / alterado_desde);
>     - GET /v1/<recurso>/:id (consulta individual por id ou external_id);
>     - POST /v1/<recurso> e PUT/PATCH /v1/<recurso>/:id (criação/atualização unitária síncrona 200/201, idempotente);
>     - DELETE /v1/<recurso>/:id (inativação lógica via deleted_at, nunca exclusão física).
>   - Operações em lote (batch) preservadas no padrão REST (ex.: POST /v1/<recurso>/lotes + GET /v1/lotes/:id + GET /v1/cursores/:entidade) para cargas de alto volume (até 5.000 registros), sem perder desempenho nem a trava de segurança de carga completa.
>   - Webhooks (assinados com HMAC, retentativa com backoff e fila em outbox) para notificar softwares integrados (como o Macuxi FDV) quando houver alteração de cadastro, preço, estoque, status de pedido ou nota autorizada.
>   - Especificação OpenAPI 3.1 gerada a partir dos contratos Zod (packages/platform-sdk) como documentação oficial da API REST.
>
> 3. Remodelagem da tela Plataforma > Integração e do modal Nova integração
> - Remover o conceito e o campo "Sentido" ("Sistema do cliente → ERP" e "ERP → Macuxi FDV").
> - Eliminar a redundância entre o título do cartão e o campo "Nome".
> - No modal "Nova integração" (Chave de API do ERP), o operador informa apenas:
>   - Nome do software (obrigatório, com exemplos reais como "Macuxi FDV", "WinThor", "Simulador", nunca texto com seta/direção);
>   - Código identificador;
>   - Endpoints / Entidades e permissões (Ler / Escrever / Lote / Webhook) liberados para aquela chave.
> - A chave é gerada pelo próprio ERP (mostrada uma única vez na criação, rotacionável e revogável).
> - No cartão da listagem: o título do cartão passa a ser o Nome do software (sem repetir o campo "Nome" dentro da ficha), acompanhado de Código, Último contato, Chave mascarada, status e barra única de ações no rodapé do bloco (Endpoints/Entidades, Editar, Testar conexão, Trocar chave e Revogar à direita).
>
> 4. Transição segura (sem quebrar produção)
> - Manter compatibilidade com /v1/entrada durante a transição (expand → migrate → contract).
> - Manter a integração legada de saída para o Hub do FDV funcionando sem quebra enquanto o FDV ainda não tiver migrado para consumir a API REST do ERP; enquanto existir conexão legada ativa numa empresa, ela deve ficar claramente separada/rotulada como "Conexão legada (Hub FDV)" (sem usar "Sentido" nem duplicar nome), pronta para ser desligada empresa a empresa após a virada.
>
> Entregáveis esperados antes de codar:
> 1. Especificação de produto (RF/RN) e ADR completa do engenheiro-software definindo o contrato oficial da API REST (/v1/...), escopos por chave, paginação/cursor delta, lotes, webhooks e OpenAPI 3.1 (essa ADR será a referência oficial para os times do Macuxi FDV e do Simulador).
> 2. Plano de entrega em fases (expand → migrate → contract) sem parada em produção.
> 3. Simulação visual da tela Plataforma > Integração, do modal Nova integração e da janela de Endpoints/Permissões em 1366 px, 1920 px e mobile, seguindo as regras 11 (MENOS É MAIS) e 12 (Botões embaixo e juntos), validada por designer-ux, design-de-marca e corretor-redundancias para minha aprovação.

Ação imediata da gerência:
- Nenhum código iniciado antes da aprovação do Alexandre.
- Em produção agora: (1) Especificação RF/RN + ADR 0027 + Plano expand→migrate→contract; (2) Simulação visual HTML + prints reais 1366 px, 1920 px e 390 px, validada por designer-ux, design-de-marca e corretor-redundancias.
