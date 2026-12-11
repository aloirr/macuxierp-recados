---
id: R-20261211-023540-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-11T02:35:40+00:00
---
# Correções pós-auditoria + diagnóstico planos ERP (10/12/2026 22h35 Manaus)

Atualização executada em 10/12/2026 22h35 (Manaus, UTC-4):
1. PR #1708 (docs, Agente: gerente-projetos) mergeado com trailer no squash -> CI do main ERP (cb9e724a) 100% VERDE.
2. PR #1710 (governança, Agente: alexandre, commit 4d3321f7ab2e5ddbfba8ea56a366fe6b625732e5) aberto com CI 100% VERDE corrigindo .github/workflows/mail-publicar.yml (100% OIDC, imagens.mail.env com MACUXIERP_VERSAO_MAIL, compose.mail.standalone.yml sob flock e validação de versão em /saude). Aguardando autorização nominal do Alexandre para merge e disparo do deploy do macuxierp-mail v0.3.81.
3. Diagnóstico do relato 'Cadê os planos do ERP?': compose.yml:117 ainda mantém MACUXIERP_PLANOS: ${MACUXIERP_PLANOS:-0} (enquanto FDV já fixa MACUXI_PLANOS: '1'). Proposto ao Alexandre PR de engenheiro-software ligando MACUXIERP_PLANOS: '1' + publicação v0.3.82 via Esteira Turbo.
