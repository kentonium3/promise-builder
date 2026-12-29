# Agent-bus Promise set (worked example)

Planned. Nothing here is approved, and it does not say what works today.
Readable copy of `agent-bus.yaml`. Edit that file, not this one.

44 Promises in three tiers, 8 Standing Promises, 3 not supported.

Version 1.0 is a working assumption, not decided.

PROJECT_LEAD and PROGRAM_LEAD rest on a definition of the lead roles that is still to be written.

## The tree

A Promise with two parents appears under each; its details are shown once.

- **DIRECT**: An operator can direct many agents across projects and machines without carrying messages between them.
  - Broken if: You copy text from one agent's window into another's.
  - Broken if: You ask each agent in turn what it is doing.
  - **START**: An operator can start a new project and its lead in one place without writing files or looking anything up.
    - Proof: Given a machine that is set up and no project, when you answer plain questions, then the lead is in the new project and can be sent work.
    - Proof: Given the same start, when it finishes, then you have written no file and looked nothing up.
    - **FIX**: An operator whose project or agent cannot start is told what is wrong and what to do next. *(also under JOIN)*
      - Proof: Given a machine with one required part missing, when you start a project, then the message names the part and the step that fixes it.
    - **CONTEXT**: An operator never has to explain a project's rules to an agent that has just joined it. *(also under JOIN)*
      - Proof: Given a project with instructions, when an agent joins, then it can state them before it takes any work.
  - **JOIN**: An operator can add an agent to a project from inside its session.
    - **OFFER**: An operator is offered the lead role when a project has no lead, and the worker role when it has one.
      - Proof: Given a project with no lead, when the join form opens, then lead is offered.
      - Proof: Given a project with a lead, when the join form opens, then worker is offered.
    - **ASKS**: An operator is always asked before a session joins, even when there is only one choice. *(also under CONTROL)*
      - Proof: Given one open project, when an agent runs /agent-bus, then the form still asks and nothing joins until you answer.
    - **FULL**: An operator or admin can see that a project is full before trying to join it. *(also under LIMITS)*
      - Proof: Given a project at its seat maximum, when the join form opens, then that project is shown as full and cannot be chosen.
    - **FIX**: An operator whose project or agent cannot start is told what is wrong and what to do next. *(also under START)*
    - **CONTEXT**: An operator never has to explain a project's rules to an agent that has just joined it. *(also under START)*
  - **ASSIGN**: An operator can have work given to an agent and learn how it ended.
    - **OPENWK**: An operator never sees work as finished until the agent reports how it ended. *(also under SEE)*
      - Proof: Given assigned work, when the agent only replies, then the work still shows as open.
  - **ACTS**: An operator can count on a message to a Claude agent being acted on, even when the agent is idle.
    - **WAKE**: An operator's idle Claude agent starts on a new message by itself.
      - Proof: Given an idle Claude session that has joined, when a message is sent to it, then it starts reading without input from you.
  - **PROJECT_LEAD**: An operator can leave a project lead to share out the project's work and report the result.
    - **NEW_LEAD**: An operator can replace a project's lead without losing track of its open work.
      - Proof: Given a lead with work it has handed out, when another agent takes over as lead, then the new lead can see and direct all of that work.
  - **PROGRAM_LEAD**: An operator can leave a program lead to coordinate the leads of several projects.
  - **BACK**: An operator gets an agent back with its work after sleep or a reboot.
    - **HOLD**: An operator finds a returning agent with the same name and work, within the hold period.
      - Proof: Given an agent with open work that has been away for less than the hold period, when it returns, then it has the same name and the same open work.
    - **AUTOSTART**: An operator can choose whether agents come back by themselves after a reboot.
      - Proof: Given you have not chosen, when the machine reboots, then its agents stay stopped until you start them.
      - Proof: Given you have turned it on, when the machine reboots, then its agents come back without you.
    - **POWER**: An operator's agents save their work when the bus's machine warns that it is losing power.
      - Proof: Given agents with unsaved work, when the machine gives a power warning with a deadline, then each agent's work is saved before the deadline.
  - **PRESENT**: An operator can see which agents are present and what each is doing. *(also under SEE)*
    - **NEEDED**: An operator can see whether an agent is still needed, and why. *(also under RETIRE)*
      - Proof: Given an idle agent that still holds work or a role others depend on, when you look at it, then the screen names it.
      - Proof: Given an idle agent that holds neither, when you look at it, then the screen says nothing depends on it.
