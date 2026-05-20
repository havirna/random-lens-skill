# Random Lens

Random Lens is a small agent skill for making brainstorming less dry and repetitive.

It samples random words, uses each one as a constraint or metaphor for the problem, then synthesizes the useful ideas. The randomness helps coding-focused agents escape the default habit of giving safe, obvious answers.

## Files

- `SKILL.md` contains the skill instructions.
- `scripts/sample-words.py` samples random words for the workflow.
- `.gitignore` excludes the downloaded dictionary file.

## Usage

Install or copy this folder into your agent skills directory, then invoke the skill with a topic:

```text
random-lens 5 ways to make onboarding feel less boring
```

The script downloads a public English word list on first use and saves it as `words.txt`.
