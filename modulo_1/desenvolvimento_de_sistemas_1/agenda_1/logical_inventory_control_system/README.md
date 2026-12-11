<div align="center">
  <h1>Logical Inventory Control System</h1>
  <p>
    <em>Stock Movement &amp; Low-Stock Alert Interface — Applied Systems Logic (ETEC · DS1)</em><br>
    <em>Interface de Movimentação e Alerta de Estoque Mínimo — Lógica de Sistemas Aplicada (ETEC · DS1)</em>
  </p>
  <p>
    <a href="https://developer.mozilla.org/docs/Web/HTML"><img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" /></a>
    <a href="https://developer.mozilla.org/docs/Web/CSS"><img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" /></a>
    <a href="https://developer.mozilla.org/docs/Web/JavaScript"><img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" /></a>
    <a href="https://git-scm.com/doc"><img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" /></a>
    <a href="https://docs.github.com/"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
    <a href="https://gemini.google.com/"><img src="https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Google Gemini" /></a>
    <a href="https://antigravity.google/"><img src="https://img.shields.io/badge/Antigravity-00B86B?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Antigravity" /></a>
    <a href="https://johnathanpereira.com.br/"><img src="https://img.shields.io/badge/Portfolio-0044FF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  </p>
  <p>
    <a href="#english">English</a> | <a href="#portuguese">Português</a>
  </p>
</div>

---

<div id="english"></div>

## Engineering Snapshot

| 01 / Operational Problem | 02 / Applied Theory | 03 / Verification &amp; Craft |
| :--- | :--- | :--- |
| Prevent stockouts and negative balances caused by unvalidated manual inventory logs. | Apply **ETEC · DS1** conditional logic and state validation inside a single-file web tool. | Validates intake/dispatch quantities and triggers low-stock alerts immediately in the browser. |

## Problem &amp; Applied Theory

> Grounded in **ETEC · Systems Development I**, this tool models **warehouse intake, dispatch, and minimum-threshold monitoring**, blocking negative stock transitions before they corrupt inventory counts.

## Architecture &amp; Tech X-Ray

| Module | Responsibility | Key Symbols |
| :--- | :--- | :--- |
| `index.html` | Self-contained HTML5/CSS3/JS inventory table, movement form, and validation logic | `Single-file web app` |

<details>
<summary><strong>Tech X-Ray — Execution &amp; Component Flow (Mermaid)</strong></summary>

```mermaid
flowchart LR
    Form["Movement Form"] --> Guard["Balance & Threshold Guard"]
    Guard --> Table["Live Inventory Table"]
    Guard --> Alert["Low-Stock Badge"]
```

</details>

## Operational Flow

```mermaid
flowchart TD
    Req["Dispatch Request (qty)"] --> Check{"qty <= balance?"}
    Check -- No --> Block["Reject negative balance"]
    Check -- Yes --> Update["Update balance"]
    Update --> Min{"balance <= min?"}
    Min -- Yes --> Flag["Show Low-Stock Alert"]
    Min -- No --> Ok["Show Healthy Status"]
```

## Domain Contract &amp; Guardrails

| Operation / Rule | Precondition | Effect | Guardrail |
| :--- | :--- | :--- | :--- |
| `Intake (+qty)` | Positive integer quantity | Increments item balance | Rejects zero or negative values |
| `Dispatch (-qty)` | `qty <= current_balance` | Decrements balance and checks threshold | Blocks negative inventory |

## How to Run (Local Deploy)

```powershell
start index.html
```

<details>
<summary><strong>Verified Local Behavior</strong></summary>

```text
Self-contained browser app; enforces non-negative balances and highlights low-stock items.
```

</details>

> [!NOTE]
> **Scope &amp; Evolution:** Zero external dependencies. Natural evolution includes MySQL/PHP persistence (`PDO`) and CSV movement export.

<br/><hr/><br/>

<div id="portuguese"></div>

## Resumo de Engenharia

| 01 / Dor Operacional | 02 / Teoria Aplicada | 03 / Verificação e Qualidade |
| :--- | :--- | :--- |
| Evitar rupturas e saldos negativos por registros manuais sem validação. | Aplicar lógica condicional e trava de saldo (**ETEC · DS1**) em aplicação web autocontida. | Valida entradas/saídas e dispara alertas de estoque mínimo em tempo real no navegador. |

## Problema Real e Base Teórica

> Apoiado em **ETEC · Desenvolvimento de Sistemas I**, o sistema modela **entradas, saídas e monitoramento de estoque mínimo**, bloqueando baixas acima do saldo disponível antes de corromper o inventário.

## Arquitetura &amp; Raio-X Técnico

| Módulo | Responsabilidade | Símbolos Principais |
| :--- | :--- | :--- |
| `index.html` | Aplicação autocontida HTML5/CSS3/JS com tabela, formulário e travas de saldo | `Web app em arquivo único` |

<details>
<summary><strong>Raio-X Técnico — Fluxo de Execução e Componentes (Mermaid)</strong></summary>

```mermaid
flowchart LR
    Form["Formulário de Movimentação"] --> Guard["Trava de Saldo e Mínimo"]
    Guard --> Table["Tabela de Estoque"]
    Guard --> Alert["Alerta de Estoque Baixo"]
```

</details>

## Fluxo Operacional

```mermaid
flowchart TD
    Req["Solicitação de Saída (qtd)"] --> Check{"qtd <= saldo?"}
    Check -- Não --> Block["Bloquear saldo negativo"]
    Check -- Sim --> Update["Atualizar saldo"]
    Update --> Min{"saldo <= mínimo?"}
    Min -- Sim --> Flag["Exibir Alerta de Estoque Baixo"]
    Min -- Não --> Ok["Exibir Status Normal"]
```

## Contrato de Domínio e Travas

| Operação / Regra | Pré-condição | Efeito | Trava (`Guardrail`) |
| :--- | :--- | :--- | :--- |
| `Entrada (+qtd)` | Quantidade inteira positiva | Incrementa saldo do item | Rejeita valores <= 0 |
| `Saída (-qtd)` | `qtd <= saldo_atual` | Decrementa saldo e checa mínimo | Bloqueia saldo negativo |

## Como Executar (Deploy Local)

```powershell
start index.html
```

<details>
<summary><strong>Comportamento Local Verificado</strong></summary>

```text
Aplicação autocontida no navegador; impede saldo negativo e destaca itens abaixo do mínimo.
```

</details>

> [!NOTE]
> **Escopo e Evolução:** Zero dependências externas. Pode evoluir com persistência PHP/MySQL (`PDO`) e exportação CSV de movimentações.

<br/>

<div align="center">
  <a href="https://github.com/JohnathanWellPer/etec-desenvolvimento_de_sistemas">
    <img src="https://img.shields.io/badge/Return_to_ETEC_Root-D13239?style=for-the-badge&logo=github&logoColor=white" alt="Return_to_ETEC_Root" />
  </a>
  <a href="https://johnathanpereira.com.br/">
    <img src="https://img.shields.io/badge/Official_Portfolio-0044FF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Official Portfolio" />
  </a>
</div>