- **SEE**: An operator can see from one place where the work stands and what needs their decision.
  - Broken if: You learn that work stalled by opening a terminal.
  - Broken if: You are asked to decide something you already ruled on.
  - **OPENWK**: An operator never sees work as finished until the agent reports how it ended. *(also under ASSIGN)*
  - **PRESENT**: An operator can see which agents are present and what each is doing. *(also under DIRECT)*
  - **HEALTH**: An operator or admin can see whether the bus and each project and program are working. *(also under RUN)*
  - **STALL**: An operator sees a stalled or blocked piece of work against the Promise it delays.
    - **WAIT**: An operator can tell an agent that is waiting for something from one that has gone quiet.
      - Proof: Given an agent that has said what it is waiting for, when you look at its work, then it shows as waiting and names the cause.
      - Proof: Given an agent that has stopped without saying why, when you look at its work, then it shows as stalled.
  - **PROVEN**: An operator can see which Promises have been shown to hold and which have not.
  - **NEXT**: An operator can see what should be done next and why.
  - **DECIDE**: An operator can rule on everything waiting for their decision from one list.
    - **RULING**: An operator can find any past ruling, with its reason and what came of it.
      - Proof: Given a ruling made last month, when you search for its subject, then you find the ruling, its reason and what was done because of it.
  - **PHONE**: An operator gets a decision that needs them on their phone.
- **CONTROL**: An operator stays in control of who takes part and what they may do.
  - Broken if: An agent appears in a project and you don't know who let it in.
  - Broken if: An agent does something you never allowed.
  - **ASKS**: An operator is always asked before a session joins, even when there is only one choice. *(also under JOIN)*
  - **RETIRE**: An operator can retire an agent on purpose without it being reported as a failure.
    - Proof: Given an agent with nothing outstanding, when you retire it, then the bus shows it as retired and raises no alert.
    - **NEEDED**: An operator can see whether an agent is still needed, and why. *(also under PRESENT)*
  - **ROLE**: An operator approves before any agent takes the most powerful role.
    - **UNAPPROVE**: An operator can take back an approval they gave for a role.
      - Proof: Given an approval you have taken back, when an agent next asks for that role, then it needs your approval again.
  - **RULES**: An operator can change a project's rules and have the agents already in it, Claude or Codex, take them up.
  - **LIMITS**: An admin can set up projects and programs, with their names and seat limits, in one screen.
    - **FULL**: An operator or admin can see that a project is full before trying to join it. *(also under JOIN)*
- **RUN**: An admin can run the bus on their own machines and keep it current.
  - Broken if: You rebuild projects by hand after an upgrade.
  - Broken if: You cannot apply a new version to the bus you already have.
  - **HEALTH**: An operator or admin can see whether the bus and each project and program are working. *(also under SEE)*
  - **INSTALL**: An admin can set up a machine for its Claude and Codex agents with one installer. *(also under VENDOR)*
  - **SETUP**: An admin can install the bus and its admin tools as one package.
  - **UPGRADE**: An admin can upgrade the bus in place as one package.
    - **FAILED_UPGRADE**: An admin still has a working bus when an upgrade fails.
      - Proof: Given a new version that cannot start on the existing data, when you upgrade, then the previous version is running again with that data.
- **VENDOR**: An operator is not locked to one AI vendor.
  - Broken if: Changing an agent's vendor means setting the project up again.
  - **INSTALL**: An admin can set up a machine for its Claude and Codex agents with one installer. *(also under RUN)*
  - **MIXED**: An operator can have Claude and Codex agents work in the same project.
    - **CODEXOK**: An operator can leave a Codex agent exchanging messages without approving each one.
      - Proof: Given a Codex session that is set up, when it replies to a message, then no approval prompt appears.

## Standing Promises

