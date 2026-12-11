<div align="center">
  <h1>Corporate Badge Generator</h1>
  <p>
    <em>Server-Side PHP Corporate ID Card &amp; Access Level Renderer — Applied Web Back-end (ETEC · DS2)</em><br>
    <em>Gerador Server-Side em PHP de Crachás Corporativos e Níveis de Acesso (ETEC · DS2)</em>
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
| Eliminate manual graphic-editor work when issuing standardized employee ID badges. | Apply **ETEC · DS2** server-side PHP form handling, `htmlspecialchars()` sanitization, and conditional styling. | Tested locally on Apache/PHP (XAMPP) generating print-ready corporate badges. |

## Problem &amp; Applied Theory

> Grounded in **ETEC · Systems Development II**, Corporate Badge Generator solves a practical HR/operations task: **issuing standardized corporate ID cards via PHP** with XSS-safe output escaping and role-based access-level styling.

## Architecture &amp; Tech X-Ray

| Module | Responsibility | Key Symbols |
| :--- | :--- | :--- |
| `index.php` | POST form handler, input sanitization, access-level color mapping, and badge HTML/CSS template | `PHP POST + htmlspecialchars` |

<details>
<summary><strong>Tech X-Ray — Execution &amp; Component Flow (Mermaid)</strong></summary>

```mermaid
flowchart LR
    Form["HTML POST Form"] --> San["htmlspecialchars() Sanitizer"]
    San --> Role["Access-Level Theme Mapper"]
    Role --> Badge["Rendered Corporate Badge"]
```

</details>

## Operational Flow

```mermaid
flowchart TD
    Post["Submit Employee Data"] --> Valid{"Required fields OK?"}
    Valid -- No --> Prompt["Keep form & prompt missing fields"]
    Valid -- Yes --> Escape["Escape strings & assign access badge color"]
    Escape --> Render["Render printable ID card"]
```

## Domain Contract &amp; Guardrails

| Operation / Rule | Precondition | Effect | Guardrail |
| :--- | :--- | :--- | :--- |
| `POST Payload` | Non-empty name, role, department | Renders formatted badge card | Escapes HTML with `htmlspecialchars()` |
| `Access Level` | Predefined tier selector | Applies tier color coding | Prevents arbitrary CSS injection |

## How to Run (Local Deploy)

```powershell
php -S localhost:8000
```

<details>
<summary><strong>Verified Local Behavior</strong></summary>

```text
Open http://localhost:8000/index.php (or via XAMPP Apache) to submit and render sanitized corporate badges.
```

</details>

> [!NOTE]
> **Scope &amp; Evolution:** Zero external PHP packages required. Natural evolution includes QR-code badge verification and database employee lookup.

<br/><hr/><br/>

<div id="portuguese"></div>

## Resumo de Engenharia

| 01 / Dor Operacional | 02 / Teoria Aplicada | 03 / Verificação e Qualidade |
| :--- | :--- | :--- |
| Eliminar edição gráfica manual na emissão de crachás corporativos padronizados. | Aplicar **ETEC · DS2** com formulários PHP, sanitização `htmlspecialchars()` e estilo condicional. | Validado localmente em Apache/PHP (XAMPP) gerando crachás prontos para impressão. |

## Problema Real e Base Teórica

> Baseado em **ETEC · Desenvolvimento de Sistemas II**, o Corporate Badge Generator resolve uma demanda prática de RH/operações: **emitir crachás corporativos padronizados em PHP** com escape seguro contra XSS e estilo dinâmico por nível de acesso.

## Arquitetura &amp; Raio-X Técnico

| Módulo | Responsabilidade | Símbolos Principais |
| :--- | :--- | :--- |
| `index.php` | Processamento POST, sanitização de entrada, mapa de cores por nível e template do crachá | `PHP POST + htmlspecialchars` |

<details>
<summary><strong>Raio-X Técnico — Fluxo de Execução e Componentes (Mermaid)</strong></summary>

```mermaid
flowchart LR
    Form["Formulário POST"] --> San["Sanitização htmlspecialchars()"]
    San --> Role["Mapeamento por Nível de Acesso"]
    Role --> Badge["Crachá Corporativo Renderizado"]
```

</details>

## Fluxo Operacional

```mermaid
flowchart TD
    Post["Enviar Dados do Colaborador"] --> Valid{"Campos obrigatórios OK?"}
    Valid -- Não --> Prompt["Manter formulário e avisar pendência"]
    Valid -- Sim --> Escape["Escapar strings e aplicar cor do nível"]
    Escape --> Render["Renderizar crachá imprimível"]
```

## Contrato de Domínio e Travas

| Operação / Regra | Pré-condição | Efeito | Trava (`Guardrail`) |
| :--- | :--- | :--- | :--- |
| `Payload POST` | Nome, cargo e setor preenchidos | Renderiza crachá formatado | Escapa HTML via `htmlspecialchars()` |
| `Nível de Acesso` | Seletor pré-definido | Aplica cor do nível correspondente | Evita injeção arbitrária de CSS |

## Como Executar (Deploy Local)

```powershell
php -S localhost:8000
```

<details>
<summary><strong>Comportamento Local Verificado</strong></summary>

```text
Abra http://localhost:8000/index.php (ou via Apache no XAMPP) para gerar crachás corporativos sanitizados.
```

</details>

> [!NOTE]
> **Escopo e Evolução:** Sem pacotes externos. Pode evoluir com QR Code de validação e consulta direta em banco MySQL.

<br/>

<div align="center">
  <a href="https://github.com/JohnathanWellPer/etec-desenvolvimento_de_sistemas">
    <img src="https://img.shields.io/badge/Return_to_ETEC_Root-D13239?style=for-the-badge&logo=github&logoColor=white" alt="Return_to_ETEC_Root" />
  </a>
  <a href="https://johnathanpereira.com.br/">
    <img src="https://img.shields.io/badge/Official_Portfolio-0044FF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Official Portfolio" />
  </a>
</div>
