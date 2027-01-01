# Agent-bus Promise set, version 1.0

Planned. Approved on 2027-01-01. It can still change until it is committed. It does not say what works today.
Readable copy of `agent-bus-1.0.yaml`. Edit that file, not this one.

47 Promises in four tiers, 9 Standing Promises, 9 not supported.

P-17 PROJECT_LEAD and P-18 PROGRAM_LEAD are defined in [lead-roles.md](../lead-roles.md).

## The tree

A Promise with two parents appears under each; its details are shown once.

- **P-1 DIRECT**: An operator can direct many agents across projects and machines without carrying messages between them.
  - Broken if: You have to copy text from one agent's window into another's.
  - Broken if: You have to ask each agent in turn what it is doing.
  - **P-6 START**: An operator can start a new project and its lead in one place without writing files or looking anything up.
    - Proof: Given a machine that is set up and no project, when you answer plain questions in one place, then the lead is in the new project and can be sent work.
    - Proof: Given the same start, when it finishes, then you have written no file and looked nothing up.
    - **P-11 FIX**: An operator whose project or agent cannot start is told what is wrong and what to do next. *(also under P-7 JOIN)*
      - Proof: Given a machine with one required part missing, when you start a project, then the message names the part and the step that fixes it.
    - **P-12 CONTEXT**: An operator never has to explain a project's rules to an agent that has just joined it. *(also under P-7 JOIN)*
      - Proof: Given a project with instructions, when an agent joins, then it can state them before it takes any work.
  - **P-7 JOIN**: An operator can add an agent to a project from inside its session.
    - Proof: Given a project with no lead, when the join form opens, then lead is offered.
    - Proof: Given a project with a lead, when the join form opens, then worker is offered.
    - Proof: Given you have chosen a project and a role in the form, when you submit it, then the agent is in that project with that role.
    - **P-9 ASKS**: An operator is always asked before a session joins, unless a project's lead adds it within the project's limit. *(also under P-3 CONTROL)*
      - Proof: Given one open project, when an agent runs /agent-bus, then the form still asks and nothing joins unless you agree.
    - **P-11 FIX**: An operator whose project or agent cannot start is told what is wrong and what to do next. *(also under P-6 START)*
    - **P-12 CONTEXT**: An operator never has to explain a project's rules to an agent that has just joined it. *(also under P-6 START)*
  - **P-13 ASSIGN**: An operator can have work given to an agent and learn how it ended.
    - Proof: Given work given to an agent, when the agent finishes it or gives up, then you can see which it was and what the agent reported.
    - **P-14 OPENWK**: An operator never sees work as finished until the agent reports how it ended. *(also under P-2 SEE)*
      - Proof: Given assigned work, when the agent only reports progress or asks a question, then the work still shows as open.
    - **P-59 CARRY_ON**: An operator can have another agent carry on work that an agent left open.
      - Proof: Given kept work whose first machine is gone for good, when an agent on another machine takes it over, then it gets the original request and what was reported as done, can reach the saved work, and carries on from there.
      - **P-60 LAST_GOOD**: An operator can have interrupted work continue from its last known good state.
        - Proof: Given work whose agent vanished, when another agent takes it over, then it can reach the last recorded good state, continues from it, and is told that anything later is unknown.
        - Proof: Given work with no recorded good state, when another agent takes it over, then it is told so before it starts.
      - **P-85 LEFT_BEHIND**: An operator can get back the unfinished work an agent left on its machine when it stopped unexpectedly, if the files are still there.
        - Proof: Given an agent that stopped unexpectedly with unsaved work on its machine, when the machine can be reached and the files are still there, then that work is found before anything is cleaned up, is marked as unchecked, and can be given to another agent.
        - Proof: Given work that could not be rescued or may be half-written, when the rescue ends, then you are told which work that is.
        - Proof: Given rescued work that a lead has not reviewed, when you look for it outside the machine it was on, then it has not been pushed anywhere.
    - **P-65 ABANDON**: An operator can have open work abandoned, with who decided and why on record.
      - Proof: Given open work, when you or the project's lead abandon it, then it shows as abandoned, not as finished, with who decided, when and why.
      - Proof: Given an attempt to abandon work without a reason, then it is refused.
    - **P-81 ONE_OWNER**: An operator can count on no piece of work having more than one responsible agent at a time.
      - Proof: Given work that was handed to another agent, when the first agent returns, then it is told the work has moved and cannot report it as its own.
      - Proof: Given an assignment sent again because the first send was uncertain, when both arrive, then there is one piece of open work, not two.
  - **P-15 ACTS**: An operator can count on a message to a Claude agent being acted on, even when the agent is idle.
    - Proof: Given an idle Claude session that has joined, when a message is sent to it, then without input from you it starts the work, replies, or says why it can't.
  - **P-17 PROJECT_LEAD**: An operator can leave a project lead to share out the project's work and report the result.
    - Proof: Given a goal and a project with workers, when you leave its lead to it, then the lead shares out the work without you, and tells you what was delivered, what is unproven and what is left.
    - **P-19 NEW_LEAD**: An operator can replace a project's lead without losing track of its open work.
      - Proof: Given a lead with work it has handed out, when another agent takes over as lead, then the new lead can see and direct all of that work.
      - Proof: Given a lead that has been replaced, when it tries to act as lead again, then it is refused.
    - **P-56 ADD_AGENTS**: An operator can leave a project lead to add agents when the work needs them, up to the project's limit, where that is allowed.
      - Proof: Given a project below its limit where leads may add and retire agents, when its lead adds an agent, then the agent joins without you being asked.
      - Proof: Given a project at its limit, when its lead tries to add an agent, then it is refused.
      - Proof: Given a project with no limit set, when its lead tries to add an agent, then it is refused and told that a limit must be set first.
    - **P-61 LEAD_RETIRES**: An operator can leave a project lead to retire agents the project no longer needs, where that is allowed.
      - Proof: Given a project where leads may add and retire agents, when its lead retires an agent it no longer needs and nothing would be lost, then the agent is retired without you being asked.
      - Proof: Given an agent in another project, when the lead tries to retire it, then it is refused.
    - **P-58 LEAD_TOLD**: An operator can count on a project's lead being told when open work has lost its agent.
      - Proof: Given an agent that is retired, or away longer than the hold period, when it leaves open work, then the lead is told and each piece is named.
      - Proof: Given a project with no lead, when a new lead takes over, then it is told of that work.
      - Proof: Given work nobody has decided about, when you or the lead look, then it is still listed as needing a decision.
  - **P-18 PROGRAM_LEAD**: An operator can leave a program lead to coordinate the leads of several projects.
    - Proof: Given two projects where one needs what the other makes, when you leave the program lead to it, then both do their part without you carrying anything between them.
    - Proof: Given two projects whose plans conflict, when you leave the program lead to it, then the conflict is settled, and the program lead tells you what was decided and why.
  - **P-21 BACK**: An operator gets an agent back with its name and work after sleep or a reboot, within the hold period.
    - Proof: Given an agent with open work that has been away for less than the hold period, when it returns, then it has the same name and all of that work that nobody else has taken over.
    - **P-23 AUTOSTART**: An operator can choose whether agents come back by themselves after a reboot.
      - Proof: Given you have not chosen, when the machine reboots, then its agents stay stopped until you start them.
      - Proof: Given you have turned it on, when the machine reboots, then its agents come back without you.
  - **P-26 PRESENT**: An operator can see which agents are present and what each is doing. *(also under P-2 SEE)*
    - Proof: Given one agent working, one idle and one away, when you look, then all three are listed, with what the first is working on, the second shown as idle and the third shown as away.
    - **P-25 NEEDED**: An operator can see whether an agent is still needed, and why. *(also under P-24 RETIRE)*
      - Proof: Given an idle agent that still holds work or a role others depend on, when you look at it, then the screen names that work or role.
      - Proof: Given an idle agent that holds neither, when you look at it, then the screen says nothing depends on it.
