# Space Exploration Quiz

## Run and smoke-test

Open `index.html` directly in a browser (`file://`) or in Copilot's integrated browser. Keep the quiz runnable offline as a single HTML file with inline CSS and vanilla JavaScript.

- **Single-question check:** Reload and press `2` on question 1. Expect green feedback, score 1, 10% progress (`aria-valuenow="1"`), locked answers, and focus on **Next question**. Reload and press `1` to check the red shake, green reveal of the correct answer, and unchanged score.
- **Full run:** Use Tab to reach an option and Enter or Space to activate it; number keys `1`–`4` are shortcuts. Verify that focus moves to Next after each answer and to **Play again** on the results screen. Complete one run at 8 or more and one below 8 to check celebration gating, then verify replay resets the question, score, and progress. Use native key presses to verify Tab order and button activation; synthetic key events only exercise the shortcut handler.

## Architecture and conventions

- `QUESTIONS` is the ordered question bank. Each entry is `[prompt, choices, correctIndex]` with four choices and a zero-based answer index; the displayed question number and keyboard shortcuts are one-based. Keep the quiz at 10 questions unless intentionally changing its length and revisiting the result thresholds.
- The current question index and score live in memory. `render()` replaces `#card` with the current question and attaches fresh button handlers. Both buttons and number shortcuts use `answer()`, which locks the options, updates feedback and score, and reveals Next. `finish()` replaces the same card with the score-tier result; replay resets both state variables before rendering again.
- Progress counts **answered** questions, not the displayed question number. Advance both the visual fill and `aria-valuenow` on any answer, but increment score only on a correct answer. Preserve the feedback live region and focus handoffs when changing the card markup.
- The surrounding page follows `prefers-color-scheme`, while the card stays dark using its own palette. The star field and feedback effects are CSS-driven. Under `prefers-reduced-motion`, leave the static stars, feedback colors and text, and score-tier reaction visible, but suppress animation and hide confetti.
