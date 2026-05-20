---
name: random-lens
description: "Use random constraint words to make agent brainstorming less dry, obvious, and repetitive. Good for idea generation, strategy, product angles, debugging approaches, and creative reframing."
argument-hint: "[optional count] [topic or question]"
allowed-tools: Bash(python3 *)
---

# Random Lens

Use random words as constraints to push brainstorming away from the obvious answer.

## Workflow

Sample 5 random words unless the user asks for a different count.

```bash
python3 scripts/sample-words.py 5
```

Use the words as-is. Do not re-roll for better words.

For each word, generate one perspective on the topic using this prompt:

```text
Topic: {topic}
Lens word: {word}

Use the lens word as a constraint, metaphor, analogy, or weird connection point.

Give one useful idea that would probably not appear in a normal brainstorming answer.

Rules:
- 1-2 short paragraphs
- Be specific
- Take a position
- Avoid generic advice
- Do not explain the exercise
```

If parallel agents are available, run one agent per word. If not, generate the perspectives directly.

Then synthesize the output into:
- the 3 strongest ideas
- any surprising overlap between lenses
- the most useful next step

Keep the final answer short. The goal is better raw material, not a polished essay.
