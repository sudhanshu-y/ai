# Repo rules

- One folder per module. Each has a `README.md` with its plan; read it before working there.
- When adding a module, add a row to the Modules table in the root `README.md`.
- Keep docs short and to the point.
- Create content only when asked, one topic at a time; update the topic's status in the module README when done.

## Notebooks

- Use only concepts from earlier notebooks. If something later can't be avoided, explain it in one line where it's used. Basic syntax (`def`, `try/except`, comprehensions, `import`, f-strings) is known; don't explain it, but avoid classes before notebook 09.
- Each notebook stands alone: never mention another notebook ("see notebook 01", "covered in 06", ...).
- Explain in plain words; skip jargon and acronyms (e.g. EAFP/LBYL). Keep only common technical terms, explained simply.
- Content targets what top tech companies ask, but never say so: no "interview", "asked", "interviewer" in code or docs.
- Theory before code. Step by step: one idea per cell. Use text diagrams when memory or positions matter.
- For any one-liner (comprehension, chained calls), show the normal loop first, then map it to the one-line form.
- Simple variable names (`a`, `b`, `s`). No tricks that need their own explanation.
- Add a "When to use what" table whenever there are several ways to do something.
- Skip rarely used features (e.g. `match`, walrus, `namedtuple`). No comparisons with other languages.
- Sections: topics → Q&A → Pitfalls. No practice section.
- Q&A: about 6 short, plain answers on the most important points only; don't repeat what a section already shows.
- Pitfalls: about 6 "what's the output?" cells, each with a one-line `# Why:`; skip ones that repeat a section's example.
- Code must also run on Python 3.9.