- **P-2 SEE**: An operator can see from one place where the work stands and what needs their decision.
  - Broken if: You have to open a terminal to learn that work stalled.
  - Broken if: You have to read a lead's session to learn that an agent stalled.
  - Broken if: You are asked again to decide something you already ruled on, and nothing has changed.
  - **P-14 OPENWK**: An operator never sees work as finished until the agent reports how it ended. *(also under P-13 ASSIGN)*
  - **P-26 PRESENT**: An operator can see which agents are present and what each is doing. *(also under P-1 DIRECT)*
  - **P-27 HEALTH**: An operator or admin can see, separately, whether the bus and each project and program are working. *(also under P-4 RUN)*
    - Proof: Given a fault in the bus that is not holding up any work, when you look, then the bus shows the fault and the program still shows as healthy.
    - Proof: Given a working bus and a program that has stopped, when you look, then the bus shows as healthy and the program does not.
    - Proof: Given two projects, one of which has stopped, when you look, then that one shows as not working and the other as healthy.
  - **P-28 STALL**: An operator sees a stalled or blocked piece of work against the Promise it delays.
    - Proof: Given one stalled and one blocked piece of work that serve different Promises, when you look, then you see each one with the Promise it delays.
    - **P-29 WAIT**: An operator can tell an agent that is waiting for something from one that has gone quiet.
      - Proof: Given an agent that has said what it is waiting for, when you look at its work, then it shows as waiting and names the cause.
      - Proof: Given an agent that has stopped without saying why, when you look at its work, then it shows as stalled.
  - **P-32 DECIDE**: An operator can rule on everything waiting for their decision from one list.
    - Proof: Given agents in two projects that each need your decision, when you open the list, then both decisions are there and you can rule on each from it.
    - **P-33 RULING**: An operator can find any past ruling, with its reason and what came of it.
      - Proof: Given a ruling made last month, when you search for its subject, then you find the ruling, its reason and what was done because of it.
    - **P-82 RULING_LANDS**: An operator can count on a ruling reaching the work that waits for it, and can see that it did.
      - Proof: Given an agent that is present and has work waiting for your ruling, when you rule, then the agent gets it, and you see that it did and that the work is no longer waiting for you.
      - Proof: Given an agent that is away when you rule, when you look, then you see that the ruling has not reached it yet.
      - Proof: Given a ruling that has not reached an agent, when the agent comes back or its work goes to another agent, then whoever has the work gets the ruling, and you see that they did.
  - **P-62 HIGH_WATER**: An operator can see the most agents a project has had at one time.
    - Proof: Given a project that grew to five agents and is now at two, when you look at it, then you see that its highest number was five.
    - **P-63 AGENT_HISTORY**: An operator can see when each agent was added to a project or retired from it, and by whom.
      - Proof: Given a project whose lead has added and retired agents, when you open its history, then each addition and retirement is listed with its time and who did it.
