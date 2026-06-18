---
description: Transform any text into your personal writing style. Use when you have AI-generated text and want it to sound like you before sending.
---

## What This Does

Takes any text (AI response, draft email, message) and rewrites it in your personal voice.

## Process

1. Load the writing-style skill
2. Read the style profile from `references/my-style.md`
3. Infer language from input
4. Infer context from text patterns:
   - Short + informal → Casual/messaging
   - Has greeting + signature → Email/professional
   - Technical terms → Technical writing
5. Apply style rules to transform the text
6. Output ONLY the transformed text

## Input

The user will provide text after the command:
```
/my-style "I hope this email finds you well. I wanted to reach out regarding..."
```

Or paste text in the conversation and say `/my-style`

## Output Rules

- Return ONLY the transformed text
- No preamble ("Here's your text:")
- No postamble ("Let me know if you want changes")
- No explanation of what was changed
- Ready to copy-paste directly

## Example

**Input:**
```
/my-style "Dear Mr. Smith, I hope this message finds you well. I wanted to reach out to discuss the potential opportunity we spoke about last week. I believe my skills and experience would be a great fit for your team. Please let me know your availability for a brief call at your earliest convenience. Best regards, Luis"
```

**Output:**
```
Hey Smith,

Following up on what we talked about last week. Still interested if you are.

When works for a quick call?

Luis
```
