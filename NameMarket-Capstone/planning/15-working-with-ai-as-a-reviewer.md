# Working with AI as a Reviewer

LearnBridge's plan came with prompts that ask AI to build each phase. This one deliberately doesn't. Reading code an AI wrote feels like learning and mostly isn't, the same trap as reading generated notes. Here AI is a senior colleague who reviews, explains and questions, while your hands write the code.

## Allowed

1. Explaining an error message, a library API, or a concept you've read about and still don't get.
2. Reviewing code you wrote, with the prompts below.
3. Suggesting test cases you missed (then you write the tests).
4. Comparing your design with Endless's code.
5. Writing boilerplate you have already written by hand at least once (a second DTO, a second migration).

## Not allowed

1. Writing a feature, a service, or a test suite for you.
2. "Fix this" without first explaining the bug to yourself.
3. Pasting a solution you can't explain line by line.

## Review prompts

Paste one of these with your code.

### After finishing a feature

```
Review this NestJS code as a strict senior backend engineer. Don't rewrite it. List, most serious first:
1. bugs and race conditions (what input or timing breaks it),
2. security problems,
3. missing validation or error codes,
4. missing test cases.
For each, point to the line and explain why, then let me fix it myself.
Context: phase N of planning/NN-phase-file.md, which you should read first.
```

### When a test fails and you don't know why

```
This test fails. Here are the test, the code it covers, and the output. Don't fix it. Ask me up to three questions that would help me find the cause myself, then give one hint if I'm still stuck.
```

### Comparing with Endless

```
Here is my implementation of <feature> and the Endless backend's version (D:\Akshat Endless\backend\backend\<path>). Compare them on correctness, edge cases and design. Tell me what theirs handles that mine doesn't and what mine handles that theirs doesn't. Don't suggest changes to their code.
```

### Before starting a phase

```
Read planning/NN-phase-file.md. Quiz me with five questions about the concepts in it. Don't give answers until I've tried.
```

## A rule for the whole project

If a commit contains code you can't explain without looking it up, revert it and write it again yourself. Slow is fine. Borrowed isn't.
