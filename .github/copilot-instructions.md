# Space quiz

- Keep the quiz self-contained in `index.html`: HTML, CSS, JavaScript, and artwork are inline, and the page must work when opened directly as a file without a server or dependencies.
- Open `index.html` in a browser to run it. For a smoke check, answer both correctly and incorrectly, finish all ten questions, and restart; check the score, progress, feedback, results, and focus transitions.
- Quiz content lives in the `questions` array. Each entry has a question, four answers, a zero-based `correct` index, and a fact shown after answering. Keep the question count, progress bar's ARIA maximum, and results denominator consistent if the quiz length changes.
- `renderQuestion` builds answer buttons; `selectAnswer` locks the current question, updates score and completed-question progress, and reveals feedback; `showResults` switches views. Preserve the one-answer-per-question guard and reset state on restart.
- Preserve native buttons, the live feedback region, progress ARIA values, visible focus, and focus handoffs between answers, Next, and restart.
- Use the existing CSS variables and media queries for light/dark color schemes, narrow screens, and reduced motion. Correct and incorrect answers use distinct styles and animations.
