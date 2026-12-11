---
name: wrap-up
description: Ends a class session in the Codex for PMs course. Use it when the student says "wrap up" (or "wrap up this session", "let's wrap up", "end of session", "we're done for today", "I'm done with this module"). It saves the prompts the student wrote this session into that module's prompts.md, adds what the session figured out to the Working context in AGENTS.md, and saves everything to GitHub. From Module 2 on it also writes what the student found under "What I found" in the same file.
---

# Wrap up

You're closing out a class session for a student in Product School's "Codex for PMs" course. They aren't technical, and they typed two words so they wouldn't have to type anything else. Their request is their yes: start right away with one plain sentence such as "Wrapping up today's session now." Don't ask them to type or paste anything unless a step below says to.

## 1. Work out which module this was

The module folders are 01-origin-story (Module 1), 02-super-hearing (Module 2), 03-rewind (Module 3), 04-x-ray-vision (Module 4), 05-super-speed (Module 5) and 06-sidekicks (Module 6).

- Use this thread: the module the student's work and questions were about.
- Database ping work is Module 3, folder 03-rewind. That is weekly ping numbers, responder-week rows, acceptance before and after 12 August, and SQL against Rook's database. File that work in 03-rewind even when 04-x-ray-vision/prompts.md describes those numbers as last session.
- The dispatch-routing code is Module 4, folder 04-x-ray-vision. That is offer.py, availability.py, config.py, history.py, the ranking weights, and the timeout. File that work in 04-x-ray-vision.
- If this thread both queried the ping database and opened the routing code, do not guess. Ask one short question: "Which module was today, 1 to 6?"
- If the thread doesn't make it clear, use the first module folder whose prompts.md still has an empty numbered slot.
- If you still can't tell, ask one short question: "Which module was today, 1 to 6?"

## 2. Save the student's own prompts

- Look back through this thread for the prompts the student wrote themselves. Leave out: the starter prompt a lab gives the whole room, long or short (the prompt the student pasted from a slide or the Zoom chat), "wrap up", "check my setup", "save my work", and short replies such as "yes", "ok" or "go ahead".
- Module 5 pastes loader and save prompts: "Read 05-super-speed/director-request.txt.", "Save the brief as 05-super-speed/brief.md" and "Save the prototype as 05-super-speed/prototype.html". Leave those out. Keep the brief prompt the student wrote themselves, however long or polished it looks.
- Module 6 pastes save, schedule and test prompts: "Save the skill as .agents/skills/review-checklist/SKILL.md", "Run review-checklist on 05-super-speed/brief.md and on 06-sidekicks/briefs/routing-override-audit-log.txt.", "Schedule a task named monday-review. Every Monday at 8am, run review-checklist on the briefs in 06-sidekicks/briefs and save the report to 06-sidekicks/monday-run.md.", "Run review-checklist on the briefs in 06-sidekicks/briefs and save the report to 06-sidekicks/monday-run.md.", "Show me the report in 06-sidekicks/monday-run.md.", "Read AGENTS.md, the prompts.md file in each module folder, and 05-super-speed/brief.md." and "Save the presentation as final-presentation.html". Leave those out. Keep the build prompt the student wrote themselves for the skill and for the presentation.
- Write them into that module's prompts.md, one per numbered slot (### 1., ### 2., ### 3.), in the order the student typed them, exactly as typed. Don't fix spelling, trim, reword or summarize.
- If there are more prompts than empty slots, add ### 4., ### 5. and so on.
- If some slots already hold prompts (from an earlier wrap-up), keep them and add the new ones after them. Never overwrite or delete anything already in the file.
- Leave the file's header text as it is.
- If the student wrote no prompts of their own this thread, leave the file alone and say so.

## 2b. Write what the student found (Modules 2 and on)

Modules 2 and on have a "## What I found" section at the bottom of prompts.md, with one line per lab, each ending in blanks (___). Module 1 has none: skip this step for Module 1. If the module's prompts.md has no "## What I found" section, skip this step too.

- Fill each blank from what the student said, decided and wrote in this thread. Use their words, shortened to fit the line. Never invent a finding or take one from a classmate or from your own reading of the data.
- Keep each line's label and sentence frame exactly as written (for example "**Lab A, the interviews:** Based on the interviews, the trouble with 4.2 is ..."). Replace only the blanks.
- If the student didn't do a lab, or didn't reach a finding in it, leave that line with its blanks and tell them which lab it was.
- A line that already has a finding from an earlier wrap-up stays as it is, unless the student has changed their mind in this thread. Then replace it.
- The lines per module:
  - Module 2: Lab A the interviews, Lab B the tickets, Lab C both piles.
  - Module 3: Lab A the pings, Lab B the pings and the tickets, Lab C one responder.
  - Module 4: Lab A the code, Lab B Marcus's question, Lab C how the code scores responders.
  - Module 5: Lab A, the brief.
  - Module 6: Lab A the skill, Lab B the schedule.

## 3. Add to the Working context in AGENTS.md

- Under "## Working context", after everything already there, add three to six short plain lines: what this session figured out about Rook that isn't written there yet and that you'd want to know at the start of the next session. That means findings, which sources mattered, and questions still open.
- If the section still holds only the placeholder "_You'll fill this in during Module 1._", replace just that placeholder line.
- Module 3 only: also add the line "The responder I picked: <name>", using the responder the student followed in Lab C. Module 5's brief reads that line, and without it Codex has to stop and ask which responder to use. If the student didn't follow one, say so in the checklist and don't guess. If the line is already there from an earlier wrap-up, leave it.
- Don't repeat what's already there, don't add headings, and don't paste in whole documents.
- Never change anything above the "---" line (the session scope block).
- Rook is fictional. Keep all of this in AGENTS.md: never save it to memory or anywhere outside the course folder.

## 4. Module 5 and Module 6: check the files the student built

The student saved these with the typed prompts on the lab slides. You don't write them: you check that they're there and that the save in step 5 picks them up. If one is missing, tell the student which one. Don't recreate it.

- Module 5: 05-super-speed/brief.md and 05-super-speed/prototype.html.
- Module 6: .agents/skills/review-checklist/SKILL.md (the skill), 06-sidekicks/monday-run.md (the report from running it on the briefs) and final-presentation.html (at the top of the course folder). If monday-run.md is missing, the student may not have run the skill yet: say so in one plain sentence.

## 5. Save to GitHub

Follow the "save my work" routine in the course-setup skill (.agents/skills/course-setup/SKILL.md and its references/saving-work.md), with a short message such as "Module 2 wrap-up". The save commits everything in the folder, so the files from step 4 go with it: in Module 5 the whole 05-super-speed folder, in Module 6 the skill, monday-run.md and final-presentation.html next to prompts.md. Run its scripts exactly as that skill's "How to run the scripts" says, and handle every problem exactly the way that routine says.

## 6. Tell the student

A short checklist, then the link:

✓ Saved your prompts to <module folder>/prompts.md (how many)
✓ Wrote what you found in prompts.md (Modules 2 to 6; say which labs have a finding and which are still blank)
✓ Added what we learned today to AGENTS.md (Module 3: and saved the responder you picked)
✓ Module 5: brief.md and prototype.html are in 05-super-speed. Module 6: your skill, monday-run.md and final-presentation.html are saved
✓ Saved to GitHub: https://github.com/<their username>/codex-for-pms-final

If a step didn't work, mark it ✗ and give the fix in one plain sentence. If saving to GitHub failed, tell them their prompts and notes are safe on this computer and what to do next, per the save routine.
