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

## Objetivo

Validar que o sistema apresente mensagens de validação adequadas quando o usuário tentar cadastrar uma viagem com campos obrigatórios vazios ou com dados inválidos, permitindo identificar o motivo pelo qual o cadastro não foi realizado.

## Pré-condições

- A aplicação Travel Planner deve estar disponível.
- O usuário deve estar autenticado na aplicação.
- O usuário deve possuir acesso à funcionalidade de cadastro de viagem.
- O formulário de cadastro de viagem deve estar disponível para preenchimento.

## Dados de Teste

Utilizar campos obrigatórios vazios e/ou valores inválidos nos campos do formulário de cadastro de viagem.

## Passos e Resultados Esperados

| Passo | Ação | Resultado Esperado |
|---|---|---|
| 1 | Acessar a aplicação Travel Planner.             | A aplicação deve ser carregada com sucesso. |
| 2 | Acessar a funcionalidade de cadastro de viagem. | O formulário de cadastro de viagem deve ser exibido. |
| 3 | Manter um ou mais campos obrigatórios sem preenchimento e/ou informar valores inválidos. | Os dados devem permanecer disponíveis no formulário para validação. |
| 4 | Acionar a opção para salvar/cadastrar a viagem. | O sistema não deve cadastrar a viagem enquanto existirem campos obrigatórios vazios ou dados inválidos. |
| 5 | Verificar os campos que possuem dados ausentes ou inválidos. | O sistema deve apresentar mensagem de validação informando quais dados precisam ser preenchidos ou corrigidos. |
| 6 | Verificar se o usuário consegue identificar o motivo da falha no cadastro. | As mensagens devem ser claras e permitir que o usuário identifique quais informações precisam ser corrigidas. |

## Resultado Esperado Geral

O cadastro da viagem não deve ser realizado enquanto existirem campos obrigatórios vazios ou informações inválidas. O sistema deve apresentar mensagens de validação claras, indicando ao usuário quais campos precisam ser preenchidos ou corrigidos.

## Pós-condições

- Nenhuma viagem deve ser cadastrada com dados obrigatórios ausentes ou inválidos.
- O usuário deve permanecer no formulário para corrigir os dados informados.

## Rastreabilidade

- **Defeito:** DEF-001
- **GitHub Issue:** #31 — `[BUG - Automação] - Não apresenta mensagem de validação para os campo inválidos no cadastro de viagem`
- **Status atual do defeito:** Novo

## Observação

Este caso de teste deve ser utilizado também como teste de regressão após a correção do defeito DEF-001.
