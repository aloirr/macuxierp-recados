---
id: R-20261201-072818-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0166
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-01T07:28:18-04:00
---
# Chat do Alexandre 01/12 ~07h40: EN1 a EN4 sim; entidade nunca trocada em produção

Texto literal do Alexandre (01/12/2026, ~07h40 Manaus): "EN1 sim / EN2 sim / EN3 sim / EN4 sim [...] uma entidade nunca pode ser trocada em produção. caso eu queira por exemplo adicionar um campo novo na entidade, devo criar uma nova entidade com aquele campo e reapontar nas integrações. critique essa minha decisao e veja se éa correta ou se nao tem problema editar entidades em produção"

Decisões:
- EN1: os 11 cadastros de hoje entram pré-criados e não se apagam.
- EN2: só Master e Administrador criam e editam entidades.
- EN3: mudar o JSON cria versão nova, e a integração ligada fica na versão dela.
- EN4: o Testar conexão confere tabelas e campos e mostra o que falta.
- Princípio do Alexandre: entidade em uso em produção nunca é alterada. A crítica do gerente foi levada a ele (EI1 a EI4) e a forma final depende da resposta.

Feito: aprovações repassadas à sessão da T-0166.
