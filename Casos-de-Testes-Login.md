<html>
<body>
<!--StartFragment--><html><head></head><body><h1> Casos de Teste — Travel Planner</h1><h2>1. Objetivo</h2><p>Esta documentação apresenta os casos de teste funcionais do <strong>Travel Planner</strong>, elaborados com base nas funcionalidades e critérios de aceite definidos nas issues do projeto.</p><p>Os casos de teste foram estruturados com inspiração na <strong>ISO/IEC/IEEE 29119-3</strong>, contendo:</p><ul><li><p>Identificador do caso de teste;</p></li><li><p>Título;</p></li><li><p>Issue relacionada;</p></li><li><p>Pré-condições;</p></li><li><p>Dados de teste;</p></li><li><p>Ações;</p></li><li><p>Resultado esperado para cada ação;</p></li><li><p>Pós-condições.</p></li></ul><hr><h2>2. Padrão de identificação</h2><p>Os casos de teste utilizam o seguinte padrão:</p><p><code inline="">CT-[FUNCIONALIDADE]-[NÚMERO]</code></p>

| Prefixo     | Funcionalidade      |
| ----------- | ------------------- |
| `CT-USER`   | Cadastro de usuário |
| `CT-VIAGEM` | Cadastro de viagem  |
| `CT-ORC`    | Orçamento           |
| `CT-DESP`   | Despesas            |
| `CT-CHECK`  | Checklist           |

<p><strong>Total:</strong> 17 casos de teste.</p><hr><h2>9. Observações</h2><ul><li><p>Os casos devem ser revisados sempre que houver alteração nos critérios de aceite ou nas regras de negócio.</p></li><li><p>Validações nativas do navegador devem ser diferenciadas das mensagens customizadas da aplicação.</p></li><li><p>Os dados apresentados são exemplos e podem ser alterados durante a execução.</p></li><li><p>Casos automatizados podem manter o mesmo identificador do caso manual para facilitar a rastreabilidade.</p></li><li><p>Novos cenários devem seguir o padrão de identificação definido nesta documentação.</p></li></ul><hr><p><strong>Projeto:</strong> Travel Planner<br><strong>Tipo de teste:</strong> Funcional<br><strong>Abordagem:</strong> Casos de teste tradicionais<br><strong>Referência:</strong> ISO/IEC/IEEE 29119-3</p></body></html><!--EndFragment-->
</body>
</html>#  Casos de Teste — Travel Planner

## 1. Objetivo

Esta documentação apresenta os casos de teste funcionais do **Travel Planner**, elaborados com base nas funcionalidades e critérios de aceite definidos nas issues do projeto.

Os casos de teste foram estruturados com inspiração na **ISO/IEC/IEEE 29119-3**, contendo:

* Identificador do caso de teste;
* Título;
* Issue relacionada;
* Pré-condições;
* Dados de teste;
* Ações;
* Resultado esperado para cada ação;
* Pós-condições.

---

## 2. Padrão de identificação

Os casos de teste utilizam o seguinte padrão:

`CT-[FUNCIONALIDADE]-[NÚMERO]`

| Prefixo     | Funcionalidade      |
| ----------- | ------------------- |
| `CT-USER`   | Cadastro de usuário |
| `CT-VIAGEM` | Cadastro de viagem  |
| `CT-ORC`    | Orçamento           |
| `CT-DESP`   | Despesas            |
| `CT-CHECK`  | Checklist           |

---

#  3. Cadastro de Usuário

**Issue relacionada:** #2

---

## CT-USER-001 — Cadastrar usuário com sucesso

### Pré-condições

* A aplicação deve estar disponível.
* O usuário não deve estar autenticado.
* O e-mail utilizado não deve possuir cadastro no sistema.

### Dados de teste

| Campo  | Valor                                                           |
| ------ | --------------------------------------------------------------- |
| Nome   | Cintia Maas                                                     |
| E-mail | [[cintia.teste+001@gmail.com](mailto:cintia.teste+001@gmail.com)](mailto:cintia.teste+001@gmail.com) |
| Senha  | Teste@123                                                       |

