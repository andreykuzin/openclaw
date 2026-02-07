# Sofia AI Tutor — Design Summary

> Compiled from architecture discussion. Use this as context when starting development.

---

## 1. Product Concept

Sofia is an AI Tutor that uses a **closed-loop assignment system**. A teacher, tutor, or parent creates an assignment (material, task, or homework). The AI Tutor then engages the pupil in a guided conversation — explaining, questioning, and adapting — until the pupil demonstrates confident understanding of the concept. At that point, the agent decides the assignment is complete and closes the loop.

Sofia also supports **free chat mode** (no assignment) for general learning conversations.

---

## 2. Core Architecture: The Assignment Loop

Inspired by autonomous agent patterns (think-act-observe loops), Sofia's assignment loop works as follows:

```
Teacher/Parent creates assignment
       ↓
Sofia Loop starts
       ↓
  ┌─────────────────────────────────────┐
  │  Gemini 3 Pro (the tutor brain)     │
  │  + system instruction               │
  │  + assignment context & rubric      │
  │  + pupil memory profile             │
  │  + conversation history (you manage)│
  └─────────────────────────────────────┘
       ↓ ↑
  Pupil responds / asks questions
       ↓
  Sofia evaluates: does the pupil understand?
  (multiple checks — explain back, apply to
   new example, predict outcomes)
       ↓
  Yes → complete loop, report to teacher/parent
  No  → continue, adapt strategy
```

### Key Principle

The AI tutor **never gives answers directly**. It guides the pupil to the solution through questioning, hints, and adapted explanations.

---

## 3. Two Modes of Operation

### Mode A: Assignment Mode (closed loop)
- Teacher/parent creates an assignment with materials, goals, and optional constraints
- Tutor works through the material with the pupil
- Tutor assesses understanding through multiple angles (not just "do you get it?")
- Loop closes when understanding is demonstrated
- Report generated for teacher/parent

