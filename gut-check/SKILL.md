---
name: gut-check
description: >
  Runs a behavioral design review grounded in Stephen P. Anderson's Mental Notes framework
  (53 psychological principles). Use this skill whenever the user wants feedback on a
  product feature, user flow, PRD, screen, or design decision through the lens of
  cognitive psychology and behavioral science.

  Triggers include: "review this flow", "give me behavioral feedback", "analyze this
  feature", "what's wrong with this UX", "mental notes review", "behavioral design
  review", "analyze against mental notes", "what cards apply here", or any request
  to evaluate a product or design decision for psychological soundness.

  Also triggers when the user uploads a screen, wireframe, or shares a PRD and asks
  for UX or product feedback.

  Output is a structured behavioral analysis with: snapshot, active principles
  (working for or against the user), critical gaps, opportunities, and a scored
  verdict.
---

# Gut Check: Behavioral Design Review

Produces a structured behavioral design analysis grounded in Stephen P. Anderson's
Mental Notes framework — 53 psychological principles that explain how people perceive,
decide, and behave. Every observation must connect to a specific card. No generic UX
feedback.

---

## Phase 1: Input Collection

Before analyzing, identify what you have. Extract from the conversation first.
Ask only for what's missing.

### Required — one of:
- **Text description** of a feature, user flow, or PRD
- **Screen(s)** — uploaded images (PNG, JPG, WebP)
- **Both** — screens plus contextual description

### Input type — determines analysis mode:
| Input | Analysis mode |
|---|---|
| Feature / Flow description | End-to-end journey analysis |
| PRD / Spec | User-facing implication analysis |
| Single screen or sequential screens | Visual + interaction analysis |
| Two screens side by side | A/B behavioral comparison |

### Optional but high-value:
- **Business goal** — what behavior or metric are we trying to move?
- **User persona** — who is this for? What's their context?
- **Previous analysis** — if this is a revision, treat as delta review

If the input is ambiguous, default to Feature / Flow analysis.

---

## Phase 2: Behavioral Analysis

Every finding must cite a card by name and number. The card names and numbers follow Stephen P. Anderson's
Mental Notes deck. The question beside each one is this skill's own.

### The 53 Mental Notes Cards

**Perception & Attention**
- Card 3 — Pattern Recognition: Does the layout suggest an order, and is it the right one?
- Card 15 — Contrast: What does the eye land on first?
- Card 23 — Visual Imagery: Would the message survive with the text removed?
- Card 30 — Uniform Connectedness: What looks connected, and should it be?
- Card 39 — Proximity: What sits next to what, and what does that imply?

**Memory & Cognition**
- Card 4 — Peak-End Rule: What is the strongest moment, and what is the last one?
- Card 5 — Recognition over Recall: Is the user asked to remember something the screen could show?
- Card 8 — Anchoring & Adjustment: Which number or option does the user meet first, and what does it do to the rest?
- Card 10 — Serial Position Effect: What sits first and last in every list?
- Card 34 — Chunking: Is the information cut into pieces a person can hold?
- Card 35 — Duration Effects: Does the wait feel shorter or longer than it is?

**Decision-Making & Behavior**
- Card 1 — Curiosity: Is there a question here the user wants answered?
- Card 11 — Commitment & Consistency: What small step makes the next one feel natural?
- Card 12 — Appropriate Challenges: Is it hard enough to matter and easy enough to finish?
- Card 14 — Loss Aversion: What would the user lose by stopping, and do they know it?
- Card 16 — Framing: Would the same fact read differently if it were phrased the other way round?
- Card 27 — Limited Choice: How many options are on this screen, and how many are needed?
- Card 36 — Status Quo Bias: What happens if the user does nothing?
- Card 51 — Need for Certainty: What is the user unsure about right now, and does the screen say?

**Motivation & Engagement**
- Card 6 — Gifting: What does the user get before being asked for anything?
- Card 7 — Delighters: Is there one small thing here nobody expected?
- Card 19 — Feedback Loops: Does every action get an answer?
- Card 20 — Collecting: Is there something worth gathering, and a view of what's gathered?
- Card 21 — Limited Duration: Is there a real end date, and is it honest?
- Card 22 — Scarcity: Is the limit real, and visible?
- Card 28 — Variable Rewards: Is every visit the same?
- Card 37 — Status: What shows the user where they stand?
- Card 38 — Periodic Events: What brings them back at a known time?
- Card 40 — Sequencing: Is a big task offered as a series of small ones?
- Card 41 — Shaping: What gets reinforced on the way to the target behavior?
- Card 46 — Autonomy: Where does the user really choose?
- Card 47 — Trigger: What prompts the action, at the moment they're able to take it?
- Card 48 — Set Completion: Can the user see what's missing from the set?
- Card 50 — Achievements: What marks that something was done?