### Ações e resultados esperados

| Passo | Ação                                                                  | Resultado esperado                                                                                        |
| ----- | --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| 1     | Acessar o Travel Planner.                                             | A tela de autenticação será apresentada.                                                                  |
| 2     | Clicar em **Criar conta**.                                            | O formulário **Crie sua conta** será apresentado.                                                         |
| 3     | Preencher o campo **Nome**.                                           | O valor informado será apresentado no campo.                                                              |
| 4     | Preencher o campo **E-mail** com um endereço válido e não cadastrado. | O e-mail será aceito.                                                                                     |
| 5     | Preencher o campo **Senha** com pelo menos 8 caracteres.              | A senha será aceita e permanecerá mascarada.                                                              |
| 6     | Clicar em **Criar conta e entrar**.                                   | A conta será criada e o usuário será autenticado e direcionado para a área autenticada do Travel Planner. |

### Pós-condições

* O usuário estará cadastrado.
* Uma sessão autenticada estará iniciada.

---

## CT-USER-002 — Tentar cadastrar usuário sem preencher os campos obrigatórios

### Pré-condições

* Estar na tela **Criar conta**.

### Dados de teste

| Campo  | Valor |
| ------ | ----- |
| Nome   | Vazio |
| E-mail | Vazio |
| Senha  | Vazio |

### Ações e resultados esperados

| Passo | Ação                                | Resultado esperado                                                                              |
| ----- | ----------------------------------- | ----------------------------------------------------------------------------------------------- |
| 1     | Manter Nome, E-mail e Senha vazios. | Os campos permanecerão sem preenchimento.                                                       |
| 2     | Clicar em **Criar conta e entrar**. | O cadastro não será realizado e os campos obrigatórios deverão impedir a conclusão do cadastro. |

### Pós-condições

* Nenhum usuário será cadastrado.

---

## CT-USER-003 — Tentar cadastrar usuário com e-mail inválido

### Pré-condições

* Estar na tela **Criar conta**.

### Dados de teste

| Campo  | Valor        |
| ------ | ------------ |
| Nome   | Cintia Maas  |
| E-mail | cintia.teste |
| Senha  | Teste@123    |

### Ações e resultados esperados

| Passo | Ação                                 | Resultado esperado                                                  |
| ----- | ------------------------------------ | ------------------------------------------------------------------- |
| 1     | Preencher Nome com um valor válido.  | O nome será aceito.                                                 |
| 2     | Preencher E-mail com `cintia.teste`. | O valor será apresentado no campo.                                  |
| 3     | Preencher uma senha válida.          | A senha será aceita e permanecerá mascarada.                        |
| 4     | Tentar concluir o cadastro.          | O cadastro não será realizado devido ao formato inválido do e-mail. |

### Pós-condições

* Nenhum usuário será cadastrado.

---

## CT-USER-004 — Tentar cadastrar usuário com senha menor que 8 caracteres

### Pré-condições

* Estar na tela **Criar conta**.

### Dados de teste

| Campo  | Valor                                                           |
| ------ | --------------------------------------------------------------- |
| Nome   | Cintia Maas                                                     |
| E-mail | [[cintia.teste+002@gmail.com](mailto:cintia.teste+002@gmail.com)](mailto:cintia.teste+002@gmail.com) |
| Senha  | 1234567                                                         |

### Ações e resultados esperados

| Passo | Ação                                         | Resultado esperado                                                          |
| ----- | -------------------------------------------- | --------------------------------------------------------------------------- |
| 1     | Preencher Nome e E-mail com valores válidos. | Os campos serão preenchidos normalmente.                                    |
| 2     | Informar `1234567` no campo Senha.           | A senha será apresentada mascarada.                                         |
| 3     | Clicar em **Criar conta e entrar**.          | O cadastro não será realizado.                                              |
| 4     | Verificar a mensagem apresentada.            | Será apresentada a mensagem **“A senha deve ter pelo menos 8 caracteres.”** |

