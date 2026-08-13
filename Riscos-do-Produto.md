# Análise de Riscos de Produto — Cadastro de Usuário

## 1. Objetivo

Identificar e classificar os principais **riscos de produto** relacionados à funcionalidade de cadastro de usuários do **Travel Planner**, considerando tanto os requisitos da User Story quanto funcionalidades diretamente relacionadas ao fluxo.

A análise tem como finalidade apoiar a priorização dos testes, concentrando maior esforço nos cenários em que uma falha apresenta maior probabilidade ou impacto para o usuário e para o produto.

**User Story relacionada:** Issue #2 — Automatizar cadastro de usuário

---

## 2. Critérios de Classificação

### 2.1 Impacto

O impacto representa a consequência caso o risco se concretize.

| Classificação | Descrição                                                                                               |
| -----------   | --------------------------------------------------------------------------------------------------------|
| **Alto**      | Pode impedir o acesso ao produto, comprometer dados, segurança ou uma funcionalidade essencial.         |
| **Médio**     | Prejudica a experiência ou parte do fluxo, mas existe possibilidade de continuar utilizando o produto.  |
| **Baixo**     | Causa impacto limitado, geralmente relacionado à experiência ou clareza das informações.                |


**Alto**

Pode impedir o acesso ao produto, comprometer dados, segurança ou uma funcionalidade essencial.

**Médio**

Prejudica a experiência ou parte do fluxo, mas existe possibilidade de continuar utilizando o produto.

**Baixo**

Causa impacto limitado, geralmente relacionado à experiência ou clareza das informações.

### Fatores considerados para o Impacto

- **Importância para o usuário: Alta** — O cadastro é necessário para que um novo usuário tenha acesso às funcionalidades do Travel Planner.
- **Retorno financeiro para a empresa: Médio** — Falhas no cadastro podem impedir a entrada de novos usuários e reduzir a utilização do produto.
- **Impacto de um problema público: Alto** — Indisponibilidade, falhas de segurança ou problemas relacionados às contas podem afetar a confiança no produto.

---

### 2.2 Probabilidade

A probabilidade representa a possibilidade de o problema ocorrer.

**Alta**

Existem diversas condições, entradas ou integrações capazes de provocar a falha.

**Média**

O problema depende de determinadas combinações de dados ou condições específicas.

**Baixa**

O problema exige uma condição incomum ou um cenário menos frequente.

### Fatores considerados para a Probabilidade

- **Complexidade: Média** — O fluxo envolve validação de dados, criação do usuário, armazenamento da senha e autenticação.
- **Quantidade de dependências: Média** — O cadastro envolve interface, API, regras de validação, banco de dados e autenticação.
- **Histórico de falhas correlacionadas: Baixo/Não identificado** — Não há evidências suficientes de falhas anteriores para elevar a probabilidade com base neste critério.

---

## 3. Riscos Identificados

### RISK-001 — Usuário válido não consegue criar uma conta

**Descrição do Risco**

Existe o risco de que **um usuário válido não consiga criar sua conta**, ao preencher corretamente todos os dados obrigatórios e submeter o cadastro, resultando em **impossibilidade de acessar e utilizar o Travel Planner**.

**Probabilidade:** Alta

**Impacto:** Alto

**Racional da Classificação:**  
O cadastro é a porta de entrada para novos usuários. Uma falha no fluxo principal impede completamente que um novo usuário utilize o produto.

**Correlação:**  
User Story #2 — Cadastro de usuário.

---

### RISK-002 — Cadastro duplicado utilizando o mesmo e-mail

**Descrição do Risco**

Existe o risco de que **duas contas sejam cadastradas utilizando o mesmo endereço de e-mail**, ao ocorrer falha na validação de unicidade ou na persistência dos dados, resultando em **duplicidade de usuários, inconsistência de identidade e possíveis problemas de autenticação**.

**Probabilidade:** Média

**Impacto:** Alto

**Racional da Classificação:**  
O e-mail é utilizado para identificar a conta do usuário. Uma falha na validação de unicidade pode comprometer outros fluxos que dependem dessa identificação.

**Correlação:**  
User Story #2 / Login / Recuperação de senha.

---

### RISK-003 — Processamento inseguro da senha

**Descrição do Risco**

Existe o risco de que **a senha do usuário seja armazenada ou processada de maneira insegura**, ao realizar o cadastro, resultando em **exposição de credenciais e comprometimento das contas dos usuários**.

**Probabilidade:** Baixa

**Impacto:** Alto

**Racional da Classificação:**  
A implementação atual utiliza proteção da senha, reduzindo a probabilidade. Entretanto, uma falha ou regressão nessa camada poderia comprometer informações sensíveis e a segurança das contas.

