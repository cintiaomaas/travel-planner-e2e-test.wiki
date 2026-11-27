#  Travel Planner — Testes E2E

Bem-vindo à documentação de testes do **Travel Planner**.

Este projeto tem como objetivo validar a qualidade da aplicação Travel Planner por meio de **testes automatizados E2E**, testes manuais, análise de riscos e registro de defeitos encontrados durante as validações.

A automação Web foi desenvolvida utilizando **Playwright** e executada no **Google Chrome**.

---

##  Objetivo do projeto

Garantir a qualidade das principais funcionalidades da aplicação Travel Planner, utilizando diferentes estratégias de teste para identificar falhas, validar regras de negócio e reduzir riscos do produto.

O projeto contempla:

- testes automatizados E2E;
- execução de testes manuais;
- documentação de casos de teste;
- análise de riscos do produto;
- checklist baseado no histórico de defeitos;
- registro e acompanhamento de bugs através das Issues;
- execução automatizada através do GitHub Actions;
- geração de relatórios de execução do Playwright.

---

##  Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| Playwright | Automação dos testes E2E |
| JavaScript | Desenvolvimento dos testes |
| Node.js | Ambiente de execução |
| MySQL | Apoio aos cenários que necessitam manipulação de dados |
| GitHub Actions | Integração contínua |
| GitHub Issues | Registro de bugs e melhorias |
| GitHub Wiki | Documentação dos testes |

---

##  Documentação de testes

A Wiki concentra os principais artefatos produzidos durante o processo de qualidade.

###  [Casos de Testes Login](Casos-de-Testes-Login)
###  [Casos de Testes Cadastro Viagem](Casos-de-Testes-Cadastro-Viagem)

Documentação dos cenários utilizados para validar as funcionalidades da aplicação, contendo pré-condições, ações, resultados esperados e pós-condições.

###  [Check List de Defeitos Baseado no Histórico](Check-List-de-Defeitos-Baseado-no-Histórico)

Checklist criado a partir dos defeitos encontrados durante as execuções, auxiliando principalmente nos testes exploratórios e de regressão.

###  [Riscos do Produto](Riscos-do-Produto)

Levantamento dos principais riscos identificados na aplicação, considerando regras de negócio, comportamento do sistema e histórico de defeitos.

---

##  Automação E2E

Os testes automatizados estão organizados utilizando uma estrutura com separação entre:

```text
tests/
├── data/
├── e2e/
├── helpers/
└── pages/
```

Atualmente existem cenários automatizados relacionados principalmente aos fluxos de:

- cadastro de usuários;
- login de usuários.

A camada `pages` centraliza as interações com a interface, enquanto `helpers` concentra funções auxiliares, como manipulação do banco de dados.

---

##  Executando os testes

Para executar toda a suíte:

```bash
npm run test:e2e
```

Para executar visualizando o navegador:

```bash
npm run test:e2e:headed
```

Para utilizar o modo interativo do Playwright:

```bash
npm run test:e2e:ui
```

Para visualizar o último relatório:

```bash
npm run test:e2e:report
```

Para informações completas de configuração e execução, consulte o [README do projeto](https://github.com/cintiaomaas/travel-planner-e2e-test#readme).

---

##  Integração Contínua

Os testes também são executados através do **GitHub Actions**.

Após as execuções são geradas evidências e relatórios do Playwright contendo informações como:

- testes executados;
- cenários aprovados;
- cenários com falha;
- tempo de execução;
- mensagens de erro;
- evidências geradas durante os testes.

---

##  Bugs e melhorias

Os defeitos encontrados durante os testes são registrados através das **Issues do GitHub**.

 [Visualizar Issues](https://github.com/cintiaomaas/travel-planner-e2e-test/issues)

Além de bugs encontrados pela automação, também são registrados problemas identificados através de testes manuais e oportunidades de melhoria do produto.

---

##  Links importantes

- 🖥️ [Aplicação Travel Planner](https://meu-travel-planner.vercel.app/)
- 🤖 [Repositório de Testes E2E](https://github.com/cintiaomaas/travel-planner-e2e-test)
- 🐛 [Issues / Bugs encontrados](https://github.com/cintiaomaas/travel-planner-e2e-test/issues)
- ⚙️ [GitHub Actions](https://github.com/cintiaomaas/travel-planner-e2e-test/actions)

---