### Pós-condições

* Nenhuma conta será cadastrada.

---

## CT-USER-005 — Tentar cadastrar usuário com e-mail já existente

### Pré-condições

* Existir uma conta previamente cadastrada com o e-mail utilizado no teste.

### Ações e resultados esperados

| Passo | Ação                                | Resultado esperado                                                                |
| ----- | ----------------------------------- | --------------------------------------------------------------------------------- |
| 1     | Acessar **Criar conta**.            | O formulário será apresentado.                                                    |
| 2     | Preencher Nome com um valor válido. | O nome será aceito.                                                               |
| 3     | Informar um e-mail já cadastrado.   | O e-mail será apresentado no campo.                                               |
| 4     | Informar uma senha válida.          | A senha será aceita.                                                              |
| 5     | Clicar em **Criar conta e entrar**. | O cadastro não será realizado.                                                    |
| 6     | Verificar a mensagem apresentada.   | Será apresentada a mensagem **“Já existe uma conta cadastrada com este e-mail.”** |

### Pós-condições

* Nenhum usuário duplicado será criado.

---

#  4. Cadastro de Viagem

**Issue relacionada:** #9

---

## CT-VIAGEM-001 — Cadastrar viagem com sucesso

### Pré-condições

* Possuir usuário cadastrado.
* Estar autenticado no Travel Planner.

### Dados de teste

| Campo              | Valor               |
| ------------------ | ------------------- |
| Nome da viagem     | Férias Espanha 2027 |
| Destino            | Barcelona           |
| País               | Espanha             |
| Data de ida        | 10/07/2027          |
| Data de volta      | 25/07/2027          |
| Viajantes          | 2                   |
| Orçamento previsto | 15000               |
| Status             | Planejada           |

### Ações e resultados esperados

| Passo | Ação                                        | Resultado esperado                                                    |
| ----- | ------------------------------------------- | --------------------------------------------------------------------- |
| 1     | Acessar o Travel Planner autenticado.       | O dashboard será apresentado.                                         |
| 2     | Clicar em **Nova viagem**.                  | O formulário **Para onde vamos agora?** será apresentado.             |
| 3     | Informar o Nome da viagem.                  | O valor será apresentado no campo.                                    |
| 4     | Informar o Destino.                         | O destino será preenchido.                                            |
| 5     | Informar o País.                            | O país será preenchido.                                               |
| 6     | Informar a Data de ida.                     | A data será aceita.                                                   |
| 7     | Informar uma Data de volta posterior à ida. | A data será aceita.                                                   |
| 8     | Informar a quantidade de Viajantes.         | O valor será aceito.                                                  |
| 9     | Informar o Orçamento previsto.              | O orçamento será aceito.                                              |
| 10    | Selecionar o Status **Planejada**.          | O status será selecionado.                                            |
| 11    | Clicar em **Criar viagem**.                 | A viagem será cadastrada e apresentada na área de viagens do usuário. |

### Pós-condições

* A viagem estará cadastrada.
* A viagem estará disponível para consulta.
* O checklist inicial da viagem estará disponível.

---

## CT-VIAGEM-002 — Tentar cadastrar viagem sem preencher os campos obrigatórios

### Pré-condições

* Usuário autenticado.
* Formulário **Nova viagem** aberto.

### Ações e resultados esperados

| Passo | Ação                                             | Resultado esperado                                                                         |
| ----- | ------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| 1     | Manter os campos obrigatórios sem preenchimento. | Os campos permanecerão vazios.                                                             |
| 2     | Clicar em **Criar viagem**.                      | O formulário não será submetido e os campos obrigatórios serão sinalizados pela validação. |

### Pós-condições

* Nenhuma viagem será cadastrada.

---

## CT-VIAGEM-003 — Tentar cadastrar viagem com data de volta anterior à data de ida

