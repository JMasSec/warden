# Threat model: Warden v0 (as planned)

<!--
  docs/threat-models/warden-v0.md

  This one is yours to write. The comments below are prompts built from the
  four questions in the OWASP Threat Modeling Cheat Sheet. They are not
  answers. Replace each prompt with your own thinking, then delete it.

  A first version can be short. You'll revise it every phase as Warden
  grows, and later your Phase 6 threat-model agent is scored against it.
-->

| | |
|---|---|
| Version | v0: design, before any code |
| Author | JMasSec |
| Date | |
| Reviewed in PR | |

## 1. What are we working on?

<!--
  Describe Warden as planned, from the architecture section of your plan.
  - The components, and what each one does.
  - A data-flow diagram: boxes for components and data stores, arrows for
    data, dashed lines for trust boundaries. GitHub renders Mermaid
    diagrams written in a ```mermaid code block.
  - The assets: what would an attacker want from Warden?
  - The actors: who and what talks to Warden, and what each may do.
  - Your assumptions, such as where it runs and who can reach it.
-->

## 2. What can go wrong?

<!--
  Take each component and each trust boundary through STRIDE:
  Spoofing, Tampering, Repudiation, Information disclosure,
  Denial of service, Elevation of privilege.
  A table works well: ID | Component or flow | STRIDE | Threat | Impact.
  Give each threat an ID (T1, T2, ...) so the next section and your
  tests can refer to it.
-->

## 3. What are we going to do about it?

<!--
  For each threat ID: mitigate, eliminate, transfer or accept it, and say why.
  Name the control and when it lands (which phase or issue).
  Every accepted risk gets a one-line reason.
-->

## 4. Did we do a good job?

<!--
  How will you know each mitigation works: a test, a scanner rule, a manual
  check? What did you leave out on purpose? What will you revisit in the
  next version of this model, and when?
-->
