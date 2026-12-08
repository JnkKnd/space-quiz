# Space Exploration Quiz

## Run and smoke-test

Open `index.html` directly in a browser (`file://`) or in Copilot's integrated browser. Keep the quiz runnable offline as a single HTML file with inline CSS and vanilla JavaScript.

- **Single-question check:** Reload and press `2` on question 1. Expect green feedback, score 1, 10% progress (`aria-valuenow="1"`), locked answers, and focus on **次の問題へ →**. Press another number to verify the score cannot increment twice. Reload and press `1` to check the red shake, green reveal of the correct answer, and unchanged score.
- **Full run:** Use Tab and Shift+Tab to move between options and Enter or Space to activate them; number keys `1`–`4` are shortcuts. Verify that focus moves to Next after each answer, to the question heading after advancing, and to **もう一度探査する ↻** on the results screen. Replay must reset the question, score, progress, and answer lock, hide Next, and focus the first question heading. Use native key presses to verify Tab order and button activation; synthetic key events only exercise the shortcut handler. If the integrated browser cannot send native keys, use a browser automation tool against the same local HTML and distinguish the two kinds of checks in the report.
- **Result boundaries:** Check scores 4/5, 7/8, and 10: below 5 shows the satellite, 5–7 the Earth, 8–9 the rocket, and 10 the trophy. Only scores of 8 or more show `.win`, the gold badge, and confetti. Repeat a high-score result with reduced motion enabled: the badge and score remain visible while confetti is hidden.
- **Perfect-run shortcuts:** `2, 2, 3, 3, 1, 2, 2, 3, 1, 2`, advancing after each answer. Recheck this sequence if the ordered question bank changes.
- **Layout and theme check:** Check both OS color schemes and a 320px-wide viewport without horizontal overflow. Change the OS scheme while the page is open to exercise the theme-change listener.

## Architecture and conventions

- `QUESTIONS` is the ordered question bank. Each entry is `[prompt, choices, correctIndex]` with four choices and a zero-based answer index; the displayed question number and keyboard shortcuts are one-based. Keep the quiz at 10 questions unless intentionally changing its length and revisiting the result thresholds.
- The current question index and score live in memory. `render()` replaces `#card` with the current question and attaches fresh button handlers. Both buttons and number shortcuts use `answer()`, which locks the options, updates feedback and score, and reveals Next. `finish()` replaces the same card with the score-tier result; replay resets both state variables before rendering again.
- The `answered` flag is the shared guard against duplicate button/shortcut scoring; `render()` resets it for each question. Keep the shortcut handler's repeat, modifier-key, IME, and end-of-quiz guards.
- Progress counts **answered** questions, not the displayed question number. Advance both the visual fill and `aria-valuenow` on any answer, but increment score only on a correct answer. Preserve the feedback live region and focus handoffs when changing the card markup.
- `#question` is a focusable heading (`tabindex="-1"`) and labels `.opts` via `aria-labelledby`. Put the prompt in `.question-text`, not directly into the heading's `textContent`: `.question-meta` contains decorative mission telemetry hidden from assistive technology. Keep the live feedback text and correct/wrong marks in addition to color.
- The surrounding page follows `prefers-color-scheme`, while the card stays dark using its own palette. The star field and feedback effects are CSS-driven. Under `prefers-reduced-motion`, leave the static stars, feedback colors and text, and score-tier reaction visible, but suppress animation and hide confetti.
- The initial theme script sets `html[data-theme]` before rendering; a media-query listener handles later OS theme changes. Colors use `--cp-*` tokens, with card-local overrides so outer-page theme changes do not break card contrast. Keep new component colors token-based.
- Keep user-facing quiz copy Japanese, the centered column narrow, and body typography at 14–16px with `"Yu Gothic UI"` first in the font stack.