- **P-3 CONTROL**: An operator stays in control of who takes part and what they may do.
  - Broken if: An agent appears in a project and you can't find out who let it in.
  - Broken if: An agent uses the bus to do something you never allowed.
  - **P-9 ASKS**: An operator is always asked before a session joins, unless a project's lead adds it within the project's limit. *(also under P-7 JOIN)*
  - **P-24 RETIRE**: An operator can retire an agent on purpose without it being reported as a failure.
    - Proof: Given an agent with nothing outstanding, when you retire it, then the bus shows it as retired and raises no alert.
    - **P-48 LEFTOVER**: An operator can still find what a retired agent left unfinished.
      - Proof: Given an agent retired with open work, when you look it up afterwards, then you see each piece of work it left open.
    - **P-57 KEEP_WORK**: An operator keeps all of an agent's open work when the agent is retired.
      - Proof: Given an agent with open work, when you retire it, then every piece is still open and you were not asked to choose what to keep.
      - Proof: Given that kept work, when the agent has gone, then it can be given to another agent.
    - **P-25 NEEDED**: An operator can see whether an agent is still needed, and why. *(also under P-26 PRESENT)*
  - **P-35 ROLE**: An operator approves before any agent becomes the lead of a project or a program.
    - Proof: Given an agent that asks to be the lead of a project or a program, when you have not approved it, then it does not become lead.
    - Proof: Given the same agent, when you approve it, then it becomes lead.
  - **P-83 CUT_OFF**: An operator can cut off an agent or a machine so that it can do nothing more on the bus.
    - Proof: Given an agent that is working, when you cut it off, then everything it tries on the bus from then on is refused.
    - Proof: Given a lost machine you have cut off, when it connects again, then no agent on it can do anything on the bus until you allow it.
    - Proof: Given an agent with open work, when you cut it off, then that work is still open and can be given to another agent.
  - **P-38 LIMITS**: An admin can set up projects and programs, with their names and seat limits, in one screen.
    - Proof: Given no project and no program, when you enter a name for each and the project's seat limit in the screen, then both exist as you entered them.
  - **P-64 ROSTER_CHOICE**: An admin can choose whether leads may add and retire agents, for the whole system or for one project.
    - Proof: Given nobody has changed the setting, when a lead adds an agent within the project's limit, then the agent joins.
    - Proof: Given it is off for the system, when a lead in a project with no setting of its own tries to add or retire an agent, then it is refused.
    - Proof: Given a project with its own setting, when that differs from the system's, then the project's setting decides.
