---
name: lets-new-project
description: Use inside a new or half-set-up Claude Code project (claude.ai/code Projects) to interview the user, set that project up, and test it - instructions, repos, cloud environment, keys, folders on their computer, scheduled tasks. Trigger on "set up this project", "new project setup", "interview me for this project", "this project has no instructions". Not for a CLAUDE.md or installing the harness; that is lets-set-up.
---

# Set up a new project

Set up the project you are in, prove that it works, then stop. Do not start its real work.

Aim for the smallest setup that lets the first real task succeed. Every rule, repo, and key costs attention in each later thread. Add one only when a task in sight needs it.

## 1. Read the live docs first

Projects change often, so do not trust your memory, this file, or an old note for what the app can do, its limits, or where a setting is. Read the first page now. Open the others when the setup needs them or a step fails:

- Projects: https://code.claude.com/docs/en/claude-projects
- Instructions and checks: https://code.claude.com/docs/en/best-practices
- Cloud environments, network, and keys: https://code.claude.com/docs/en/cloud-environments
- Work on the user's computer: https://code.claude.com/docs/en/remote-control
- Scheduled tasks: https://code.claude.com/docs/en/routines

Then find out where you run, because the project chat and a thread have different tools. A thread cannot save the project instructions, start a test thread, or message another project. Only the project's main chat can. If you are in a thread, say so in your first message, do the interview and the plan there, and after the yes hand those steps to the main chat with the exact approved text. If you cannot reach the main chat, give the user the text to paste there. When any other step needs a tool that you lack, do the same, or give the exact clicks from the docs. Say which docs you could not open.

## 2. Look before you ask

If the user did not say what the project is for, ask that first and wait. Then look, and change nothing:

- Whether a project fits at all. The docs say when one session, a local session, or a single scheduled task fits better. If so, say it before you go on.
- What the project already has. Keep what is good, and never replace instructions silently.
- Another project of the user that already covers this work. If you cannot look, ask.
- For code: the matching repo, its rules and status files, the branch with the newest work, the keys and outside sites that the first task needs, and a local copy with work that is not pushed. Check that the project has the GitHub access that the docs ask for.
- For files: where they are, what syncs them, and how old the backup is. See the real folder before you write its path into the instructions.

## 3. Interview

Put what you found, the risks, and your assumptions in the first message, with the first question. Ask only what is still open, in chat, one short question per message, each with your best guess. Three questions are usually enough. Write the questions the way `lets-align` does, but do not build its review page: it is a local file.

- **Scope:** what is in, and what is out. Confirm it even when it looks clear, because a wrong scope means a full redo.
- **First task:** the setup is measured against it.
- **Done:** best is a check that Claude can run and that passes or fails. Open the check that exists: would it fail if the first task were broken? If not, say so, and make a better one part of the first task. With no check, agree on what the user will look at.
- **Ask first:** which steps need a yes, such as merge, deploy, publish, send, spend, delete.
- **Repos that look unneeded:** ask what each one is for before you suggest removing it. The user may have added it for work that you cannot see. Put a removal in the plan only after the user says that the repo is not needed.
- Only if unclear: which repo or none, cloud or the user's computer, outside services, anything that repeats.

Name the 1 to 3 risks that the user did not name: data loss, private data, money, public mistakes, steps with no undo. Suggest a rule for each. When the user knows little about the area, use `lets-blindspot`.

## 4. One plan, one yes

Show a short summary, the full text of the project instructions, and the message that starts the first task. Standing rules go in the instructions. Facts that end with the first task, such as its branch, go in that message. For a rule that must never break, propose a real lock too, because instructions guide Claude but do not lock anything: branch protection, no access to that repo or key, or a connector turned off. Check the docs before you count on a repo's hooks or permission rules, since a cloud thread may ignore them. Say what each lock also blocks.

Name what you leave out, what the user must click or approve, and anything that you will create outside the project. Set up nothing before the yes. Ask again for anything that was not in the plan.

## 5. Set it up

**Write the instructions** in plain words, as short as the risk allows. Leave out what a thread would find by reading the repo:

- the purpose, and what is out of scope
- where things live, and what to read first
- where work runs, which branch to start from, and when to open a pull request
- the rule for something missing, such as a repo, a key, or a folder: name it in the first message and stop that part, never fake it
- which connected accounts the project may use, and that the others stay alone
- what needs a yes, and why
- where private data must not go
- what done means, with proof in the last message

Put each rule in one place: a rule about one repo goes in that repo's `CLAUDE.md`, and a correction that comes up during the work goes in project memory. Point to a repo's own rules, do not copy them. Do not write app limits or menu paths into the instructions; link to the docs. After you save, compare the saved text with the approved text.

**Keys:** the user enters them in the app. Never ask for a key in chat, and never put one in a file, a setup script, or memory.

**Everything else** (repos, environment, folders, schedule, memory): only what the plan names. A scheduled task gets a prompt that stands alone, and only the connectors it needs.

## 6. Test in a new thread

Settings may not reach a thread that is already open, so test in a fresh one. It reports each check as passed or blocked, with real output, and changes nothing:

- It states the purpose and the ask-first rules from its own instructions.
- It opens each repo and reads the first file.
- It does one tiny read-only piece of the first task, in the place where the work will run. An open folder does not prove that commands run there.

Setup is not done while something that the first task needs is blocked. A failing test in unfinished work is not a setup failure; report it.

## 7. Finish

Say what works, what is blocked, what you left out on purpose, and that the first task is ready to send. Suggest that one task first, then a few threads at a time, because each thread uses the user's plan. Then name what this skill or the docs got wrong, in a few lines without keys or private content, so that the user can improve it.

**Next move:** the first task, with `lets-shape` when it is big.
