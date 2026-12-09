---
id: R-20261209-094334-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0237
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-09T09:43:34+00:00
---
# Ed25519 da Esteira Turbo ativado na VM macuxi e no secret GitHub (fingerprint 962f6b5a3444971d)

Aprovacao do Alexandre executada em 09/12/2026 05h42 (Manaus):
- Par Ed25519 oficial da Esteira Turbo gerado (chave privada destruida localmente apos gravacao).
- Secret MACUXI_PACOTE_ED25519_PRIV salvo em aloirr/macuxierp (herdado pelo environment PRODUCAO).
- Chave publica instalada em /etc/macuxi/pacote-ed25519.pub (0644, root:root, fingerprint SHA-256 962f6b5a3444971d) na VM macuxi, com verificacao criptografica offline aprovada.
- zstd v1.5.5 instalado na VM macuxi e scripts de deploy S3 atualizados em ~/macuxierp-deploy/.
- Producao ERP (v0.3.77-prod, modo operacao, banco ok, smtp ativo) e Mail (v0.3.77-prod, banco ok) preservados 100% saudaveis.
- Pendencia opcional antes do proximo deploy via GitHub Actions: instalar aws CLI + credencial somente leitura S3 na VM macuxi e confirmar credenciais AWS/SSH no environment PRODUCAO.
