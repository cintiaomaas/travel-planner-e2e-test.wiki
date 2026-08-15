<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧪 Travel Planner — Testes E2E</h1><p>Bem-vindo à documentação de testes do <strong>Travel Planner</strong>.</p><p>Este projeto tem como objetivo validar a qualidade da aplicação Travel Planner por meio de <strong>testes automatizados E2E</strong>, testes manuais, análise de riscos e registro de defeitos encontrados durante as validações.</p><p>A automação Web foi desenvolvida utilizando <strong>Playwright</strong> e executada no <strong>Google Chrome</strong>.</p><hr><h2>🎯 Objetivo do projeto</h2><p>Garantir a qualidade das principais funcionalidades da aplicação Travel Planner, utilizando diferentes estratégias de teste para identificar falhas, validar regras de negócio e reduzir riscos do produto.</p><p>O projeto contempla:</p><ul><li><p>testes automatizados E2E;</p></li><li><p>execução de testes manuais;</p></li><li><p>documentação de casos de teste;</p></li><li><p>análise de riscos do produto;</p></li><li><p>checklist baseado no histórico de defeitos;</p></li><li><p>registro e acompanhamento de bugs através das Issues;</p></li><li><p>execução automatizada através do GitHub Actions;</p></li><li><p>geração de relatórios de execução do Playwright.</p></li></ul><hr><h2>🛠 Tecnologias utilizadas</h2>
Tecnologia | Utilização
-- | --
Playwright | Automação dos testes E2E
JavaScript | Desenvolvimento dos testes
Node.js | Ambiente de execução
MySQL | Apoio aos cenários que necessitam manipulação de dados
GitHub Actions | Integração contínua
GitHub Issues | Registro de bugs e melhorias
GitHub Wiki | Documentação dos testes

<hr><h2>📚 Documentação de testes</h2><p>A Wiki concentra os principais artefatos produzidos durante o processo de qualidade.</p><h3>📋 <a href="https://chatgpt.com/c/Casos-de-Testes">Casos de Testes</a></h3><p>Documentação dos cenários utilizados para validar as funcionalidades da aplicação, contendo pré-condições, ações, resultados esperados e pós-condições.</p><h3>🐞 <a href="https://chatgpt.com/c/Check-List-de-Defeitos-Baseado-no-Hist%C3%B3rico">Check List de Defeitos Baseado no Histórico</a></h3><p>Checklist criado a partir dos defeitos encontrados durante as execuções, auxiliando principalmente nos testes exploratórios e de regressão.</p><h3>⚠️ <a href="https://chatgpt.com/c/Riscos-do-Produto">Riscos do Produto</a></h3><p>Levantamento dos principais riscos identificados na aplicação, considerando regras de negócio, comportamento do sistema e histórico de defeitos.</p><hr><h2>🤖 Automação E2E</h2><p>Os testes automatizados estão organizados utilizando uma estrutura com separação entre:</p><pre><code class="language-text">tests/
├── data/
├── e2e/
├── helpers/
└── pages/
</code></pre><p>Atualmente existem cenários automatizados relacionados principalmente aos fluxos de:</p><ul><li><p>cadastro de usuários;</p></li><li><p>login de usuários.</p></li></ul><p>A camada <code inline="">pages</code> centraliza as interações com a interface, enquanto <code inline="">helpers</code> concentra funções auxiliares, como manipulação do banco de dados.</p><hr><h2>▶️ Executando os testes</h2><p>Para executar toda a suíte:</p><pre><code class="language-bash">npm run test:e2e
</code></pre><p>Para executar visualizando o navegador:</p><pre><code class="language-bash">npm run test:e2e:headed
</code></pre><p>Para utilizar o modo interativo do Playwright:</p><pre><code class="language-bash">npm run test:e2e:ui
</code></pre><p>Para visualizar o último relatório:</p><pre><code class="language-bash">npm run test:e2e:report
</code></pre><p>Para informações completas de configuração e execução, consulte o <a href="https://github.com/cintiaomaas/travel-planner-e2e-test#readme">README do projeto</a>.</p><hr><h2>🔄 Integração Contínua</h2><p>Os testes também são executados através do <strong>GitHub Actions</strong>.</p><p>Após as execuções são geradas evidências e relatórios do Playwright contendo informações como:</p><ul><li><p>testes executados;</p></li><li><p>cenários aprovados;</p></li><li><p>cenários com falha;</p></li><li><p>tempo de execução;</p></li><li><p>mensagens de erro;</p></li><li><p>evidências geradas durante os testes.</p></li></ul><hr><h2>🐛 Bugs e melhorias</h2><p>Os defeitos encontrados durante os testes são registrados através das <strong>Issues do GitHub</strong>.</p><p>➡️ <a href="https://github.com/cintiaomaas/travel-planner-e2e-test/issues">Visualizar Issues</a></p><p>Além de bugs encontrados pela automação, também são registrados problemas identificados através de testes manuais e oportunidades de melhoria do produto.</p><hr><h2>🔗 Links importantes</h2><ul><li><p>🖥️ <a href="https://meu-travel-planner.vercel.app/">Aplicação Travel Planner</a></p></li><li><p>🤖 <a href="https://github.com/cintiaomaas/travel-planner-e2e-test">Repositório de Testes E2E</a></p></li><li><p>🐛 <a href="https://github.com/cintiaomaas/travel-planner-e2e-test/issues">Issues / Bugs encontrados</a></p></li><li><p>⚙️ <a href="https://github.com/cintiaomaas/travel-planner-e2e-test/actions">GitHub Actions</a></p></li></ul><hr><h2>👩‍💻 Sobre o projeto</h2><p>Este projeto foi desenvolvido com foco na aplicação prática de diferentes atividades realizadas durante um processo de qualidade de software, desde o planejamento e documentação dos testes até a automação, execução contínua, análise de riscos e registro de defeitos.</p></body></html><!--EndFragment-->
</body>
</html># 🧪 Travel Planner — Testes E2E

