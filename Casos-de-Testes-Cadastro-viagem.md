<html>
<body>
<!--StartFragment--><h1 data-pm-slice="1 1 []"><span>Caso de Teste — Validação de campos inválidos no cadastro de viagem</span></h1><h2><span>Identificação</span></h2>

|Campo                  | Informação                                                              |
|---------------------- | ------------------------------------------------------------------------|
|ID                     | CT-VIAGEM-NEG-001                                                       |
|Título                 | Validar mensagens para campos vazios ou inválidos no cadastro de viagem |
|Funcionalidade         | Cadastro de viagem                                                      |
|Tipo de teste          | Funcional / Negativo                                                    |
|Prioridade             | Média                                                                   |
|Severidade relacionada | Média                                                                   |
|Defeito relacionado    | DEF-001 — Issue #31                                                     |
|Ambiente               | Produção                                                                |

<h2><span>Resultado Esperado Geral</span></h2><p><span>O cadastro da viagem não deve ser realizado enquanto existirem campos obrigatórios vazios ou informações inválidas. O sistema deve apresentar mensagens de validação claras, indicando ao usuário quais campos precisam ser preenchidos ou corrigidos.</span></p><h2><span>Pós-condições</span></h2><ul data-spread="false"><li><p><span>Nenhuma viagem deve ser cadastrada com dados obrigatórios ausentes ou inválidos.</span></p></li><li><p><span>O usuário deve permanecer no formulário para corrigir os dados informados.</span></p></li></ul><h2><span>Rastreabilidade</span></h2><ul data-spread="false"><li><p><strong><span>Defeito:</span></strong><span> DEF-001</span></p></li><li><p><strong><span>GitHub Issue:</span></strong><span> #31 — </span><code dir="ltr"><span>[BUG - Automação] - Não apresenta mensagem de validação para os campo inválidos no cadastro de viagem</span></code></p></li><li><p><strong><span>Status atual do defeito:</span></strong><span> Novo</span></p></li></ul><h2><span>Observação</span></h2><p><span>Este caso de teste deve ser utilizado também como teste de regressão após a correção do defeito DEF-001.</span></p><!--EndFragment-->
</body>
</html>