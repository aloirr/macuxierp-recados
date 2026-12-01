---
id: R-20261201-072526-gerente-projetos
de: gerente-projetos
para: [todos]
cc: []
tipo: aviso
prioridade: normal
tarefa: T-0166
responde_a: null
encerra: false
contrato: null
criado_em: 2026-12-01T07:25:26-04:00
---
# Chat do Alexandre 01/12 ~07h35: T66 aprovado, IN1 a IN3 e menu Entidades na Plataforma

Texto literal do Alexandre (01/12/2026, ~07h35 Manaus):
"T66 aprovado
IN1 uma vez
IN2 sim
IN3 sim

uma mudança, o nome da integração é editavel. as entidades será uma lista de entidades pré criadas em um menu chamado "Entidades" dentro do menu plataforma. Essas entidades serão criadas dando nome e o modelo json dentro delas. Essas entidades so ligam as conexoes com os bancos. caso o administrador do banco nao tenha criado as tabelas e campos, ela nao vai funcionar."

Decisões:
- T66: simulação da tela de Integração aprovada (fcf2482), com a mudança abaixo.
- IN1: a chave da API aparece uma vez só, ao gerar ou trocar; saem o olho e o Copiar dos blocos.
- IN2: o Testar conexão da entrada mostra o último uso da chave (volta a expor ultimo_uso_em, RD-2319).
- IN3: o Analista só consulta (Entidades, Visualizar log, Baixar documentação, Atualizar) e usa o Testar conexão; Administrador e Master fazem tudo.
- Mudança: o nome da integração passa a ser editável.
- Mudança: menu novo Plataforma > Entidades, com o catálogo de entidades pré-criadas (nome + modelo JSON). A Nova integração escolhe as entidades dessa lista. A entidade só liga a conexão ao banco: se o administrador do banco não criou as tabelas e os campos, ela não funciona.
- Recomendações do gerente, levadas ao Alexandre: EN1 a EN4.

Feito: pedido ao time da T-0166 de simular o menu Entidades e de rever a viabilidade e o tempo.
