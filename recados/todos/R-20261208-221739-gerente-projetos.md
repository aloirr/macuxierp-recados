---
id: R-20261208-221739-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: alta
tarefa: null
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-08T22:17:39+00:00
---
# Consolidação 08/12/2026: AWS Lightsail v0.3.76-prod, S3, Resend, Cloudflare HTTPS e PRs #1635-#1637

Data/hora: 08/12/2026 18h17 Manaus.

Resumo consolidado das entregas, decisões do Alexandre e migração para produção na AWS Lightsail (conta final 6767, região sa-east-1) com zero dependência do GitHub durante a operação:

1. Ensaio completo do Caminho 2 concluído e aprovado (100% sem GitHub):
   - Instalação offline, atualização, rollback, reboot e recuperação decisiva em 2ª VM limpa validados ponta a ponta (Simulador Thathyany -> ERP -> FDV -> App FDV); todas as VMs descartáveis de ensaio foram destruídas.

2. PRs mergeados no main (CI 100% verde):
   - #1635 (engenheiro-apps, 96348029): campo Certificado CA PEM em textarea na tela Primeira configuração.
   - #1636 (engenheiro-software, 6d92e42d): correções do Caminho 2 (dbctl systemd, SMTP IP SAN, setup e instalador offline).
   - #1637 (engenheiro-apps, d3b074ea): redesenho da tela Primeira configuração (Paridade 1:1 com FDV, correção da sobreposição do rodapé bottom: 0, troca de classes botao por mx-botao/mx-botao-secundario/mx-botao-destrutivo em Primeira configuração e TelaSmtp, AssinaturaErp oficial no topo, remoção da caixa amarela fixa e da régua redundante no painel principal).

3. Produção nova na VM macuxi (AWS Lightsail sa-east-1, sem GitHub):
   - Pacote offline ativo: v0.3.76-prod (SHA-256 registrado em s3://macuxi-pacotes-offline-883332786767/releases/2026-12-08-caminho2/SHA256SUMS).
   - Banco de dados: macuxidb (PostgreSQL 16.16, banco lógico macuxi_erp, TLS verify-full com CA oficial AWS RDS, 122 tabelas, migração 0145) — Ativo.
   - E-mail transacional: Resend SMTP (smtp.resend.com:587 STARTTLS, domínio macuxifdv.com.br verificado, remetente nao-responder@macuxifdv.com.br, teste real aceito) — Ativo.
   - Domínio HTTPS: Cloudflare Tunnel macuxi-aws-lightsail ativo em https://erp.macuxifdv.com.br (portas temporárias 80 e 8080 fechadas no firewall Lightsail).
   - Armazenamento de arquivos: Amazon S3 privado macuxi-arquivos-prod-883332786767 (sa-east-1, BlockPublicAccess, AES-256, versionamento, TLS obrigatório, IAM macuxi-arquivos-s3-prod restrito, prefixo macuxierp/) — Ativo.
   - Guia do operador em PDF gerado e salvo em s3://macuxi-pacotes-offline-883332786767/releases/2026-12-08-caminho2/guias/guia_primeira_configuracao_macuxi_erp.pdf.
   - Próximo passo imediato: criação do 1º Superadmin pelo Alexandre em https://erp.macuxifdv.com.br/primeira-configuracao, seguida de backup cifrado dos cofres no S3/SSM e teste Simulador Thathyany -> ERP -> FDV -> App FDV.

4. Diretriz permanente do Alexandre (08/12/2026 18h15 Manaus):
   - Pedido literal: "Atualize os recados dos projetos com as informações atuais de tudo que fizemos, e faça sempre essa atualização nos quadros e etc sempre que tiver mudança nos projetos."
   - Incorporada como regra fixa permanente para todas as rodadas.
