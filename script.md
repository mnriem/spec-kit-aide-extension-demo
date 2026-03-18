1. specify init . --ai copilot 
2. specify extension add aide --from https://github.com/mnriem/spec-kit-extensions/releases/download/aide-v1.0.0/aide.zip
3. /speckit.aide.create-vision "Create a web based trading platform that I can use for my personal and family trades. Make sure we have it properly protected with logins. Make sure it is mobile friendly so I can use it on the go. It must be Dockerized running Spring 4, JDK 25 and with an embedded React frontend. For database use PostgreSQL. As this is an MVP prototype do not heavily lean on testing for now. Expand on this vision with what you think should be added to the application to make it easy to use, insightful. Note I do expect graphs, tables, lists, cards, recommendations etc."
4. The vision document was created in `docs/aide/vision.md` 
5. /speckit.aide.create-roadmap "Execute"
6. The roadmap document was created in `docs/aide/roadmap.md`
7. /speckit.aide.create-progress "Execute"
8. The progress tracker document was created in `docs/aide/progress.md`
9. /speckit.aide.create-queue "Execute"
10. The first queue was created in `docs/aide/queue/queue-001.md`
11. /speckit.aide.create-item "Execute"
12. The first work item was created in `docs/aide/items`
13. "In the vision I asked for lean on testing. Is this the minimal testing?"
14. Copilot responded: "You're right — the work item's "Testing Prerequisites (CRITICAL)" section with its validation checklist template, expected outcomes table, and documentation template is heavier than "minimal." For a scaffold item with zero business logic, the testing section should be stripped down to just the essentials needed to confirm the scaffold works.

I'll trim it now."
15. I responded with /speckit.aide.feedback-loop "Show me feedback" for self evaluation
16. Copilot responded with 4 recommendations
17. I responded with "Apply the recommendations"
18. /speckit.aide.execute-item "Execute"
19. It told me it completed the work item.
20. /speckit.aide.create-item "Execute"
21. The second work item was created in `docs/aide/items`
22. /speckit.aide.execute-item "Execute"
23. The second work item was completed.
24. /speckit.aide.create-item "Execute"
25. The third work item was created in `docs/aide/items`
26. /speckit.aide.execute-item "Execute"
27. The third work item was completed.

If at any time you want to change the created work item you can edit it manually. If the process breaks down, use /speckit.aide.feedback-loop "Show me feedback". And then apply any recommendation you think should be applied.

A. /speckit.aide.create-item "Execute"
B. /speckit.aide.execute-item "Execute"
C. /speckit.aide.create-queue "Execute (when the queue is empty to create the next queue of items)

Rinse and repeat A, B and C till all the items are don!
