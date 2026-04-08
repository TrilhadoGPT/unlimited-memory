
# Unlimited Memory for AI (Claude / ChatGPT / Gemini)

## Complete guide: concept, how it works, and ready-to-use prompts

---

## 1. THE PROBLEM
AI models have **limited memory**. When analyzing many files (transcripts, emails, tickets, documents), they:
- forget what has already been analyzed,
- lose context,
- stop before finishing,
- or start hallucinating.

Even when they accept large files, **they don’t always read everything**.

---

## 2. THE SOLUTION (KEY IDEA)
The solution is **not to increase the model’s memory**, but to **externalize memory into files**.

In other words:
- the AI writes notes to local files;
- when its internal memory is reset,
- it reads those files and continues.

👉 Memory stops living in the chat and moves to the **disk**.

---

## 3. THE SYSTEM (OVERVIEW)
The system uses **4 components**:

1. **Data files** (transcripts, emails, tickets, etc.)
2. **context.md** → objective and rules
3. **todos.md** → progress checklist
4. **insights.md** → accumulated knowledge

The last three files together form the **unlimited memory**.

---

## 4. HOW THE CYCLE WORKS
1. The AI starts analyzing the files  
2. After each file:
   - updates `insights.md`
   - marks progress in `todos.md`
3. Before internal memory is compacted:
   - ensures `todos.md` is up to date
4. After any memory reset:
   - reads `context.md`
   - reads `todos.md`
5. Continues exactly where it stopped  
6. Repeats until everything is completed

---

## 5. REQUIRED TOOLS

### Recommended option
- **Claude Desktop (Code mode)**

⚠️ This method **does not work in a browser-only environment**.

---

## 6. STANDARD STRUCTURE (UNIVERSAL SKELETON)

### SETUP (done once)
- Create `context.md`
- Create `todos.md`
- Create `insights.md`

### WORK LOOP
- Update insights
- Update checklist
- Read context after resets

---

## 7. MASTER PROMPT (UNIVERSAL BASE)

```
I want you to analyze all files in this folder.

Objective:
[DESCRIBE CLEARLY WHAT YOU WANT TO EXTRACT]

If something is not relevant to this objective, ignore it.

BEFORE YOU START:
1. Create a markdown file called `context.md` containing:
   - the objective of this analysis
   - the criteria for what matters

2. Create a markdown file called `todos.md` to:
   - list all files in the folder
   - mark progress as each file is completed

3. Create a markdown file called `insights.md` that will be:
   - continuously updated after each analyzed file

WHILE YOU WORK:
- Update `insights.md` after each file
- Mark progress in `todos.md`
- Ensure `todos.md` is up to date before any memory compaction
- After any memory reset, first read `context.md` and `todos.md`

CONTINUOUS WORK:
- Work in a loop
- Do not stop until all files are completed
```