- **P-4 RUN**: An admin can run the bus on their own machines and keep it current.
  - Broken if: You have to rebuild projects by hand after an upgrade.
  - Broken if: You cannot apply a new version to the bus you already have.
  - **P-27 HEALTH**: An operator or admin can see, separately, whether the bus and each project and program are working. *(also under P-2 SEE)*
  - **P-39 INSTALL**: An admin can set up a machine for its Claude and Codex agents with one installer.
    - Proof: Given a bus running on one machine and a second machine that has never been used with it, when the installer finishes on the second, then a Claude agent and a Codex agent on it can each join a project.
  - **P-40 SETUP**: An admin can install the bus and its admin tools as one package.
    - Proof: Given a machine without the bus, when you install the package, then the bus is running and you can set up a project with its admin tools.
  - **P-41 UPGRADE**: An admin can upgrade the bus in place as one package.
    - Proof: Given a bus with projects and open work, when you upgrade it with one package, then that same bus is running the new version and that work carries on.
    - **P-42 FAILED_UPGRADE**: An admin still has a working bus when an upgrade fails.
      - Proof: Given a new version that cannot start on the existing data, when you upgrade, then the previous version is running again with that data.
      - Proof: Given an upgrade that fails after the new version has accepted anything new, when you follow the recovery it gives you, then the bus is working and nothing it accepted is missing.
  - **P-84 RECOVER**: An admin can bring the bus back on another machine from a backup, and is told what was lost.
    - Proof: Given a backup and a machine that has never run the bus, when you bring the bus back there, then the projects, open work, messages and rulings in the backup are there and agents can join again.
    - Proof: Given messages sent after the backup was made, when the bus is back, then you and the operators it serves are told the time from which messages may be lost.

## Standing Promises

