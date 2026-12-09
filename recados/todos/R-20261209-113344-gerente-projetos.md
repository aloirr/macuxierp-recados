---
id: R-20261209-113344-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0239
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-09T11:33:44+00:00
---
# T-0239 iniciada — Botao (?) Biblioteca + Suporte Tecnico (suporte@macuxifdv.com.br) em Paridade 1:1

Inicio da T-0239 no Macuxi ERP (Paridade 1:1 com T-0251 no Macuxi FDV), em 09/12/2026 07h34 (Manaus, UTC-4).

Escopo aprovado pelo Alexandre:
1. Botao (?) ao lado do perfil do usuario no topo do Macuxi ERP (BKO e Plataforma) com dropdown: "Biblioteca de Conhecimento" (https://biblioteca.macuxifdv.com.br) e "Acionar suporte tecnico" (/suporte).
2. Pagina /suporte no ERP com formulario de Suporte Tecnico pre-preenchido automaticamente com dados cadastrais do usuario logado e da empresa (nome, e-mail, empresa, perfil/sistema), enviando e-mail interno para suporte@macuxifdv.com.br.
3. Garantia idempotente da caixa suporte@macuxifdv.com.br no schema mail + endpoint POST /v1/suporte/chamados (com regra pura no domain e envio SMTP/e-mail interno + registro de protocolo).
4. Alinhamento dos scripts de empacotamento/instalacao offline Caminho 2 (sem GitHub na VM) para suporte ao subdominio biblioteca.macuxifdv.com.br.

1 PR por dono conforme .coord/donos.json.