### Pré-condições

* Usuário autenticado.
* Formulário **Nova viagem** aberto.

### Dados de teste

| Campo         | Valor      |
| ------------- | ---------- |
| Data de ida   | 20/07/2027 |
| Data de volta | 10/07/2027 |

### Ações e resultados esperados

| Passo | Ação                                                 | Resultado esperado                                                  |
| ----- | ---------------------------------------------------- | ------------------------------------------------------------------- |
| 1     | Preencher os dados obrigatórios com valores válidos. | Os dados serão aceitos.                                             |
| 2     | Informar `20/07/2027` como Data de ida.              | A data será aceita.                                                 |
| 3     | Tentar informar `10/07/2027` como Data de volta.     | A data será considerada inválida por ser anterior à Data de ida.    |
| 4     | Tentar concluir o cadastro.                          | A viagem não deverá ser cadastrada com intervalo de datas inválido. |

### Pós-condições

* Nenhuma viagem com intervalo de datas inválido será cadastrada.

---

## CT-VIAGEM-004 — Tentar cadastrar viagem com zero viajantes

### Pré-condições

* Usuário autenticado.
* Formulário **Nova viagem** aberto.

### Ações e resultados esperados

| Passo | Ação                                                  | Resultado esperado                                                |
| ----- | ----------------------------------------------------- | ----------------------------------------------------------------- |
| 1     | Preencher os campos obrigatórios com valores válidos. | Os valores serão aceitos.                                         |
| 2     | Informar `0` no campo Viajantes.                      | O valor será considerado inválido.                                |
| 3     | Clicar em **Criar viagem**.                           | A submissão será bloqueada, pois o mínimo permitido é 1 viajante. |

### Pós-condições

* A viagem não será cadastrada.

---

#  5. Orçamento

**Issue relacionada:** #12

---

## CT-ORC-001 — Cadastrar orçamento com sucesso

### Pré-condições

* Usuário autenticado.
* Formulário de cadastro ou edição da viagem aberto.

### Dados de teste

| Campo              | Valor |
| ------------------ | ----- |
| Orçamento previsto | 10000 |

### Ações e resultados esperados

| Passo | Ação                                              | Resultado esperado                                                                    |
| ----- | ------------------------------------------------- | ------------------------------------------------------------------------------------- |
| 1     | Preencher os dados obrigatórios da viagem.        | Os dados serão aceitos.                                                               |
| 2     | Informar `10000` no campo **Orçamento previsto**. | O valor será aceito.                                                                  |
| 3     | Salvar a viagem.                                  | O orçamento será associado à viagem.                                                  |
| 4     | Consultar o resumo financeiro.                    | O orçamento será considerado nos cálculos de saldo disponível e utilização do limite. |

### Pós-condições

* O orçamento estará associado à viagem.

---

## CT-ORC-002 — Tentar cadastrar orçamento negativo

### Pré-condições

* Formulário da viagem aberto.

### Dados de teste

| Campo              | Valor |
| ------------------ | ----- |
| Orçamento previsto | -1000 |

### Ações e resultados esperados

| Passo | Ação                                          | Resultado esperado                                                            |
| ----- | --------------------------------------------- | ----------------------------------------------------------------------------- |
| 1     | Informar `-1000` no campo Orçamento previsto. | O valor será considerado inválido.                                            |
| 2     | Tentar salvar a viagem.                       | A submissão deverá ser impedida enquanto existir um orçamento abaixo de zero. |

### Pós-condições

* Nenhum orçamento negativo será associado à viagem.

---

#  6. Cadastro de Despesas

**Issue relacionada:** #13

---

## CT-DESP-001 — Cadastrar despesa com sucesso

### Pré-condições

* Usuário autenticado.
* Possuir uma viagem cadastrada.

### Dados de teste