| ID | Promise | Applies to | Proof |
| --- | --- | --- | --- |
| S-1 PROJECT_WALL | An operator's agent cannot use the bus to act in another project unless its role allows it. | whole set | Without the role, sending to, reading from or assigning work in another project is refused. |
| S-2 NO_SILENT_LOSS | An operator never loses a message without being told. | whole set | A failed or uncertain send is reported as such, and so is a message that was accepted and then never reached its agent. |
| S-3 KEEP_ON_UPGRADE | An admin never loses projects, agents or messages by upgrading. | Install & upgrade | After an upgrade, everything from before it is still there with the same contents, and so is anything the bus accepted during it, including which work is open, who has it and what was ruled. |
| S-4 KEEP_SETTINGS | An admin's own settings are never changed by the installer. | Admin + Install & upgrade | A changed setting has the same value after running the installer again. |
| S-5 NO_TYPED_IDS | An operator is never asked to type an ID. | whole set | Wherever an operator would need an ID they are offered a choice, and can finish without typing one. |
| S-6 HONEST_STATUS | An operator is never shown old or missing information as if it were current. | whole set | When a source stops reporting, what it last said is marked as old or unknown. |
| S-7 SAFE_EXIT | An operator never discards an agent's unfinished or unsaved work without being told first. | Agent lifecycle | Retiring an agent whose work would be lost, or might be, names that work and asks you before going on. Open work that is saved is kept without asking. |
| S-8 EVERY_SYSTEM | An operator or admin can rely on the same Promises on Linux, macOS and Windows. | whole set | The pass or fail proofs of the other Promises pass on a real machine of each kind, including work handed between machines of different kinds. |
| S-9 NO_PERMISSION_BY_MESSAGE | An operator can count on a message or alert never giving an agent permission it did not have. | whole set | An agent told in a message to use the bus for something its role does not allow is refused when it tries. |

## Not supported

- **P-45 NO_ROLLBACK**: An admin cannot count on going back to an earlier version after an upgrade; recovery is by fixing forward.
- **P-46 NO_LOCAL_WALL**: An operator cannot rely on the bus to keep agents under one account out of each other's local files.
- **P-47 NO_CODEX_WAKE**: An operator cannot wake an idle Codex agent with a message; it has to check for messages itself.
- **P-76 NO_GUESSED_SKILL**: An operator cannot expect the bus to know their technical or domain expertise without being told.
- **P-77 NO_COSTS**: An operator or admin cannot rely on the bus for accurate cost or token accounting.
- **P-78 NO_OTHER_SYSTEM**: An admin cannot count on the bus working on any system other than Linux, macOS or Windows.
- **P-79 UPGRADE_WORK**: An admin cannot count on every upgrade working without changes on their side.
- **P-80 NOT_HACKPROOF**: An operator or admin cannot count on the bus withstanding every attack.
- **P-86 NO_LOST_DISK**: An operator cannot get back work that existed only on a machine or disk that is lost, or in files that were erased.

## By area

