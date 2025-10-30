name: First Principles Coding Exercise
description: Daily first-principles coding practice template (no AI, no examples)
title: "Day X — <problem name>"
labels: ["phase-1", "coding-practice"]
body:
  - type: markdown
    attributes:
      value: |
        ## 🧠 First Principles Coding Practice — Day X
        Rules: No AI while solving. AI allowed only for review after.
  - type: input
    id: problem-name
    attributes:
      label: Problem Name
  - type: textarea
    id: requirements
    attributes:
      label: ✅ 1. Requirements
  - type: textarea
    id: primitives
    attributes:
      label: 🪢 2. Reduce to Primitives
  - type: textarea
    id: visualization
    attributes:
      label: ✏️ 3. Visualize
  - type: textarea
    id: implementation
    attributes:
      label: 💻 4. Implementation (No AI)
  - type: textarea
    id: reflection
    attributes:
      label: 🧠 5. Reflection
  - type: textarea
    id: ai-review
    attributes:
      label: 🔍 6. AI Review (Optional)
  - type: input
    id: repo-link
    attributes:
      label: 📎 Commit/PR Link