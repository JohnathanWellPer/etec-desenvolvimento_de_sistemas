<div align="center">
  <h1>Binary String Parser</h1>
  <p>
    <em>ASCII / UTF-8 Text-to-Binary Bitwise Visualizer — Applied Data Representation (ETEC · TI1)</em><br>
    <em>Conversor e Visualizador Texto-Binário (ASCII/UTF-8) — Representação de Dados (ETEC · TI1)</em>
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
| Inspect exact 8-bit binary encoding of characters when debugging serialization or encodings. | Apply **ETEC · TI1** binary/ASCII representation concepts using `charCodeAt()` and 8-bit padding. | Real-time browser converter displaying byte-aligned binary output. |

## Problem &amp; Applied Theory

> Built upon **ETEC · Information Technology I**, Binary String Parser turns binary representation theory into a **real-time byte inspection tool** converting strings into padded 8-bit binary sequences.

## Architecture &amp; Tech X-Ray

| Module | Responsibility | Key Symbols |
| :--- | :--- | :--- |
| `index.html` | Text input and binary output display | `DOM structure` |
| `style.css` | Monospace byte-grid styling | `UI styles` |
| `script.js` | Character-to-8-bit binary conversion logic | `Bitwise / radix-2 parser` |

<details>
<summary><strong>Tech X-Ray — Execution &amp; Component Flow (Mermaid)</strong></summary>

```mermaid
flowchart LR
    Text["Input String"] --> Loop["charCodeAt() -> toString(2)"]
    Loop --> Pad["padStart(8, '0')"]
    Pad --> View["Byte-Aligned Output"]
```

</details>

## Operational Flow

```mermaid
flowchart TD
    Char["Read Character"] --> Code["Extract UTF-16/ASCII code point"]
    Code --> Bin["Convert to base-2 & pad to 8 bits"]
    Bin --> Join["Render space-separated bytes"]
```

## Domain Contract &amp; Guardrails

| Operation / Rule | Precondition | Effect | Guardrail |
| :--- | :--- | :--- | :--- |
| `Parse character` | Valid UTF-16 code unit | Outputs 8-bit zero-padded byte | Handles empty string cleanly |

## How to Run (Local Deploy)

```powershell
start index.html
```

<details>
<summary><strong>Verified Local Behavior</strong></summary>

```text
Converts arbitrary input text into space-separated 8-bit binary bytes in real time.
```

</details>

> [!NOTE]
> **Scope &amp; Evolution:** Zero external dependencies. Can be extended with reverse binary-to-text decoding and hex view.

<br/><hr/><br/>

<div id="portuguese"></div>

## Resumo de Engenharia

| 01 / Dor Operacional | 02 / Teoria Aplicada | 03 / Verificação e Qualidade |
| :--- | :--- | :--- |
| Inspecionar a codificação binária de 8 bits de caracteres ao depurar encodings. | Aplicar conceitos de representação binária/ASCII (**ETEC · TI1**) com `charCodeAt()` e padding de 8 bits. | Conversor instantâneo no navegador exibindo bytes alinhados. |

## Problema Real e Base Teórica

> Baseado em **ETEC · Tecnologia da Informação I**, o Binary String Parser transforma teoria de representação binária em um **inspetor de bytes em tempo real**, convertendo strings em sequências binárias alinhadas de 8 bits.

## Arquitetura &amp; Raio-X Técnico

| Módulo | Responsabilidade | Símbolos Principais |
| :--- | :--- | :--- |
| `index.html` | Entrada de texto e visor de saída binária | `Estrutura DOM` |
| `style.css` | Estilização monoespaçada para leitura de bytes | `Estilos UI` |
| `script.js` | Lógica de conversão de caractere para binário 8 bits | `Parser base 2` |

<details>
<summary><strong>Raio-X Técnico — Fluxo de Execução e Componentes (Mermaid)</strong></summary>

```mermaid
flowchart LR
    Text["Texto de Entrada"] --> Loop["charCodeAt() -> toString(2)"]
    Loop --> Pad["padStart(8, '0')"]
    Pad --> View["Saída Alinhada em Bytes"]
```

</details>

## Fluxo Operacional

```mermaid
flowchart TD
    Char["Ler Caractere"] --> Code["Extrair código ASCII/UTF-16"]
    Code --> Bin["Converter para base 2 e completar 8 bits"]
    Bin --> Join["Exibir bytes separados por espaço"]
```

## Contrato de Domínio e Travas

| Operação / Regra | Pré-condição | Efeito | Trava (`Guardrail`) |
| :--- | :--- | :--- | :--- |
| `Converter caractere` | Código UTF-16 válido | Gera byte de 8 bits com zero à esquerda | Trata string vazia sem erro |

## Como Executar (Deploy Local)

```powershell
start index.html
```

<details>
<summary><strong>Comportamento Local Verificado</strong></summary>

```text
Converte texto em tempo real para bytes binários de 8 bits separados por espaço.
```

</details>

> [!NOTE]
> **Escopo e Evolução:** Zero dependências externas. Pode evoluir com decodificação reversa binário->texto e visão hexadecimal.

<br/>

<div align="center">
  <a href="https://github.com/JohnathanWellPer/etec-desenvolvimento_de_sistemas">
    <img src="https://img.shields.io/badge/Return_to_ETEC_Root-D13239?style=for-the-badge&logo=github&logoColor=white" alt="Return_to_ETEC_Root" />
  </a>
  <a href="https://johnathanpereira.com.br/">
    <img src="https://img.shields.io/badge/Official_Portfolio-0044FF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Official Portfolio" />
  </a>
</div>