Bem-vindo à documentação de testes do **Travel Planner**.

Este projeto tem como objetivo validar a qualidade da aplicação Travel Planner por meio de **testes automatizados E2E**, testes manuais, análise de riscos e registro de defeitos encontrados durante as validações.

A automação Web foi desenvolvida utilizando **Playwright** e executada no **Google Chrome**.

---

## 🎯 Objetivo do projeto

Garantir a qualidade das principais funcionalidades da aplicação Travel Planner, utilizando diferentes estratégias de teste para identificar falhas, validar regras de negócio e reduzir riscos do produto.

O projeto contempla:

* testes automatizados E2E;
* execução de testes manuais;
* documentação de casos de teste;
* análise de riscos do produto;
* checklist baseado no histórico de defeitos;
* registro e acompanhamento de bugs através das Issues;
* execução automatizada através do GitHub Actions;
* geração de relatórios de execução do Playwright.

---

## 🛠 Tecnologias utilizadas

| Tecnologia     | Utilização                                             |
| -------------- | ------------------------------------------------------ |
| Playwright     | Automação dos testes E2E                               |
| JavaScript     | Desenvolvimento dos testes                             |
| Node.js        | Ambiente de execução                                   |
| MySQL          | Apoio aos cenários que necessitam manipulação de dados |
| GitHub Actions | Integração contínua                                    |
| GitHub Issues  | Registro de bugs e melhorias                           |
| GitHub Wiki    | Documentação dos testes                                |

---

## 📚 Documentação de testes

A Wiki concentra os principais artefatos produzidos durante o processo de qualidade.

### 📋 [[Casos de Testes](https://chatgpt.com/c/Casos-de-Testes)](Casos-de-Testes)

Documentação dos cenários utilizados para validar as funcionalidades da aplicação, contendo pré-condições, ações, resultados esperados e pós-condições.

### 🐞 [[Check List de Defeitos Baseado no Histórico](https://chatgpt.com/c/Check-List-de-Defeitos-Baseado-no-Hist%C3%B3rico)](Check-List-de-Defeitos-Baseado-no-Histórico)

Checklist criado a partir dos defeitos encontrados durante as execuções, auxiliando principalmente nos testes exploratórios e de regressão.

### ⚠️ [[Riscos do Produto](https://chatgpt.com/c/Riscos-do-Produto)](Riscos-do-Produto)

Levantamento dos principais riscos identificados na aplicação, considerando regras de negócio, comportamento do sistema e histórico de defeitos.

---

## 🤖 Automação E2E

Os testes automatizados estão organizados utilizando uma estrutura com separação entre:

```text
tests/
├── data/
├── e2e/
├── helpers/
└── pages/
```

Atualmente existem cenários automatizados relacionados principalmente aos fluxos de:

* cadastro de usuários;
* login de usuários.

A camada `pages` centraliza as interações com a interface, enquanto `helpers` concentra funções auxiliares, como manipulação do banco de dados.

---

## ▶️ Executando os testes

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

Para informações completas de configuração e execução, consulte o [[README do projeto](https://github.com/cintiaomaas/travel-planner-e2e-test#readme)](https://github.com/cintiaomaas/travel-planner-e2e-test#readme).

---

## 🔄 Integração Contínua

Os testes também são executados através do **GitHub Actions**.

Após as execuções são geradas evidências e relatórios do Playwright contendo informações como:

* testes executados;
* cenários aprovados;
* cenários com falha;
* tempo de execução;
* mensagens de erro;
* evidências geradas durante os testes.

---

## 🐛 Bugs e melhorias

Os defeitos encontrados durante os testes são registrados através das **Issues do GitHub**.

➡️ [[Visualizar Issues](https://github.com/cintiaomaas/travel-planner-e2e-test/issues)](https://github.com/cintiaomaas/travel-planner-e2e-test/issues)

Além de bugs encontrados pela automação, também são registrados problemas identificados através de testes manuais e oportunidades de melhoria do produto.

---

## 🔗 Links importantes

* 🖥️ [[Aplicação Travel Planner](https://meu-travel-planner.vercel.app/)](https://meu-travel-planner.vercel.app/)
* 🤖 [[Repositório de Testes E2E](https://github.com/cintiaomaas/travel-planner-e2e-test)](https://github.com/cintiaomaas/travel-planner-e2e-test)
* 🐛 [[Issues / Bugs encontrados](https://github.com/cintiaomaas/travel-planner-e2e-test/issues)](https://github.com/cintiaomaas/travel-planner-e2e-test/issues)
* ⚙️ [[GitHub Actions](https://github.com/cintiaomaas/travel-planner-e2e-test/actions)](https://github.com/cintiaomaas/travel-planner-e2e-test/actions)

---

## 👩‍💻 Sobre o projeto

Este projeto foi desenvolvido com foco na aplicação prática de diferentes atividades realizadas durante um processo de qualidade de software, desde o planejamento e documentação dos testes até a automação, execução contínua, análise de riscos e registro de defeitos.
