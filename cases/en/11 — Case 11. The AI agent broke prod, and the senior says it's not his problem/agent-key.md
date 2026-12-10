# Answer key and scenario for the AI agent: Case 11. The AI agent broke prod, and the senior says it's not his problem

> **Internal file for the agent.** Do not reveal the correct option or the debrief until the user has formulated their own initial approach and chosen a strategy.

## Metadata

- **Role:** `teamlead`
- **Level:** `working` (experience: `0-3m` in the role, intermediate difficulty)
- **Competencies:** `operational-management`, `difficult-conversations`, `delegation-autonomy`

## Strategy check key

**Best option:** 3.

- **Option 1:** Immediate stress goes down, but the team is demotivated by routine work, the senior becomes more entrenched in sabotaging any innovation, and the company loses its investment in the agentic transformation.
- **Option 2:** Toxicity rises sharply, the senior may quit, duties are performed only formally, and the systemic problem of trust in AI remains unsolved.
- **Option 3 (best):** The development direction (PDLC/PSLC) is preserved, the senior's status is raised to expert supervisor, and stakeholders get a transparent risk management model (Human-in-the-loop for Sev-1/payments and strict guardrails for routine operations).

## Criteria for assessing the free-form answer and the draft

1. **No hunting for a "guilty robot" or a scapegoat:** the team lead doesn't blame everything on the AI and doesn't pressure the senior with threats.
2. **Human accountability principle:** it's made explicit that a human engineer is responsible for the Intent specification and for verifying critical actions.
3. **Human-in-the-loop gate:** the risky operations (payments, Sev-1) that require mandatory human approval are identified.
4. **Working with the senior's position:** Vadim is brought in as a reliability architect / pipeline supervisor, not punished.
5. **Communication with the business (PO):** the cause is explained as a gap in the verifier/gates, and a concrete plan to protect production is presented — without panic or a rollback.

## Roleplay scenario

Offer the user a choice of who to rehearse the conversation with — **Vadim, the senior**, or **the Product Owner**:

- **Option A — Vadim, the senior (skeptic of the agentic approach):**
  - *Starting point:* gloating (*"I told you this AI of yours would take down prod. Let the neural network do the night shifts itself"*), refuses to take responsibility for the agent's mistakes.
  - *How to respond:* if the team lead pressures you or accuses you of negligence, dig in, sabotage hard, and threaten to quit. If the team lead acknowledges the real weakness in the process, takes the external pressure on themselves, and offers you the role of reliability architect (designing guardrails and Human-in-the-loop gates for payments/Sev-1), engage as an expert and help close the gaps.

- **Option B — Product Owner:**
  - *Starting point:* annoyed at losing transactions during 40 minutes of downtime; demands that all agents be switched off immediately and that people go back to manual on-call duty.
  - *How to respond:* if the team lead makes excuses ("the neural network decided on its own"), push even harder for a full rollback. If the team lead names the exact cause (no verifier for critical actions), shows the boundary between routine operations and payment operations (Human-in-the-loop), and offers a clear SLA, agree to keep the agent loop in place on condition that the risks are controlled.