| ID | Promise | Applies to | Proof |
| --- | --- | --- | --- |
| S-PROJECT_WALL | An operator's agent cannot use the bus to act in another project unless its role allows it. | whole set | Without the role, sending to, reading from or assigning work in another project is refused. |
| S-NO_SILENT_LOSS | An operator never loses a message without being told. | whole set | A failed or uncertain send is reported as such. |
| S-KEEP_ON_UPGRADE | An admin never loses projects, agents or messages by upgrading. | Install & upgrade | Counts and contents match before and after an upgrade. |
| S-KEEP_SETTINGS | An admin's own settings are never changed by the installer. | Admin + Install & upgrade | A changed setting has the same value after running the installer again. |
| S-NO_TYPED_IDS | An operator is never asked to type an ID. | Screen & UX | Every screen offers a choice where an ID would be needed. |
| S-HONEST_STATUS | An operator is never shown old or missing information as if it were current. | whole set | When a source stops reporting, what it last said is marked as old or unknown. |
| S-SAFE_EXIT | An operator never discards an agent's unfinished or unsaved work without being told first. | Agent lifecycle | Retiring an agent with open, unsaved or unknown work names it and asks before going on. |
| S-EVERY_SYSTEM | An operator or admin can rely on the same Promises on Linux, macOS and Windows. | whole set | Each proof passes on a real machine of each kind. |

## Not supported

- **NO_ROLLBACK**: An admin cannot count on going back to an earlier version after an upgrade; recovery is by fixing forward.
- **NO_LOCAL_WALL**: An operator cannot rely on the bus to keep agents under one account out of each other's local files.
- **NO_CODEX_WAKE**: An operator cannot wake an idle Codex agent with a message; it has to check for messages itself.

## By area

| Area | Promises |
| --- | --- |
| Operator | DIRECT, SEE, CONTROL, VENDOR, START, JOIN, OFFER, ASKS, FULL, FIX, CONTEXT, ASSIGN, OPENWK, ACTS, WAKE, PROJECT_LEAD, PROGRAM_LEAD, NEW_LEAD, BACK, HOLD, AUTOSTART, POWER, RETIRE, NEEDED, PRESENT, HEALTH, STALL, WAIT, PROVEN, NEXT, DECIDE, RULING, PHONE, ROLE, UNAPPROVE, RULES, MIXED, CODEXOK, S-PROJECT_WALL, S-NO_SILENT_LOSS, S-NO_TYPED_IDS, S-HONEST_STATUS, S-SAFE_EXIT, S-EVERY_SYSTEM, NO_LOCAL_WALL, NO_CODEX_WAKE |
| Admin | RUN, FULL, HEALTH, LIMITS, INSTALL, SETUP, UPGRADE, FAILED_UPGRADE, S-KEEP_ON_UPGRADE, S-KEEP_SETTINGS, S-EVERY_SYSTEM, NO_ROLLBACK |
| Joining | START, JOIN, OFFER, ASKS, FULL, FIX, CONTEXT, ROLE, UNAPPROVE, INSTALL |
| Messaging & work | DIRECT, ASSIGN, OPENWK, ACTS, PROJECT_LEAD, PROGRAM_LEAD, NEW_LEAD, BACK, HOLD, STALL, WAIT, MIXED |
| Wake | ACTS, WAKE, POWER, PHONE, NO_CODEX_WAKE |
| Security | CONTROL, ASKS, ROLE, UNAPPROVE, RULES, CODEXOK, NO_LOCAL_WALL |
| Screen & UX | SEE, START, JOIN, OFFER, ASKS, FULL, FIX, NEEDED, PRESENT, HEALTH, DECIDE, LIMITS |
| Install & upgrade | RUN, INSTALL, SETUP, UPGRADE, FAILED_UPGRADE, NO_ROLLBACK |
| Providers | VENDOR, WAKE, INSTALL, MIXED, CODEXOK, NO_CODEX_WAKE |
| Oversight | SEE, OPENWK, RETIRE, NEEDED, PRESENT, HEALTH, STALL, WAIT, PROVEN, NEXT, DECIDE, RULING, PHONE |
| Agent lifecycle | NEW_LEAD, BACK, HOLD, AUTOSTART, POWER, RETIRE, NEEDED |