**Correlação:**  
User Story #2 / Autenticação / Segurança.

---

### RISK-004 — Usuário cadastrado não consegue realizar login

**Descrição do Risco**

Existe o risco de que **um usuário seja cadastrado, mas não consiga acessar sua conta**, ao ocorrer inconsistência entre cadastro, armazenamento das credenciais e autenticação, resultando em **uma conta existente, porém inutilizável pelo usuário**.

**Probabilidade:** Média

**Impacto:** Alto

**Racional da Classificação:**  
Cadastro e autenticação são funcionalidades diretamente relacionadas. O cadastro pode aparentemente funcionar, mas uma inconsistência nos dados pode impedir posteriormente o acesso à aplicação.

**Correlação:**  
User Story #2 / Login.

---

### RISK-005 — E-mails equivalentes tratados como contas diferentes

**Descrição do Risco**

Existe o risco de que **e-mails equivalentes sejam tratados como contas diferentes**, ao cadastrar endereços utilizando variações de letras maiúsculas, minúsculas ou espaços, resultando em **duplicidade lógica de contas e comportamento inconsistente na autenticação**.

**Probabilidade:** Média

**Impacto:** Alto

**Racional da Classificação:**  
A normalização do e-mail é importante para garantir sua unicidade. Uma falha nessa regra pode permitir duplicidade lógica e afetar login e recuperação de senha.

**Exemplo:**

`USUARIO@EMAIL.COM`

e

`usuario@email.com`

devem ser tratados como o mesmo endereço de e-mail.

**Correlação:**  
User Story #2 / Login / Recuperação de senha.

---

### RISK-006 — Cadastro aceita dados inválidos

**Descrição do Risco**

Existe o risco de que **dados inválidos sejam aceitos no cadastro**, ao informar nome, e-mail ou senha fora das regras definidas, resultando em **contas com dados inconsistentes e possíveis falhas posteriores em funcionalidades relacionadas ao usuário**.

**Probabilidade:** Alta

**Impacto:** Médio

**Racional da Classificação:**  
Existem diversas combinações possíveis de dados inválidos. As regras existentes no frontend e no backend precisam permanecer consistentes para impedir a criação de registros inadequados.

**Correlação:**  
User Story #2 — Cadastro de usuário.

---

### RISK-007 — Cadastro aceita senha abaixo do tamanho mínimo

**Descrição do Risco**

Existe o risco de que **uma senha abaixo dos critérios mínimos seja aceita**, ao cadastrar uma nova conta, resultando em **contas protegidas por credenciais que não atendem às regras definidas pelo produto**.

**Probabilidade:** Média

**Impacto:** Médio

**Racional da Classificação:**  
O cadastro possui regra de senha com tamanho mínimo. Uma divergência entre as validações da interface e do backend pode permitir que senhas inválidas sejam cadastradas.

**Correlação:**  
User Story #2 / Login / Segurança.

---

### RISK-008 — Falha no cadastro não é informada adequadamente

**Descrição do Risco**

Existe o risco de que **o usuário não receba uma informação adequada quando o cadastro falhar**, ao ocorrer indisponibilidade da API, banco de dados ou erro inesperado, resultando em **incerteza sobre a criação da conta e possíveis tentativas repetidas de cadastro**.

**Probabilidade:** Média

**Impacto:** Médio

**Racional da Classificação:**  
Falhas de comunicação com serviços e banco de dados podem ocorrer. A aplicação precisa deixar claro para o usuário quando a operação não foi concluída.

**Correlação:**  
User Story #2 / API de cadastro / Banco de dados.

---

### RISK-009 — Aplicação informa sucesso sem persistir a conta

**Descrição do Risco**

Existe o risco de que **o sistema apresente sucesso sem que a conta tenha sido efetivamente persistida**, ao ocorrer inconsistência entre a resposta apresentada pela interface e a gravação dos dados, resultando em **o usuário acreditar que possui uma conta e posteriormente não conseguir autenticar-se**.

**Probabilidade:** Baixa

**Impacto:** Alto

**Racional da Classificação:**  
A probabilidade é menor porque a confirmação depende do processamento do cadastro. Entretanto, caso ocorra, o usuário receberá uma informação incorreta sobre uma operação essencial.

**Correlação:**  
User Story #2 / Banco de dados / Login.

---

### RISK-010 — Mensagem de validação não identifica corretamente o problema

**Descrição do Risco**

Existe o risco de que **as mensagens de validação não indiquem corretamente o motivo da falha**, ao cadastrar dados inválidos, resultando em **dificuldade para o usuário identificar o problema, corrigir os dados e concluir o cadastro**.

**Probabilidade:** Média

**Impacto:** Médio