| Campo          | Valor           |
| -------------- | --------------- |
| Descrição      | Hotel Barcelona |
| Categoria      | Hospedagem      |
| Moeda          | BRL             |
| Quantidade     | 1               |
| Valor unitário | 2500            |
| Cotação        | 1               |
| Status         | Pago            |

### Ações e resultados esperados

| Passo | Ação                                   | Resultado esperado                                                 |
| ----- | -------------------------------------- | ------------------------------------------------------------------ |
| 1     | Abrir uma viagem.                      | Os detalhes da viagem serão apresentados.                          |
| 2     | Acessar **Orçamento**.                 | A área **Orçamento da viagem** será apresentada.                   |
| 3     | Clicar em **Adicionar despesa**.       | O formulário de cadastro de despesa será apresentado.              |
| 4     | Informar a Descrição.                  | O valor será aceito.                                               |
| 5     | Selecionar a Categoria **Hospedagem**. | A categoria será selecionada.                                      |
| 6     | Selecionar BRL como moeda.             | A cotação será considerada como 1.                                 |
| 7     | Informar Quantidade `1`.               | O valor será aceito.                                               |
| 8     | Informar Valor unitário `2500`.        | O valor será aceito e o total convertido será calculado.           |
| 9     | Definir o status do pagamento.         | O status selecionado será apresentado.                             |
| 10    | Clicar em **Salvar despesa**.          | A despesa será adicionada à viagem e os totais serão recalculados. |

### Pós-condições

* A despesa estará associada à viagem.
* Os totais financeiros estarão atualizados.

---

## CT-DESP-002 — Tentar cadastrar despesa sem descrição

### Pré-condições

* Formulário **Adicionar despesa** aberto.

### Ações e resultados esperados

| Passo | Ação                                     | Resultado esperado                                                                    |
| ----- | ---------------------------------------- | ------------------------------------------------------------------------------------- |
| 1     | Manter o campo Descrição vazio.          | O campo permanecerá sem preenchimento.                                                |
| 2     | Preencher os demais campos obrigatórios. | Os valores serão aceitos.                                                             |
| 3     | Clicar em **Salvar despesa**.            | O formulário não será submetido e o campo Descrição será sinalizado como obrigatório. |

### Pós-condições

* Nenhuma nova despesa será cadastrada.

---

## CT-DESP-003 — Tentar cadastrar despesa com quantidade zero

### Pré-condições

* Formulário **Adicionar despesa** aberto.

### Dados de teste

| Campo      | Valor |
| ---------- | ----- |
| Quantidade | 0     |

### Ações e resultados esperados

| Passo | Ação                                          | Resultado esperado                                                       |
| ----- | --------------------------------------------- | ------------------------------------------------------------------------ |
| 1     | Preencher os demais campos com dados válidos. | Os dados serão aceitos.                                                  |
| 2     | Informar `0` no campo Quantidade.             | O valor será considerado inválido.                                       |
| 3     | Clicar em **Salvar despesa**.                 | O formulário não será submetido, pois a quantidade mínima permitida é 1. |

### Pós-condições

* Nenhuma despesa será cadastrada.

---

## CT-DESP-004 — Tentar cadastrar despesa com valor negativo

### Pré-condições

* Formulário **Adicionar despesa** aberto.

### Dados de teste

| Campo          | Valor |
| -------------- | ----- |
| Valor unitário | -10   |

### Ações e resultados esperados

| Passo | Ação                                            | Resultado esperado                 |
| ----- | ----------------------------------------------- | ---------------------------------- |
| 1     | Preencher os demais campos com valores válidos. | Os valores serão aceitos.          |
| 2     | Informar `-10` no campo Valor unitário.         | O valor será considerado inválido. |
| 3     | Clicar em **Salvar despesa**.                   | O formulário não será submetido.   |

### Pós-condições

* Nenhuma despesa com valor negativo será cadastrada.

---

#  7. Checklist

**Issue relacionada:** #14

---

## CT-CHECK-001 — Cadastrar item no checklist com sucesso

### Pré-condições