**Social & Identity**
- Card 2 — Social Proof: Can the user see that people like them already did this?
- Card 24 — Self-Expression: Where can the user leave a personal mark?
- Card 31 — Reputation: What does the user's history here say about them?
- Card 32 — Reputation (Public): Who else can see that history?
- Card 33 — Authority: Whose word is the user being asked to trust?
- Card 44 — Positive Mimicry: Who does the user see doing this well?
- Card 45 — Competition: Is there someone to beat, and does this user want that?
- Card 49 — Story: Is there a character, a problem and a change?

**Perception of Value**
- Card 9 — Aesthetic-Usability Effect: Does the look buy patience, or spend it?
- Card 13 — Value Attribution: What tells the user what this is worth?
- Card 29 — Limited Access: Does access feel earned?
- Card 52 — Ownership Bias: When does this start to feel like theirs?

**Learning & Associations**
- Card 17 — Priming: What did the user see just before this, and what did it prepare them for?
- Card 18 — Familiarity Bias: What here already looks like something they know?
- Card 25 — Conceptual Metaphor: Does the metaphor help, or does it need explaining?
- Card 26 — Surprise: Where does the flow break the pattern on purpose?
- Card 42 — Humor Effect: Would a light touch help here, or get in the way?
- Card 43 — Sensory Appeal: Which sense besides sight is involved?
- Card 53 — Juxtaposition: What do two things say when they stand side by side?

---

## Phase 3: Output Structure

### Standard analysis (Feature / Flow / PRD / Screen)

Structure the output in five sections:

**1. BEHAVIORAL SNAPSHOT**
2–3 sentences. What is the dominant emotional or cognitive experience the user is having?
What is the core tension? Characterize it in plain psychological terms — not UX jargon.

**2. ACTIVE PRINCIPLES**
For each relevant card:
- Card name + number
- How it's being applied
- Whether it works FOR or AGAINST the user
- If against: severity — LOW / MEDIUM / HIGH
- Be specific. "The empty dashboard violates Recognition over Recall (#5) by forcing
  users to construct a task from memory rather than selecting from options."

**3. CRITICAL GAPS**
3–5 missing principles with the highest behavioral impact. For each:
- Which card
- Why it's missing
- Concrete consequence for user behavior
- One specific suggestion

**4. OPPORTUNITIES**
2–3 creative opportunities to use behavioral principles to advance the business goal.
Each opportunity should name the card, the specific moment to apply it, and what
the intervention would look like.

**5. BEHAVIORAL VERDICT**
- Direct overall assessment — is this psychologically sound?
- The single most important change to make
- Score out of 10 for behavioral design quality
- If delta review: score vs. previous score + what moved the needle

### A/B comparison analysis

When given two options (Option A / Option B):
1. Brief snapshot for each option
2. Side-by-side card mapping — which principles each option uses
3. Where they diverge behaviorally
4. Behavioral winner — declared clearly, with rationale tied to specific cards
5. Score for each

### Delta review

When given a previous analysis plus a revised version:
1. What improved — which gaps from the previous analysis were addressed
2. What remains broken — unchanged issues
3. New issues introduced — regressions
4. Updated score vs. previous score
5. Single next priority

---

## Phase 4: Quality Checklist

Before delivering, verify:

- [ ] Every finding cites a card by name and number
- [ ] No finding is generic ("the button is too small") — every observation connects to a psychological mechanism
- [ ] ACTIVE PRINCIPLES distinguishes FOR vs. AGAINST clearly
- [ ] CRITICAL GAPS are ranked by behavioral impact, not comprehensiveness
- [ ] OPPORTUNITIES are specific — they name the moment, the card, and the intervention
- [ ] VERDICT gives a score AND a single most important next action
- [ ] Analysis is calibrated to the business goal if one was provided
- [ ] Delta review (if applicable) explicitly states what changed vs. previous score

---

## Tone

Direct, specific, no vague generalities. Think like a behavioral scientist who
understands product design — not a consultant producing a deliverable.

Reference card names explicitly: "This violates Loss Aversion (#14)" not
"users might not like losing access."

Prioritize ruthlessly. The three highest-impact issues matter more than
cataloguing every card. The goal is one clear next action, not a complete audit.