**Racional da Classificação:**  
O formulário possui diferentes regras relacionadas a nome, e-mail, senha e duplicidade. Mensagens genéricas ou incorretas podem dificultar a conclusão do cadastro.

**Correlação:**  
User Story #2 / Experiência do usuário.

---

## 4. Matriz Resumida de Riscos

| ID | Risco | Probabilidade | Impacto | Prioridade |
| --- | --- | --- | --- | --- |
| RISK-001 | Usuário válido não consegue criar conta | Alta | Alto | Crítica |
| RISK-002 | Cadastro duplicado utilizando o mesmo e-mail | Média | Alto | Crítica |
| RISK-004 | Usuário cadastrado não consegue realizar login | Média | Alto | Crítica |
| RISK-005 | E-mails equivalentes tratados como contas diferentes | Média | Alto | Crítica |
| RISK-003 | Processamento inseguro da senha | Baixa | Alto | Alta |
| RISK-006 | Cadastro aceita dados inválidos | Alta | Médio | Alta |
| RISK-007 | Cadastro aceita senha abaixo do mínimo | Média | Médio | Alta |
| RISK-009 | Aplicação informa sucesso sem persistir a conta | Baixa | Alto | Alta |
| RISK-008 | Falha no cadastro não é informada adequadamente | Média | Médio | Média |
| RISK-010 | Mensagem de validação não identifica o problema | Média | Médio | Média |

---

## 5. Priorização dos Riscos

### Prioridade Crítica

- **RISK-001** — Usuário válido não consegue criar conta.
- **RISK-002** — Cadastro duplicado utilizando o mesmo e-mail.
- **RISK-004** — Usuário cadastrado não consegue realizar login.
- **RISK-005** — E-mails equivalentes são tratados como contas diferentes.

Estes riscos devem receber maior cobertura e prioridade durante a execução dos testes.

### Prioridade Alta

- **RISK-003** — Processamento inseguro da senha.
- **RISK-006** — Cadastro aceita dados inválidos.
- **RISK-007** — Cadastro aceita senha abaixo do tamanho mínimo.
- **RISK-009** — Aplicação informa sucesso sem persistir a conta.

Estes riscos devem possuir cenários específicos de validação e regressão.

### Prioridade Média

- **RISK-008** — Falha no cadastro não é informada adequadamente.
- **RISK-010** — Mensagem de validação não identifica corretamente o problema.

Estes riscos devem ser cobertos após os fluxos críticos e as principais regras de negócio.

---

## 6. Funcionalidades Correlatas

A análise não se limita somente ao momento da criação da conta.

Problemas no cadastro podem afetar funcionalidades que dependem dos dados do usuário.

### Login

A conta criada deve permitir que o usuário realize autenticação posteriormente.

### Recuperação de Senha

A recuperação depende da identificação correta e única do endereço de e-mail cadastrado.

### Persistência de Dados

O usuário deve permanecer cadastrado após a conclusão do fluxo e após uma nova consulta ao sistema.

### Autenticação e Sessão

O usuário criado deve ser reconhecido corretamente pelos mecanismos de autenticação e sessão da aplicação.

### Segurança de Credenciais

A senha deve permanecer protegida durante seu armazenamento e utilização no processo de autenticação.

---

## 7. Direcionamento dos Testes Baseados em Risco

Com base nos riscos identificados, os testes do cadastro devem priorizar:

1. Cadastro realizado com dados válidos.
2. Persistência do usuário após o cadastro.
3. Tentativa de cadastro utilizando e-mail já existente.
4. Normalização de e-mail com letras maiúsculas, minúsculas e espaços.
5. Login utilizando uma conta recém-criada.
6. Validação dos campos Nome, E-mail e Senha.
7. Validação do tamanho mínimo da senha.
8. Tratamento de erros retornados pela API.
9. Validação das mensagens apresentadas ao usuário.
10. Garantia de que falhas não resultem em contas parcialmente criadas.

---

## 8. Observações

> Esta análise considera exclusivamente **riscos de produto**.

Não fazem parte deste levantamento riscos relacionados a:

- Prazo do projeto;
- Disponibilidade da equipe;
- Ferramentas de desenvolvimento;
- Pipeline de CI/CD;
- Ferramentas de automação;
- Estimativas;
- Gestão ou planejamento do projeto.

Os riscos devem ser revisados sempre que houver alterações significativas na funcionalidade de cadastro, autenticação, recuperação de senha ou regras relacionadas às contas dos usuários.

---

**Produto:** Travel Planner  
**Funcionalidade:** Cadastro de usuário  
**User Story:** [Issue #2](https://github.com/cintiaomaas/travel-planner/issues/2)  
**Tipo de análise:** Riscos de Produto  
**Quantidade de riscos identificados:** 10