# Painkiller Protocol Mentor (Claude Skill)

A Claude skill built from "You've Trained Your Brain to Betray You: The Painkiller Protocol Report." It turns the report into an interactive mentor that helps you stop the escape loop (snoozing, delaying, avoiding) and start hard tasks right away.

## What it does
- Interviews you about the task you avoid, what you do instead, and when to trigger action
- Names your escape loop: trigger, avoidance, relief
- Designs a Protocol card: task, tiny first action, countdown trigger, reset rule, immediate reward, tracker
- Reviews your tracker after a few days and fixes the design, not you
- Ends each session with the card, a check-in, and a reflection question

## The 4 steps (as adapted)
1. **Task selection:** one task you usually delay, with a tiny first action
2. **Unambiguous trigger:** a fixed cue and a "5-4-3-2-1, go" countdown
3. **Reset rule:** if you hesitate, breathe and restart the countdown (no punishment)
4. **Immediate reward:** a small real reward right after you start

## Installation
1. Put `SKILL.md` in a folder named `painkiller-protocol-mentor/`.
2. Zip the folder or upload `SKILL.md` where you manage skills in Claude (Settings, then Skills).
3. Enable the skill.

## Example prompts
- "I snooze my alarm every morning. Build me a protocol."
- "I can't start my assignments. Design a 5-4-3-2-1 routine."
- "Here is my 3-day tracker. What should I change?"
- "I missed two days. How do I restart?"

## Design choices
- The source's Step 3 uses physical penalties (20 pushups, a cold shower) when you hesitate. This skill replaces it with a **reset rule** and never uses pain, discomfort, or physical punishment as a penalty. Punishment tends to build avoidance and shame, and immediate rewards plus easy restarts work better for habits.
- Terms like "obedience" and "bypassing emotional overthinking" are reframed as acting despite feelings.
- The skill adapts the plan for exhaustion, illness, or crisis instead of forcing action, and recommends professional support for depression, burnout, ADHD-type difficulties, anxiety, or self-harm thoughts.

## Overlap with other skills
Overlaps with `brain-programming-mentor` (triggers and environment) and `echo-loop-identity-mentor` (small daily actions). This skill focuses on the moment of starting: a countdown trigger, a reset rule, and an immediate reward.

## Customizing
- Add your own cues (alarm, prayer, class end) to the trigger examples.
- Add a `references/` folder with sample protocol cards for waking up, studying, and exercise.
- Adjust the tone or add Bangla phrasing.