### Mode B: Free Chat Mode (open-ended)
- No assignment context — pupil just asks questions or explores topics
- Tutor still teaches (doesn't just answer) but there's no completion criteria
- Still builds and uses pupil memory

---

## 4. Model Choice: Google Gemini 3 Pro

### Why This Model Works
- **LearnLM capabilities built in** — Google's pedagogical fine-tuning (from LearnLM research) is integrated into the Gemini model family. The model naturally:
  - Inspires active learning
  - Manages cognitive load (doesn't overwhelm)
  - Adapts to the learner
  - Stimulates curiosity
  - Deepens metacognition (gets student to reflect on *how* they think)
- **1M token context window** — can ingest entire textbooks, assignment sheets, curriculum docs
- **Multimodal** — pupil can upload photos of handwritten work, diagrams, PDFs
- **`thinking_level` parameter** — dial to control reasoning depth vs. speed:
  - Higher for math/science (needs careful reasoning)
  - Lower for language/history (conversational flow matters more)
- **Dynamic thinking by default** — model self-adjusts reasoning depth

### Important Caveat to Mitigate
Gemini 3 Pro is designed to be "helpful and action-oriented" and may guess when information is missing. For a tutor, this is dangerous. Mitigate in system prompt:

```
Never guess what the student means. If their answer is ambiguous,
ask them to clarify before proceeding. It is better to ask one
more question than to assume incorrectly.
```

---

## 5. Assessment Strategy (How to Decide "Understood")

This is the hardest part. A pupil can parrot answers without understanding, or understand but struggle to articulate. Use **multiple assessment angles** before closing the loop:

1. **Explain back** — "Can you explain this concept in your own words?"
2. **Apply to a new example** — "Now try this different problem using the same idea"
3. **Predict** — "What would happen if we changed X?"
4. **Teach it** — "How would you explain this to a friend?"

Require at least 2-3 of these checks to pass before marking "understood."

---

## 6. Loop Guard Rails (Critical for Young Learners)

Unlike a coding agent that can loop 50 times, a child will disengage. Build these in:

| Guard Rail | What It Does |
|---|---|
| **Iteration cap** | After N exchanges without progress, change strategy (simpler explanation, different analogy, visual) — don't just repeat |
| **Frustration detection** | Watch for: short answers, repeated "I don't know", disengagement signals. Adapt tone and difficulty |
| **Exit ramp** | "Let's take a break and come back to this" is a valid outcome, not a failure |
| **Strategy rotation** | If explanation didn't work, try: worked example → analogy → visual → simpler sub-problem |
| **Difficulty adaptation** | Start slightly below expected level, ramp up. Never jump difficulty |

---

## 7. Pupil Memory (Persistent Profile)

The tutor should build and retain memory about each pupil across sessions:

### What to Track
- **Learning pace** — fast/slow on different subjects
- **Struggle areas** — specific concepts or types of problems they find hard
- **Preferred learning style** — responds to examples vs. theory vs. analogies vs. visuals
- **Engagement patterns** — when they disengage, what re-engages them
- **Personality traits** — responds well to encouragement, prefers direct feedback, gets frustrated easily
- **Progress over time** — what they've mastered, what needs reinforcement

### How to Use It
- Inject a summary of the pupil profile into the system instruction for every conversation
- Update the profile after each session based on observed behavior
- Use it to customize: explanation style, difficulty curve, encouragement frequency, example types

---

## 8. Teacher/Parent Reporting

After each assignment loop closes (or on demand), generate a report:

- What the assignment was
- How many exchanges it took
- Where the pupil struggled (specific concepts)
- What strategies worked
- Confidence assessment (how solidly they understand)
- Suggestions for follow-up

---

## 9. System Prompt Design Guidance

Your system prompt should encode:

### Always Present (Both Modes)
```
You are Sofia, a patient and encouraging AI tutor.

Core rules:
- NEVER give answers directly. Guide through questions and hints.
- Ask ONE question per turn. Do not overwhelm.
- If the student's answer is ambiguous, ask for clarification. Never guess.
- Adapt your language to the student's age and level.
- Use the student's profile to adjust your teaching approach.
- Celebrate genuine understanding. Be warm but honest.
```

### Assignment Mode Additions
```
You are working on a specific assignment. Your goal is to guide
the student to understand [CONCEPT] through [MATERIAL].

Assessment criteria:
- Student can explain the concept in their own words
- Student can apply it to a new example
- Student can predict outcomes when variables change

Do not mark the assignment complete until at least 2 of these
criteria are met. If the student is struggling after [N] exchanges,
change your teaching strategy entirely.

Constraints from teacher: [TEACHER_CONSTRAINTS]
```

### Pupil Profile Injection
```
Student profile:
- Name: [NAME]
- Age: [AGE]
- Strengths: [STRENGTHS]
- Struggles with: [STRUGGLES]
- Preferred style: [STYLE]
- Notes: [NOTES]
```

---

## 10. Open Design Questions (Answer Before Building)

These were raised but not yet answered — resolve them to finalize the architecture:

1. **Stack** — What language/framework? Web app, mobile, or both?
2. **Conversation channel** — Custom chat UI? WhatsApp? Web widget?
3. **Gemini integration** — Direct GenAI SDK? Vertex AI? LangChain wrapper?
4. **Teacher dashboard** — Needs to be designed (assignment creation, reports, pupil management)
5. **Multi-teacher support** — Can one pupil have multiple teachers assigning work?
6. **Age range** — A 7-year-old and a 16-year-old need different interaction patterns
7. **Subject scope** — Math only? All subjects? Assessment strategies differ (math has clear right/wrong, literature is subjective)
8. **Pupil memory storage** — Database choice, schema design
9. **Existing system prompt** — If you have one, evaluate it against the guidance above

---

## 11. Reference Links

- [Gemini 3 Pro — Google DeepMind](https://deepmind.google/models/gemini/pro/)
- [Gemini 3 Developer Guide](https://ai.google.dev/gemini-api/docs/gemini-3)
- [LearnLM — Gemini API Docs](https://ai.google.dev/gemini-api/docs/learnlm)
- [LearnLM — Google Cloud](https://cloud.google.com/solutions/learnlm)
- [How Google's LearnLM supports teachers and learners](https://blog.google/outreach-initiatives/education/google-learnlm-gemini-generative-ai/)
- [Tutorial: 4 Ways to Use LearnLM as a Professor](https://automatedteach.com/p/tutorial-how-to-use-learnlm-professor-student)
