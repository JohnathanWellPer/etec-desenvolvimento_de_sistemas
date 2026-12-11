<div align="center">
  <h1>Corporate TechLinter</h1>
  <p>
    <em>Technical Writing Linter &amp; Auto-Corrector — Applied Communication (ETEC · DS1)</em><br>
    <em>Linter e Corretor Automático de Escrita Técnica — Comunicação Aplicada (ETEC · DS1)</em>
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
| Catch informal phrasing, formatting flaws, and weak clarity in corporate/technical messages. | Apply **ETEC · Communication** writing standards via deterministic JavaScript regex rules. | Live browser linter with instant corrections and one-click `copyText()` export. |

## Problem &amp; Applied Theory

> Translating **ETEC · Communication** into a developer-style tool, Corporate TechLinter acts as a **writing linter for technical emails and docs**, flagging informal terms and applying deterministic clarity fixes in the browser.

## Architecture &amp; Tech X-Ray

| Module | Responsibility | Key Symbols |
| :--- | :--- | :--- |
| `index.html` | Text editor, lint report panel, and action controls | `DOM layout` |
| `style.css` | Clean editor & diagnostic badge styling | `UI styles` |
| `app.js` | Regex rule engine and clipboard copy helper | `analyzeText, copyText` |

<details>
<summary><strong>Tech X-Ray — Execution &amp; Component Flow (Mermaid)</strong></summary>

```mermaid
flowchart LR
    Draft["Raw Draft"] --> Engine["analyzeText() Regex Rules"]
    Engine --> Report["Lint Issues + Corrected Output"]
    Report --> Copy["copyText()"]
```

</details>

## Operational Flow

```mermaid
flowchart TD
    Input["Paste Technical Text"] --> Scan["Run style & clarity patterns"]
    Scan --> Match{"Issues found?"}
    Match -- Yes --> Fix["Highlight & suggest corporate replacement"]
    Match -- No --> Clean["Mark text compliant"]
```

## Domain Contract &amp; Guardrails

| Operation / Rule | Precondition | Effect | Guardrail |
| :--- | :--- | :--- | :--- |
| `analyzeText()` | Non-empty text string | Applies clarity/formality rules | Zero external NLP/API calls |
| `copyText()` | Analyzed text output | Copies sanitized draft to clipboard | Prevents manual copy errors |

## How to Run (Local Deploy)

```powershell
start index.html
```

<details>
<summary><strong>Verified Local Behavior</strong></summary>

```text
Runs offline in browser; highlights informal patterns and outputs clean corporate phrasing.
```

</details>

> [!NOTE]
> **Scope &amp; Evolution:** Pure HTML5/CSS3/JS. Can be expanded with configurable JSON rule dictionaries.

<br/><hr/><br/>

<div id="portuguese"></div>

## Resumo de Engenharia

| 01 / Dor Operacional | 02 / Teoria Aplicada | 03 / Verificação e Qualidade |
| :--- | :--- | :--- |
| Detectar vícios de linguagem e falhas de clareza em comunicados corporativos e técnicos. | Aplicar normas de redação (**ETEC · Comunicação**) via regras determinísticas em JavaScript. | Linter web instantâneo com sugestões e cópia rápida (`copyText()`). |

## Problema Real e Base Teórica

> Traduzindo **ETEC · Comunicação** para uma ferramenta estilo dev, o Corporate TechLinter funciona como um **linter de escrita para e-mails e docs técnicos**, apontando informalidades e aplicando correções determinísticas no navegador.

## Arquitetura &amp; Raio-X Técnico

| Módulo | Responsabilidade | Símbolos Principais |
| :--- | :--- | :--- |
| `index.html` | Editor de texto, painel de diagnóstico e controles | `Estrutura DOM` |
| `style.css` | Estilização limpa de editor e alertas | `Estilos UI` |
| `app.js` | Motor de regras regex e cópia para clipboard | `analyzeText, copyText` |

<details>
<summary><strong>Raio-X Técnico — Fluxo de Execução e Componentes (Mermaid)</strong></summary>

```mermaid
flowchart LR
    Draft["Rascunho"] --> Engine["analyzeText() Regras Regex"]
    Engine --> Report["Alertas + Texto Corrigido"]
    Report --> Copy["copyText()"]
```

</details>

## Fluxo Operacional

```mermaid
flowchart TD
    Input["Colar Texto Técnico"] --> Scan["Executar padrões de estilo e clareza"]
    Scan --> Match{"Ocorrências?"}
    Match -- Sim --> Fix["Destacar e sugerir substituição formal"]
    Match -- Não --> Clean["Marcar texto conforme"]
```

## Contrato de Domínio e Travas

| Operação / Regra | Pré-condição | Efeito | Trava (`Guardrail`) |
| :--- | :--- | :--- | :--- |
| `analyzeText()` | Texto não vazio | Aplica regras de clareza e formalidade | Zero chamadas externas |
| `copyText()` | Texto revisado | Copia versão limpa para o clipboard | Evita erro manual de seleção |

## Como Executar (Deploy Local)

```powershell
start index.html
```

<details>
<summary><strong>Comportamento Local Verificado</strong></summary>

```text
Roda offline no navegador; destaca padrões informais e gera texto corporativo limpo.
```

</details>

> [!NOTE]
> **Escopo e Evolução:** HTML5/CSS3/JS puros. Pode evoluir com dicionários de regras configuráveis em JSON.

<br/>

<div align="center">
  <a href="https://github.com/JohnathanWellPer/etec-desenvolvimento_de_sistemas">
    <img src="https://img.shields.io/badge/Return_to_ETEC_Root-D13239?style=for-the-badge&logo=github&logoColor=white" alt="Return_to_ETEC_Root" />
  </a>
  <a href="https://johnathanpereira.com.br/">
    <img src="https://img.shields.io/badge/Official_Portfolio-0044FF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Official Portfolio" />
  </a>
</div>
