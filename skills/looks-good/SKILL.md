---
name: looks-good
description: UI and UX polish. Use when the user selects "looks-good" or asks for this kind of improvement.
---

# UI and UX polish

1. Read the project first. Report each item below as done, missing or not needed (with the reason).
2. Show a short plan and wait for the user's approval.
3. Implement one item at a time, reusing what the project already has. Test after each.
4. Never delete data, deploy, or change paid infrastructure without asking.
5. End with what changed, what was skipped and any manual steps.

## Checklist
1. Add skeleton loaders that match the final layout.
2. Add optimistic UI for low-risk actions; roll back and show an error on failure.
3. Prevent layout shifts: reserve space for images, fonts and async content.
4. Make layouts responsive: check 360px, 768px and 1280px widths.
5. Create empty states that say what is empty and what to do next.
6. Add smooth page transitions; respect prefers-reduced-motion.
