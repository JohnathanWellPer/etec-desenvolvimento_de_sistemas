<div align="center">
  <h1>Corporate Mailer</h1>
  <p>
    <em>Automated Bilingual Corporate Email Builder — Applied Instrumental English &amp; PHP (ETEC · DS2)</em><br>
    <em>Gerador Corporativo de E-mails Técnicos Bilíngues em PHP (ETEC · DS2)</em>
  </p>
  <p>
    <a href="https://www.php.net/docs.php"><img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP" /></a>
    <a href="https://developer.mozilla.org/docs/Web/HTML"><img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" /></a>
    <a href="https://developer.mozilla.org/docs/Web/CSS"><img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" /></a>
    <a href="https://www.apachefriends.org/"><img src="https://img.shields.io/badge/XAMPP-FB7A24?style=for-the-badge&logo=xampp&logoColor=white" alt="XAMPP" /></a>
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
| Eliminate tone errors and formatting inconsistency in bilingual technical/corporate emails. | Combine **ETEC · Instrumental English** communication templates with PHP server-side rendering. | Tested locally on PHP/XAMPP generating structured English/Portuguese email drafts. |

## Problem &amp; Applied Theory

> Bridging **ETEC · Instrumental English** and back-end PHP, Corporate Mailer automates **structured corporate email composition** (status updates, incident notices, meeting requests) with input escaping and instant preview.

## Architecture &amp; Tech X-Ray

| Module | Responsibility | Key Symbols |
| :--- | :--- | :--- |
| `index.php` | PHP template engine, scenario selector, and XSS-safe draft renderer | `PHP POST + template switch` |

<details>
<summary><strong>Tech X-Ray — Execution &amp; Component Flow (Mermaid)</strong></summary>

```mermaid
flowchart LR
    Form["Recipient, Subject & Scenario"] --> PHP["index.php Template Engine"]
    PHP --> Safe["htmlspecialchars() Output"]
    Safe --> Preview["Copy-Ready Email Draft"]
```

</details>

## Operational Flow

```mermaid
flowchart TD
    Select["Select Template & Language"] --> Fill["Fill Parameters"]
    Fill --> Escape["Sanitize Inputs"]
    Escape --> Render["Render Subject + Body Preview"]
```

## Domain Contract &amp; Guardrails

| Operation / Rule | Precondition | Effect | Guardrail |
| :--- | :--- | :--- | :--- |
| `Template Selection` | Valid scenario key | Injects structured corporate greeting/closing | Falls back to default formal template |
| `Input Escaping` | Any POST string | Applies `htmlspecialchars()` | Blocks HTML/script injection |

## How to Run (Local Deploy)

```powershell
php -S localhost:8000
```

<details>
<summary><strong>Verified Local Behavior</strong></summary>

```text
Runs locally via PHP built-in server or XAMPP Apache to compose bilingual corporate emails.
```

</details>

> [!NOTE]
> **Scope &amp; Evolution:** Pure PHP/HTML/CSS. Can be extended with SMTP dispatch (`PHPMailer`) and JSON template catalogs.

<br/><hr/><br/>

<div id="portuguese"></div>

## Resumo de Engenharia

| 01 / Dor Operacional | 02 / Teoria Aplicada | 03 / Verificação e Qualidade |
| :--- | :--- | :--- |
| Evitar falhas de tom e formatação em e-mails técnicos e corporativos bilíngues. | Unir modelos de **ETEC · Inglês Instrumental** com renderização server-side em PHP. | Validado em PHP/XAMPP gerando rascunhos estruturados em inglês e português. |

## Problema Real e Base Teórica

> Unindo **ETEC · Inglês Instrumental** e back-end PHP, o Corporate Mailer automatiza a **composição padronizada de e-mails corporativos** (status, incidentes, alinhamentos) com sanitização de entrada e pré-visualização imediata.

## Arquitetura &amp; Raio-X Técnico

| Módulo | Responsabilidade | Símbolos Principais |
| :--- | :--- | :--- |
| `index.php` | Motor de templates PHP, seletor de cenário e renderizador seguro contra XSS | `PHP POST + switch de template` |

<details>
<summary><strong>Raio-X Técnico — Fluxo de Execução e Componentes (Mermaid)</strong></summary>

```mermaid
flowchart LR
    Form["Destinatário, Assunto e Cenário"] --> PHP["Motor de Templates index.php"]
    PHP --> Safe["Saída htmlspecialchars()"]
    Safe --> Preview["Rascunho Pronto para Envio"]
```

</details>

## Fluxo Operacional

```mermaid
flowchart TD
    Select["Escolher Template e Idioma"] --> Fill["Preencher Parâmetros"]
    Fill --> Escape["Sanitizar Entradas"]
    Escape --> Render["Exibir Assunto + Corpo Prontos"]
```

## Contrato de Domínio e Travas

| Operação / Regra | Pré-condição | Efeito | Trava (`Guardrail`) |
| :--- | :--- | :--- | :--- |
| `Seleção de Template` | Chave de cenário válida | Injeta abertura e fechamento formais | Usa template padrão se chave ausente |
| `Escape de Entrada` | Qualquer string POST | Aplica `htmlspecialchars()` | Bloqueia injeção HTML/script |

## Como Executar (Deploy Local)

```powershell
php -S localhost:8000
```

<details>
<summary><strong>Comportamento Local Verificado</strong></summary>

```text
Roda localmente via servidor embutido do PHP ou XAMPP Apache para gerar e-mails bilíngues.
```

</details>

> [!NOTE]
> **Escopo e Evolução:** PHP/HTML/CSS puros. Pode evoluir com envio SMTP (`PHPMailer`) e catálogo de templates em JSON.

<br/>

<div align="center">
  <a href="https://github.com/JohnathanWellPer/etec-desenvolvimento_de_sistemas">
    <img src="https://img.shields.io/badge/Return_to_ETEC_Root-D13239?style=for-the-badge&logo=github&logoColor=white" alt="Return_to_ETEC_Root" />
  </a>
  <a href="https://johnathanpereira.com.br/">
    <img src="https://img.shields.io/badge/Official_Portfolio-0044FF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Official Portfolio" />
  </a>
</div>
