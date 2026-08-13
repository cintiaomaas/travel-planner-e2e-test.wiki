# Checklist de Testes Baseado no Histórico de Defeitos

## 1. Objetivo

Este checklist tem como objetivo identificar características importantes que devem ser verificadas durante os testes do **Travel Planner**, utilizando como referência o histórico de defeitos encontrados durante os testes manuais e automatizados.

Os itens foram generalizados para que possam ser reutilizados em diferentes funcionalidades da aplicação, evitando que o checklist fique limitado ao cenário específico em que o defeito foi originalmente encontrado.

---

## 2. Origem do Checklist

O checklist foi elaborado considerando exclusivamente os defeitos registrados no repositório de testes E2E do Travel Planner.

Foram considerados defeitos relacionados a:

- Validação e mensagens apresentadas ao usuário;
- Consistência de informações apresentadas em diferentes áreas;
- Cálculos e informações relacionadas a datas;
- Utilização da data atual pelo sistema;
- Consistência entre documentação da API e comportamento real dos endpoints.

> **Observação:** Melhorias e sugestões de evolução não foram consideradas na elaboração deste checklist.

---

## 3. Checklist de Testes

| Nº | Item do checklist | Exemplos de erros relacionados |
|---|---|---|
| **1** | Verifique se o sistema apresenta mensagens de validação quando dados obrigatórios não são informados. | O usuário tenta executar uma ação mantendo campos obrigatórios vazios e nenhuma mensagem ou indicação de erro é apresentada. |
| **2** | Verifique se o sistema apresenta mensagens adequadas quando dados inválidos são informados. | O usuário informa dados inválidos e o sistema impede a operação sem explicar o motivo da falha. |
| **3** | Verifique se as mensagens de validação permitem identificar qual informação precisa ser corrigida. | A operação não é permitida, mas o usuário não consegue identificar qual campo ou informação está incorreta. |
| **4** | Compare informações equivalentes apresentadas em diferentes áreas da aplicação. | Uma mesma informação possui valores diferentes dependendo da tela, área ou componente em que é consultada. |
| **5** | Verifique se cálculos que utilizam datas apresentam resultados consistentes em diferentes áreas da aplicação. | Uma área apresenta determinada quantidade de dias enquanto outra apresenta uma quantidade diferente para a mesma informação. |
| **6** | Verifique se informações dependentes da data atual utilizam a data corrente corretamente. | A aplicação apresenta uma data fixa quando deveria utilizar a data atual. |
| **7** | Verifique se informações calculadas a partir da data atual são atualizadas corretamente com a passagem do tempo. | Uma informação continua sendo calculada utilizando uma data anterior ou fixa, produzindo um resultado desatualizado. |
| **8** | Compare os métodos HTTP documentados com os métodos realmente utilizados pela API. | A documentação informa que determinado endpoint utiliza `POST`, enquanto a aplicação executa a mesma operação utilizando `GET`. |
| **9** | Verifique se a documentação dos endpoints corresponde ao comportamento atual da API. | A documentação apresenta uma definição diferente daquela encontrada durante a execução real do endpoint. |
| **10** | Ao encontrar uma mesma informação disponível em mais de um ponto do sistema, verifique se todos apresentam o mesmo valor e comportamento. | Informações compartilhadas entre componentes ficam dessincronizadas e apresentam resultados divergentes ao usuário. |

---

## 4. Referência dos Defeitos

### 4.1 Validações e Mensagens

Foi identificado defeito em que o sistema não apresentava alerta ao tentar realizar uma operação com campos vazios ou dados inválidos.

**Itens relacionados:** 1, 2 e 3.

---

### 4.2 Consistência de Informações

Foi identificado defeito em que uma informação relacionada à quantidade de dias apresentava valores diferentes em áreas distintas da aplicação.

**Itens relacionados:** 4, 5 e 10.

---

### 4.3 Datas

Foi identificado defeito em que uma área da aplicação deveria utilizar a data atual, porém apresentava uma data fixa.

**Itens relacionados:** 6 e 7.

---

### 4.4 API e Documentação

Foi identificada divergência entre o método HTTP documentado e o método realmente utilizado por um endpoint da aplicação.

**Itens relacionados:** 8 e 9.

---

## 5. Como Utilizar o Checklist

Este checklist pode ser utilizado como apoio durante:

- Testes exploratórios;
- Testes funcionais;
- Testes de regressão;
- Criação de novos casos de teste;
- Revisão de funcionalidades existentes.

Os itens não representam casos de teste completos. Eles funcionam como **lembretes de características que merecem atenção**, considerando problemas que já ocorreram anteriormente no produto.

À medida que novos defeitos forem identificados, o checklist poderá ser revisado e novos itens genéricos poderão ser adicionados quando representarem novos padrões de falha.

---

## 6. Resumo

**Produto:** Travel Planner

**Tipo:** Checklist baseado em histórico de defeitos

**Fonte:** Issues do repositório `travel-planner-e2e-test`

**Quantidade de itens:** 10