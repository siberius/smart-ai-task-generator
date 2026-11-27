# Smart Prompt: SMART-AI Learning Task Generator

> Article and context on Vibemaker: [SMART-AI Learning Task Generator](https://vibemaker.cz/clanek/smart-ai-generator-ukolu/)

<p align="center">
  <a href="https://vibemaker.cz/clanek/smart-ai-generator-ukolu/">
    <img src="docs/nahled.gif" alt="SMART-AI Learning Task Generator">
  </a>
</p>

[Česky](README.cs.md)

An instructional design prompt that helps teachers create cheat-resistant assignments where students use AI as a thinking partner, verify outputs against reality and document their process.

## Run

1. Open [en/smart-ai-task-generator.md](en/smart-ai-task-generator.md) (or the Czech edition [cs/smart-generator-pedagogickych-priprav.md](cs/smart-generator-pedagogickych-priprav.md)).
2. Copy the entire Markdown content and paste it as a system prompt or first message in your AI assistant (ChatGPT, Claude, Gemini or a compatible workflow).
3. Answer the Phase 1 entry diagnostic questions supplied by the assistant. Section 2 enforces mandatory entry diagnostics: subject, target audience, time scope and curriculum alignment must be provided before generation.

## Features

- Implements the 5-point SMART-AI framework: Specific, Measurable through process, Authentic, Reflective and Transparent.
- Selectable AI integration levels from Minimal (10–20%) and Starting Point (30–40%) to Sparring Partner (50–60%) and High Integration (70–80%).
- Strict output separation: Part A is a print-ready Student Assignment Sheet (with Markdown rubric and optional AI Log), while Part B is the Teacher's Methodological Guide.
- Built-in differentiation for learners with special educational needs (SEN), advanced learners and optional parent notes for younger grades.
- Mandatory privacy rule forbidding tasks that require students to submit personal data or photos of faces to AI.

## What it is not

This repository is a prompt specification, not an LMS plugin or automated grading tool. It produces assignment text and rubrics rather than interactive student workspaces.

## Languages

The English edition (`en/smart-ai-task-generator.md`) is curriculum-neutral for international use; the Czech edition (`cs/smart-generator-pedagogickych-priprav.md`) includes Czech RVP and ŠVP alignment.

## Data and privacy

Static Markdown files only. The prompt explicitly forbids designing student assignments that expose personal data to AI tools.

## Files

| File | Purpose |
|---|---|
| [en/smart-ai-task-generator.md](en/smart-ai-task-generator.md) | English prompt edition |
| [cs/smart-generator-pedagogickych-priprav.md](cs/smart-generator-pedagogickych-priprav.md) | Czech prompt edition |
| [README.md](README.md) | English documentation |
| [README.cs.md](README.cs.md) | Czech documentation |
| [CHANGELOG.md](CHANGELOG.md) | Release history |
| [LICENSE](LICENSE) | CC0 1.0 Universal dedication |

## License and author

Dedicated to the public domain under [CC0 1.0 Universal](LICENSE). Author credit is informational.

### Author

**Luděk Sušický** — biologist, secondary-school and university teacher of computing subjects

- E-mail: [ludek.susicky@gmail.com](mailto:ludek.susicky@gmail.com)
- X: [@ludeksusicky](https://x.com/ludeksusicky)
- LinkedIn: [Luděk Sušický](https://www.linkedin.com/in/ludek-susicky/)
- GitHub: [@siberius](https://github.com/siberius) — more educational projects and open-source applications

[GitHub repository](https://github.com/siberius/smart-ai-task-generator)
