<div align="center">
  <h1>TechRecycle Vision</h1>
  <p>
    <em>E-Waste Reverse Logistics &amp; Circular Tech Architecture — Capstone Vision Spec (ETEC · PTCC)</em><br>
    <em>Especificação de Arquitetura para Logística Reversa de Lixo Eletrônico — PTCC (ETEC · DS2)</em>
  </p>
  <p>
    <a href="https://www.markdownguide.org/"><img src="https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white" alt="Markdown" /></a>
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
| Bridge the gap between households/companies discarding e-waste and certified recycling points. | Apply **ETEC · PTCC** software engineering planning (actors, MVP scope, non-functional requirements). | Versioned `vision_document.md` defining clear system boundaries before implementation. |

## Problem &amp; Applied Theory

> Developed for **ETEC · Capstone Planning (PTCC)**, TechRecycle Vision defines the **product architecture, stakeholder workflows, and MVP scope** for a reverse-logistics platform connecting e-waste generators with certified collection centers.

## Architecture &amp; Tech X-Ray

| Module | Responsibility | Key Symbols |
| :--- | :--- | :--- |
| `vision_document.md` | Complete product vision, problem statement, actors, MVP scope, and technical constraints | `Vision Specification` |

<details>
<summary><strong>Tech X-Ray — Execution &amp; Component Flow (Mermaid)</strong></summary>

```mermaid
flowchart LR
    Citizen["Citizen / Donor"] --> Platform["TechRecycle Platform"]
    Company["Corporate Partner"] --> Platform
    Platform --> Collector["Certified Collection Point"]
```

</details>

## Operational Flow

```mermaid
flowchart TD
    Req["Register E-Waste Item"] --> Match["Match Nearby Certified Point"]
    Match --> Drop["Schedule Drop-off / Pickup"]
    Drop --> Trace["Confirm Disposal & Impact Record"]
```

## Domain Contract &amp; Guardrails

| Operation / Rule | Precondition | Effect | Guardrail |
| :--- | :--- | :--- | :--- |
| `MVP Scope Boundary` | Core actor flows defined | Focuses on discovery, scheduling, and traceability | Defers payment/gamification to post-MVP |

## How to Run (Local Deploy)

```powershell
Get-Content vision_document.md
```

<details>
<summary><strong>Verified Local Behavior</strong></summary>

```text
Structured Markdown specification ready for TCC implementation phase.
```

</details>

> [!NOTE]
> **Scope &amp; Evolution:** Planning artifact (`vision_document.md`). Next module phase transitions this spec into database modeling and web/API implementation.

<br/><hr/><br/>

<div id="portuguese"></div>

## Resumo de Engenharia

| 01 / Dor Operacional | 02 / Teoria Aplicada | 03 / Verificação e Qualidade |
| :--- | :--- | :--- |
| Conectar cidadãos e empresas que descartam eletrônicos a pontos certificados de reciclagem. | Aplicar planejamento de engenharia (**ETEC · PTCC**: atores, escopo MVP, requisitos e riscos). | Documento `vision_document.md` versionado definindo fronteiras antes da codificação. |

## Problema Real e Base Teórica

> Desenvolvido para **ETEC · Planejamento de TCC (PTCC)**, o TechRecycle Vision define a **arquitetura de produto, fluxos de atores e escopo MVP** de uma plataforma de logística reversa conectando geradores de lixo eletrônico a pontos certificados.

## Arquitetura &amp; Raio-X Técnico

| Módulo | Responsabilidade | Símbolos Principais |
| :--- | :--- | :--- |
| `vision_document.md` | Visão completa do produto, problema, atores, escopo MVP e restrições técnicas | `Especificação de Visão` |

<details>
<summary><strong>Raio-X Técnico — Fluxo de Execução e Componentes (Mermaid)</strong></summary>

```mermaid
flowchart LR
    Citizen["Cidadão / Doador"] --> Platform["Plataforma TechRecycle"]
    Company["Empresa Parceira"] --> Platform
    Platform --> Collector["Ponto de Coleta Certificado"]
```

</details>

## Fluxo Operacional

```mermaid
flowchart TD
    Req["Cadastrar Eletrônico"] --> Match["Localizar Ponto Certificado"]
    Match --> Drop["Agendar Entrega / Coleta"]
    Drop --> Trace["Confirmar Descarte e Registro"]
```

## Contrato de Domínio e Travas

| Operação / Regra | Pré-condição | Efeito | Trava (`Guardrail`) |
| :--- | :--- | :--- | :--- |
| `Fronteira do MVP` | Fluxos principais definidos | Foca em localização, agendamento e rastreabilidade | Posterga gamificação/pagamentos para pós-MVP |

## Como Executar (Deploy Local)

```powershell
Get-Content vision_document.md
```

<details>
<summary><strong>Comportamento Local Verificado</strong></summary>

```text
Especificação estruturada em Markdown pronta para a fase de implementação do TCC.
```

</details>

> [!NOTE]
> **Escopo e Evolução:** Artefato de planejamento (`vision_document.md`). A etapa seguinte converte esta especificação em modelagem de banco e implementação.

<br/>

<div align="center">
  <a href="https://github.com/JohnathanWellPer/etec-desenvolvimento_de_sistemas">
    <img src="https://img.shields.io/badge/Return_to_ETEC_Root-D13239?style=for-the-badge&logo=github&logoColor=white" alt="Return_to_ETEC_Root" />
  </a>
  <a href="https://johnathanpereira.com.br/">
    <img src="https://img.shields.io/badge/Official_Portfolio-0044FF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Official Portfolio" />
  </a>
</div>
