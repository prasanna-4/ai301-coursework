This term I built four AI-assisted tools to help me make an open source contribution, then ran them on a real project to see what actually happens.

Each tool is a checklist I wrote the rules for — the AI grades against my rules and flags where they break. I built one to find the right issue, one to document a bug, one to review my plan before writing code, and one to check my pull request before opening it.

The contribution itself didn't end with a merged pull request. The issue turned out to be a false positive from an automated scanner — the project's own bot checked every flagged button in the source code, found all the labels were already there, and closed the issue within 40 minutes. What I got instead was a clear record of what each tool got right and what it couldn't handle.

The main thing I changed: my issue-finding tool kept accepting or rejecting issues inconsistently. The rule was too vague — "one self-contained change." I rewrote it with six specific conditions for rejection. It went from getting 15 out of 20 sample issues right to 20 out of 20.

The main thing I'd do differently: check the issue status before every comment, not just the first one. I posted a claim on a closed issue six days after it closed without noticing.

https://github.com/prasanna-4/ai301-coursework/blob/main/beat-3-portfolio/technical-writeup.md

#OpenSource #Accessibility #AIEngineering #CodePath
