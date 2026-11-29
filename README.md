# AI Agent Job Redesign Coach

[![Live simulator](https://img.shields.io/badge/Live_Simulator-GitHub_Pages-0B6E75?style=for-the-badge)](https://alfredang.github.io/AICoaching/)
[![Presentation](https://img.shields.io/badge/Presentation-PPTX-092F57?style=for-the-badge)](presentation/Dr-Alfred-Work-Redesign-for-Managing-AI-Agents.pptx)
[![License](https://img.shields.io/badge/Use-Training_Demo-F4B942?style=for-the-badge)](#responsible-use)

A practical coaching simulator and 10-minute presentation for helping managers redesign jobs when AI agents enter the workflow.

[Open the live simulator](https://alfredang.github.io/AICoaching/) · [Download the PowerPoint](presentation/Dr-Alfred-Work-Redesign-for-Managing-AI-Agents.pptx) · [View the presentation PDF](presentation/Dr-Alfred-Work-Redesign-for-Managing-AI-Agents.pdf)

## Screenshot

![AI Agent Job Redesign Coach home screen](screenshot.png)

## Why this exists

AI adoption can fail even when the technology works. Employees may fear job loss, loss of professional identity, reduced control, or being blamed for an agent's mistakes. The simulator lets managers practise the human side of adoption before holding a real conversation.

The coaching pattern is simple:

1. Hear and validate the concern.
2. Explore the employee's reality and strengths.
3. Co-create a concrete human role around the agent.
4. Agree a safe, supported experiment.

## Six coaching scenarios

| Person | Role | Coaching tension | Possible redesigned ownership |
|---|---|---|---|
| Sarah | Marketing Executive | Fear and work identity | Campaign direction, brand quality and final approval |
| David | Customer Service Officer | Anger and betrayal | Escalations, bot knowledge and answer quality |
| Mei Ling | Data Analyst | Anxiety and withdrawal | Data validation, output audit and stakeholder interpretation |
| Arjun | Software Developer | Scepticism and professional pride | Architecture, code review, tests and security gates |
| Aisha | Web Operations Executive | Control and accountability | Release control, exceptions, rollback and web quality |
| Farah | HR Executive | Ethics and human purpose | Bias review, policy guardrails, appeals and human decisions |

## How the simulator works

- **Demo mode:** works immediately in the browser with a local coaching script and no external API calls.
- **AI modes:** optional **OpenAI (GPT-6.2 Sol, `gpt-6.2-sol`)**, **MiniMax (M3.1 Flash, `MiniMax-M3.1-Flash`)**, **Anthropic Claude (Haiku 5.5, `claude-haiku-5-5`, or Sonnet 5.5, `claude-sonnet-5-5`; both share one Anthropic key)** or **Google Gemini (4 Hydrogen, `gemini-4-hydrogen`)** conversations using a user-supplied training key. Each provider keeps its own key slot, so you can save an Anthropic key alongside an OpenAI one. **Save key** checks the key straight away with a tiny request to the selected model, and **Test key** re-checks it at any time, so a bad key, a missing model permission or a blocked connection shows up before the role-play starts. Claude is called straight from the browser (Messages API, `anthropic-dangerous-direct-browser-access` header); Gemini is called the same way (Gemini API `generateContent`, `x-goog-api-key` header, AI Studio key); there is no backend.
- **Feedback:** scores the manager's turns against Goal, Reality, Options, Will, Empathy, and Job-redesign concreteness.
- **Responsive:** designed for desktop, tablet and phone workshops.

API keys entered in AI mode are kept only in the current browser tab and are cleared when the tab closes. Never use a production key.

## AI Agent Security Lab

**Live:** https://alfredang.github.io/AICoaching/security/

Five hands-on labs on the risks that come with AI agents, set at Meridian Services (fictitious). Learners attack the agent first, then switch on one defence at a time:

| Lab | The attack | The defence that holds |
|---|---|---|
| 1 Prompt injection | Instructions hidden in an email the triage agent reads | Permission control and human approval, checked in code |
| 2 Jailbreak | Role-play, "test mode", step-by-step pressure, fake authority in the chat | A hard refund cap and an output check, outside the model |
| 3 Data leakage | A coordinator pastes a ticket with an NRIC and phone number into an outside AI tool | Mask personal data before it leaves; approved tool only |
| 4 Shadow AI | Six workplace situations to sort | Ask, approve fast, one-page policy |
| 5 Bias and blame | Two identical faults, different client tiers | Paired-case test, hide the tier, a named DRI |

Each lab marks whether a defence lives **in the prompt** (helps, can be talked around) or **in code** (holds even when the model is fooled). Live mode calls Anthropic Claude Haiku 5.5 from the browser with the learner's own key (kept in session storage, sent only to api.anthropic.com); without a key the labs run in demo mode with scripted agent behaviour. Source: `role-play-simulator/security/index.html`.

## Presentation

The visual 10-slide deck is designed for Dr Alfred Ang's CoP@Makerspace practitioner sharing on 27 August 2026. It includes timed speaker notes and a QR code to the live simulator.

The evidence-led business pitch is:

1. **Business case:** AI agents move fast; work design must catch up.
2. **Why now:** more than 12,000 agents created by Singapore public healthcare professionals.
3. **Stakes:** WEF creation, displacement and employer-response data.
4. **Operating model:** accountable human gates around agent-supported delivery.
5. **Problem:** adoption debt when roles lag behind deployment.
6. **Solution:** an explicit Human Owner role with five decision rights.
7. **Intervention:** GROW coaching that turns resistance into design input.
8. **Product:** six-scenario coaching simulator with no-key demo mode.
9. **Worked example:** Sarah moves from threatened doer to AI-augmented marketing lead.
10. **Ask:** pilot one role for two weeks and measure cycle time, defects, exceptions and role confidence.

Primary sources include the [Singapore Ministry of Health HIMSS26 APAC speech](https://www.moh.gov.sg/newsroom/speech-by-mr-tan-kiat-how--senior-minister-of-state--ministry-of-digital-development-and-information---ministry-of-health--at-himss26-apac-health-conference-and-exhibition--24-august-2026/) and the [World Economic Forum Future of Jobs Report 2025](https://www.weforum.org/publications/the-future-of-jobs-report-2025/).

## Project structure

```text
.
├── role-play-simulator/
│   └── index.html
├── presentation/
│   ├── Dr-Alfred-Work-Redesign-for-Managing-AI-Agents.pptx
│   └── Dr-Alfred-Work-Redesign-for-Managing-AI-Agents.pdf
├── .github/workflows/deploy-pages.yml
├── pitch_data.json
├── screenshot.png
└── README.md
```

## Run locally

The simulator is a single static HTML file with no build step:

```bash
python3 -m http.server 8000 --directory role-play-simulator
```

Then open `http://localhost:8000`.

## Responsible use

- All scenarios are fictional and intended for manager-development practice.
- Do not enter real employee, applicant, client or confidential company data.
- AI feedback is developmental, not an employment assessment.
- Keep consequential employment and release decisions under accountable human control.

## Credits

Created by Dr Alfred Ang for Tertiary Infotech Academy Pte Ltd.

Powered by [Tertiary Infotech Academy Pte Ltd](https://www.tertiaryinfotech.com/).