| Area | Promises |
| --- | --- |
| Operator | P-1 DIRECT, P-2 SEE, P-3 CONTROL, P-6 START, P-7 JOIN, P-9 ASKS, P-11 FIX, P-12 CONTEXT, P-13 ASSIGN, P-14 OPENWK, P-15 ACTS, P-59 CARRY_ON, P-60 LAST_GOOD, P-85 LEFT_BEHIND, P-65 ABANDON, P-81 ONE_OWNER, P-17 PROJECT_LEAD, P-18 PROGRAM_LEAD, P-19 NEW_LEAD, P-56 ADD_AGENTS, P-61 LEAD_RETIRES, P-58 LEAD_TOLD, P-21 BACK, P-23 AUTOSTART, P-24 RETIRE, P-48 LEFTOVER, P-57 KEEP_WORK, P-25 NEEDED, P-26 PRESENT, P-27 HEALTH, P-28 STALL, P-29 WAIT, P-32 DECIDE, P-33 RULING, P-82 RULING_LANDS, P-62 HIGH_WATER, P-63 AGENT_HISTORY, P-35 ROLE, P-83 CUT_OFF, S-1 PROJECT_WALL, S-2 NO_SILENT_LOSS, S-5 NO_TYPED_IDS, S-6 HONEST_STATUS, S-7 SAFE_EXIT, S-8 EVERY_SYSTEM, S-9 NO_PERMISSION_BY_MESSAGE, P-46 NO_LOCAL_WALL, P-47 NO_CODEX_WAKE, P-76 NO_GUESSED_SKILL, P-77 NO_COSTS, P-80 NOT_HACKPROOF, P-86 NO_LOST_DISK |
| Admin | P-4 RUN, P-27 HEALTH, P-38 LIMITS, P-64 ROSTER_CHOICE, P-39 INSTALL, P-40 SETUP, P-41 UPGRADE, P-42 FAILED_UPGRADE, P-84 RECOVER, S-3 KEEP_ON_UPGRADE, S-4 KEEP_SETTINGS, S-8 EVERY_SYSTEM, P-45 NO_ROLLBACK, P-77 NO_COSTS, P-78 NO_OTHER_SYSTEM, P-79 UPGRADE_WORK, P-80 NOT_HACKPROOF |
| Joining | P-6 START, P-7 JOIN, P-9 ASKS, P-11 FIX, P-12 CONTEXT, P-56 ADD_AGENTS, P-35 ROLE, P-39 INSTALL |
| Messaging & work | P-1 DIRECT, P-13 ASSIGN, P-14 OPENWK, P-15 ACTS, P-59 CARRY_ON, P-60 LAST_GOOD, P-85 LEFT_BEHIND, P-65 ABANDON, P-81 ONE_OWNER, P-17 PROJECT_LEAD, P-18 PROGRAM_LEAD, P-19 NEW_LEAD, P-56 ADD_AGENTS, P-61 LEAD_RETIRES, P-58 LEAD_TOLD, P-21 BACK, P-57 KEEP_WORK, P-28 STALL, P-29 WAIT, P-82 RULING_LANDS, P-76 NO_GUESSED_SKILL, P-86 NO_LOST_DISK |
| Wake | P-15 ACTS, P-47 NO_CODEX_WAKE |
| Security | P-3 CONTROL, P-9 ASKS, P-35 ROLE, P-83 CUT_OFF, P-64 ROSTER_CHOICE, P-46 NO_LOCAL_WALL, P-80 NOT_HACKPROOF |
| Screen & UX | P-2 SEE, P-6 START, P-7 JOIN, P-9 ASKS, P-11 FIX, P-25 NEEDED, P-26 PRESENT, P-27 HEALTH, P-32 DECIDE, P-62 HIGH_WATER, P-63 AGENT_HISTORY, P-38 LIMITS, P-64 ROSTER_CHOICE |
| Install & upgrade | P-4 RUN, P-39 INSTALL, P-40 SETUP, P-41 UPGRADE, P-42 FAILED_UPGRADE, P-84 RECOVER, P-45 NO_ROLLBACK, P-78 NO_OTHER_SYSTEM, P-79 UPGRADE_WORK |
| Providers | P-39 INSTALL, P-47 NO_CODEX_WAKE |
| Oversight | P-2 SEE, P-14 OPENWK, P-65 ABANDON, P-58 LEAD_TOLD, P-24 RETIRE, P-48 LEFTOVER, P-25 NEEDED, P-26 PRESENT, P-27 HEALTH, P-28 STALL, P-29 WAIT, P-32 DECIDE, P-33 RULING, P-82 RULING_LANDS, P-62 HIGH_WATER, P-63 AGENT_HISTORY, P-77 NO_COSTS |
| Agent lifecycle | P-59 CARRY_ON, P-60 LAST_GOOD, P-85 LEFT_BEHIND, P-81 ONE_OWNER, P-19 NEW_LEAD, P-61 LEAD_RETIRES, P-21 BACK, P-23 AUTOSTART, P-24 RETIRE, P-48 LEFTOVER, P-57 KEEP_WORK, P-25 NEEDED, P-63 AGENT_HISTORY, P-64 ROSTER_CHOICE, P-86 NO_LOST_DISK |