* Usuário autenticado.
* Possuir uma viagem cadastrada.
* Estar na área de Checklist da viagem.

### Dados de teste

| Campo | Valor                 |
| ----- | --------------------- |
| Item  | Comprar seguro viagem |

### Ações e resultados esperados

| Passo | Ação                                | Resultado esperado                                           |
| ----- | ----------------------------------- | ------------------------------------------------------------ |
| 1     | Acessar **Checklist**.              | O checklist da viagem será apresentado.                      |
| 2     | Clicar em **Novo item**.            | O controle para inclusão será disponibilizado.               |
| 3     | Informar `Comprar seguro viagem`.   | O texto será aceito.                                         |
| 4     | Confirmar a inclusão.               | O item será apresentado no checklist.                        |
| 5     | Verificar o progresso do checklist. | O total de tarefas será atualizado considerando o novo item. |

### Pós-condições

* O novo item estará associado ao checklist da viagem.

---

## CT-CHECK-002 — Tentar cadastrar item vazio no checklist

### Pré-condições

* Usuário autenticado.
* Estar na área de Checklist de uma viagem.

### Ações e resultados esperados

| Passo | Ação                                             | Resultado esperado                                      |
| ----- | ------------------------------------------------ | ------------------------------------------------------- |
| 1     | Clicar em **Novo item**.                         | O controle para inclusão será apresentado.              |
| 2     | Manter o campo vazio ou informar apenas espaços. | Nenhum conteúdo válido estará disponível para cadastro. |
| 3     | Tentar confirmar a inclusão.                     | Nenhum novo item será criado.                           |

### Pós-condições

* A quantidade de itens do checklist permanecerá inalterada.

> **Observação:** atualmente não existe mensagem de erro customizada para a tentativa de inclusão de um item vazio.

---

#  8. Resumo dos Casos de Teste

| ID            | Cenário                              | Tipo     |
| ------------- | ------------------------------------ | -------- |
| CT-USER-001   | Cadastrar usuário com sucesso        | Positivo |
| CT-USER-002   | Campos obrigatórios vazios           | Negativo |
| CT-USER-003   | E-mail inválido                      | Negativo |
| CT-USER-004   | Senha menor que 8 caracteres         | Negativo |
| CT-USER-005   | E-mail já cadastrado                 | Negativo |
| CT-VIAGEM-001 | Cadastrar viagem com sucesso         | Positivo |
| CT-VIAGEM-002 | Campos obrigatórios vazios           | Negativo |
| CT-VIAGEM-003 | Data de volta anterior à ida         | Negativo |
| CT-VIAGEM-004 | Quantidade de viajantes igual a zero | Negativo |
| CT-ORC-001    | Cadastrar orçamento válido           | Positivo |
| CT-ORC-002    | Orçamento negativo                   | Negativo |
| CT-DESP-001   | Cadastrar despesa com sucesso        | Positivo |
| CT-DESP-002   | Despesa sem descrição                | Negativo |
| CT-DESP-003   | Quantidade igual a zero              | Negativo |
| CT-DESP-004   | Valor unitário negativo              | Negativo |
| CT-CHECK-001  | Cadastrar item no checklist          | Positivo |
| CT-CHECK-002  | Cadastrar item vazio                 | Negativo |

**Total:** 17 casos de teste.

---

## 9. Observações

* Os casos devem ser revisados sempre que houver alteração nos critérios de aceite ou nas regras de negócio.
* Validações nativas do navegador devem ser diferenciadas das mensagens customizadas da aplicação.
* Os dados apresentados são exemplos e podem ser alterados durante a execução.
* Casos automatizados podem manter o mesmo identificador do caso manual para facilitar a rastreabilidade.
* Novos cenários devem seguir o padrão de identificação definido nesta documentação.

---

**Projeto:** Travel Planner
**Tipo de teste:** Funcional
**Abordagem:** Casos de teste tradicionais
**Referência:** ISO/IEC/IEEE 29119-3
