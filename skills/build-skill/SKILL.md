---
name: build-skill
description: Use when the user asks to build a new skill, test whether a skill helps, or compare two versions of a skill.
---

# Build Skill

A skill earns its place by beating the same agent without it. Prove that before
installing it. To test or compare existing skills, start at step 3.

1. **Pin it down.** Pull the workflow and the user's corrections from this chat.
   Ask only for what is missing: what should trigger it, and what good output
   looks like.
2. **Draft it**, with the `writing-for-agents` skill if you have it. Leave it
   uninstalled until the user is happy, so the runs without it stay clean.
3. **Set the test.** Write 2 or 3 prompts the user would really type, and 3 to 5
   checks for good output. Take the checks from what the user needs, not from
   the skill's own format rules, or the skill wins by default. Get the user's OK
   on both, unless they already told you to run it.
4. **Run each prompt twice**, in fresh agents started together on the same model:
   one told to read and follow the `SKILL.md` by path, one without it. When
   comparing versions, give each agent one version. Each agent gets the prompt
   and its files, never the checks or the fact that this is a test.
   If the skill is already installed, tell the agent without it not to use that
   skill, and leave its other skills alone. Check its transcript for tool calls
   that loaded the skill, and rerun it if you find one.
5. **Judge blind.** Label each pair A and B in shuffled order, and remove
   anything that names the skill. Give a fresh agent the original prompt, its
   files, the pair, and the checks. It scores both, quotes its evidence, and
   picks a winner or a tie.
6. **Show the user** each pair side by side with the verdict, and say what the
   skill changed. If it made no real difference, recommend dropping the skill or
   the edit. If they only asked for a test or comparison, stop here.
7. **Fix the cause, not the test prompt.** The skill has to work on prompts you
   never tried. Rerun from step 4 until the user is happy or a round stops
   helping.
8. **Check the trigger.** Write prompts that should fire it and near-misses:
   prompts that share its words but need something else. Give a fresh agent the
   prompts and every available skill's name and description, and ask which fire.
   If the project already keeps trigger tests, add them there.

Bad near-miss for a PDF skill: "write a fibonacci function." Nothing tempts it.

Good near-miss: "summarize the PDF spec's history for my blog post." It says PDF,
but there is no file to work on.
