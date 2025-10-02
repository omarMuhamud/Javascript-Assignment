# Design Notes – Wireframes

## Home Screen
- Shows project title for orientation.
- Greets the student by name using JavaScript.
- Provides two clear call-to-actions:
  1. **Run Estimator** (main tool for calculating weekly budget).
  2. **Toggle Theme** (improves accessibility and personalization).

## Estimator Flow
- Uses prompts to collect simple inputs: days, transport cost, snacks, and snack price.
- This approach matches the course requirement (introductory JavaScript using prompts/alerts).
- Keeps the interaction simple and avoids complex forms.

## Summary Screen
- Outputs results in a `<pre>` block for readability (aligned values).
- Shows weekly transport, snacks, total, and a 10% savings suggestion.
- Reinforces learning by logging all results to the console for debugging.

## General Design Choices
- Wireframes are minimal to emphasize clarity and learning.
- Buttons and outputs are placed consistently so the flow feels natural.
- Accessibility: clear headings, readable text, sufficient contrast.
- Mobile-friendly: single-column layout with simple elements.
