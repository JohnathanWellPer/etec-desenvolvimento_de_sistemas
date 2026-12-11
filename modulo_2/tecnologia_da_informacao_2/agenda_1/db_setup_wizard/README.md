<div align="center">
  <h1>DB Setup Wizard</h1>
  <p>
    <em>Automated MySQL Schema Provisioning Interface — Applied Databases &amp; PHP (ETEC · TI2)</em><br>
    <em>Interface Automatizada de Provisionamento MySQL — Banco de Dados e PHP (ETEC · TI2)</em>
  </p>
  <p>
    <a href="https://www.php.net/docs.php"><img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP" /></a>
    <a href="https://dev.mysql.com/doc/"><img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" /></a>
    <a href="https://www.apachefriends.org/"><img src="https://img.shields.io/badge/XAMPP-FB7A24?style=for-the-badge&logo=xampp&logoColor=white" alt="XAMPP" /></a>
    <a href="https://developer.mozilla.org/docs/Web/HTML"><img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" /></a>
    <a href="https://developer.mozilla.org/docs/Web/CSS"><img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" /></a>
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
| Eliminate repetitive manual SQL setup and cryptic connection errors in local environments. | Apply **ETEC · TI2** relational DDL provisioning (`CREATE DATABASE IF NOT EXISTS`) with `try...catch`. | Tested on XAMPP Apache + MySQL providing instant visual connection and schema feedback. |

## Problem &amp; Applied Theory

> Turning **ETEC · Information Technology II** into an infrastructure helper, DB Setup Wizard automates **local MySQL database provisioning via PHP**, wrapping `mysqli`/`PDO` connection and DDL execution in defensive `try...catch` blocks.

## Architecture &amp; Tech X-Ray

| Module | Responsibility | Key Symbols |
| :--- | :--- | :--- |
| `index.php` | PHP MySQL connector, idempotent DDL runner, and operator status UI | `try...catch + DDL setup` |

<details>
<summary><strong>Tech X-Ray — Execution &amp; Component Flow (Mermaid)</strong></summary>

```mermaid
flowchart LR
    UI["Wizard Trigger"] --> Conn["PHP MySQL Connection"]
    Conn --> DDL["CREATE DATABASE IF NOT EXISTS"]
    DDL --> Status["Success / Error Feedback"]
```

</details>

## Operational Flow

```mermaid
flowchart TD
    Start["Run Setup"] --> TryConn{"MySQL reachable?"}
    TryConn -- No --> Catch["Catch Exception & display safe error"]
    TryConn -- Yes --> Exec["Execute idempotent DDL"]
    Exec --> Done["Report database ready"]
```

## Domain Contract &amp; Guardrails

| Operation / Rule | Precondition | Effect | Guardrail |
| :--- | :--- | :--- | :--- |
| `Database Connection` | Local MySQL service running | Establishes authenticated handle | Catches connection failure via `try...catch` |
| `Schema Provisioning` | Valid DB identifier | Runs `CREATE DATABASE IF NOT EXISTS` | Idempotent — safe to re-run |

## How to Run (Local Deploy)

```powershell
php -S localhost:8000
```

<details>
<summary><strong>Verified Local Behavior</strong></summary>

```text
Start XAMPP MySQL and open http://localhost:8000/index.php to provision the local schema.
```

</details>

> [!NOTE]
> **Scope &amp; Evolution:** Designed for local XAMPP development. Production evolution moves credentials to `.env` and adds migration versioning.

<br/><hr/><br/>

<div id="portuguese"></div>

## Resumo de Engenharia

| 01 / Dor Operacional | 02 / Teoria Aplicada | 03 / Verificação e Qualidade |
| :--- | :--- | :--- |
| Eliminar criação manual repetitiva de bancos e erros opacos de conexão em ambiente local. | Aplicar **ETEC · TI2** com DDL relacional (`CREATE DATABASE IF NOT EXISTS`) e blocos `try...catch`. | Validado em XAMPP Apache + MySQL com retorno visual imediato de conexão e schema. |

## Problema Real e Base Teórica

> Transformando **ETEC · Tecnologia da Informação II** em utilitário de infraestrutura, o DB Setup Wizard automatiza o **provisionamento local de bancos MySQL via PHP**, protegendo conexão e execução DDL com blocos defensivos `try...catch`.

## Arquitetura &amp; Raio-X Técnico

| Módulo | Responsabilidade | Símbolos Principais |
| :--- | :--- | :--- |
| `index.php` | Conector PHP/MySQL, executor DDL idempotente e painel de status | `try...catch + DDL setup` |

<details>
<summary><strong>Raio-X Técnico — Fluxo de Execução e Componentes (Mermaid)</strong></summary>

```mermaid
flowchart LR
    UI["Gatilho Wizard"] --> Conn["Conexão PHP MySQL"]
    Conn --> DDL["CREATE DATABASE IF NOT EXISTS"]
    DDL --> Status["Retorno Sucesso / Erro"]
```

</details>

## Fluxo Operacional

```mermaid
flowchart TD
    Start["Iniciar Setup"] --> TryConn{"MySQL acessível?"}
    TryConn -- Não --> Catch["Capturar exceção e exibir erro seguro"]
    TryConn -- Sim --> Exec["Executar DDL idempotente"]
    Exec --> Done["Confirmar banco pronto"]
```

## Contrato de Domínio e Travas

| Operação / Regra | Pré-condição | Efeito | Trava (`Guardrail`) |
| :--- | :--- | :--- | :--- |
| `Conexão com Banco` | Serviço MySQL ativo | Abre sessão autenticada | Captura falhas com `try...catch` |
| `Provisionamento DDL` | Nome de banco válido | Executa `CREATE DATABASE IF NOT EXISTS` | Idempotente — seguro para reexecutar |

## Como Executar (Deploy Local)

```powershell
php -S localhost:8000
```

<details>
<summary><strong>Comportamento Local Verificado</strong></summary>

```text
Inicie o MySQL no XAMPP e acesse http://localhost:8000/index.php para provisionar o banco local.
```

</details>

> [!NOTE]
> **Escopo e Evolução:** Projetado para desenvolvimento local no XAMPP. Evolução para produção move credenciais para `.env` e versiona migrações.

<br/>

<div align="center">
  <a href="https://github.com/JohnathanWellPer/etec-desenvolvimento_de_sistemas">
    <img src="https://img.shields.io/badge/Return_to_ETEC_Root-D13239?style=for-the-badge&logo=github&logoColor=white" alt="Return_to_ETEC_Root" />
  </a>
  <a href="https://johnathanpereira.com.br/">
    <img src="https://img.shields.io/badge/Official_Portfolio-0044FF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Official Portfolio" />
  </a>
</div>
