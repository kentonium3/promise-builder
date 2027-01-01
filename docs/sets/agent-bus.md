# Agent-bus Promise set, after 1.0 (worked example)

Planned. Last approved on 2027-01-01 as the current draft. It does not say what works today.
Readable copy of `agent-bus.yaml`. Edit that file, not this one.

73 Promises in four tiers, 9 Standing Promises, 9 not supported.

It follows the [version 1.0 set](agent-bus-1.0.md): it holds everything in 1.0 and what is wanted later, not yet split into releases.

P-8, P-16 and P-22 were folded into P-7, P-15 and P-21 on 2026-12-30, and P-74 into P-27 on 2026-12-31. Their IDs are not used again.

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
    - **P-10 FULL**: An operator or admin can see that a project is full before trying to join it. *(also under P-38 LIMITS)*
      - Proof: Given a project at its seat maximum, when the join form opens, then that project is shown as full and cannot be chosen.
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
  - **P-20 SIGNAL**: An admin can connect another app to the bus so that it can alert the agents.
    - Proof: Given an app you have connected, when it sends an alert, then the agents you chose to hear it are told without you.
    - Proof: Given an app you have not connected, when it sends an alert, then the bus refuses it.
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
  - **P-70 KEEP_GOING**: An operator can count on work that doesn't need them carrying on while they are away or a decision is pending.
    - Proof: Given a project waiting for your decision, when other work does not depend on it, then that work carries on.
    - Proof: Given you are away, when an agent finishes a piece of work and more is ready that does not need you, then the next piece is started.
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
  - **P-30 PROVEN**: An operator can see which Promises have been shown to hold and which have not.
  - **P-31 NEXT**: An operator can see what should be done next and why.
  - **P-32 DECIDE**: An operator can rule on everything waiting for their decision from one list.
    - Proof: Given agents in two projects that each need your decision, when you open the list, then both decisions are there and you can rule on each from it.
    - **P-33 RULING**: An operator can find any past ruling, with its reason and what came of it.
      - Proof: Given a ruling made last month, when you search for its subject, then you find the ruling, its reason and what was done because of it.
    - **P-82 RULING_LANDS**: An operator can count on a ruling reaching the work that waits for it, and can see that it did.
      - Proof: Given an agent that is present and has work waiting for your ruling, when you rule, then the agent gets it, and you see that it did and that the work is no longer waiting for you.
      - Proof: Given an agent that is away when you rule, when you look, then you see that the ruling has not reached it yet.
      - Proof: Given a ruling that has not reached an agent, when the agent comes back or its work goes to another agent, then whoever has the work gets the ruling, and you see that they did.
    - **P-71 RULE_ONCE**: An operator can turn a repeated ruling into a rule and not be asked again.
      - Proof: Given a ruling you have made a rule for a program, when the same question comes up in one of its projects, then the rule is followed and you are not asked.
      - Proof: Given a question that needs your judgment and that no rule or earlier ruling settles, when it comes up, then you are asked.
    - **P-73 WAITED**: An operator can see how often, and for how long, work has waited on them.
      - Proof: Given work that waited on you twice and has since moved on, when you look at its history, then both waits are listed with how long each lasted.
  - **P-34 PHONE**: An operator gets a decision that needs them on their phone.
  - **P-49 ROSTER**: An admin can see every program and project, and which agents on which machines work in each.
  - **P-50 ATTENTION**: An admin can tell which agents need attention and which can be left alone.
    - **P-51 WHY_QUIET**: An admin can find out why an agent has gone quiet without asking its lead.
      - Proof: Given an agent that has gone quiet, when you look at it, then you see when it was last heard from, how long it has been quiet, whether it said it would pause, and the cause or that the cause is not known.
    - **P-52 HOLDING_UP**: An admin can see what a quiet agent is holding up.
      - Proof: Given a quiet agent that is its project's only one, when you look at it, then you see that the project has no other agent working.
      - Proof: Given a quiet agent whose work others are waiting for, when you look at it, then you see who is waiting.
      - Proof: Given a quiet agent that nobody is waiting for, when you look at it, then you see that nobody is known to be waiting, and which other work is still reporting progress.
    - **P-53 RESPONDING**: An admin can check from the bus whether an agent is still responding.
      - Proof: Given an agent that is responding, when you check it, then you are told that it answered.
      - Proof: Given an agent that is not responding, when you check it, then you are told that it did not answer.
    - **P-54 WHERE_TO_GO**: An admin knows which machine and session to go to when the bus can't explain an agent's silence.
      - Proof: Given an agent that does not answer and no cause known to the bus, when you look at it, then you see its machine and its session.
  - **P-55 MOVING**: An operator can see whether work toward a Promise is still moving.
    - Proof: Given a Promise with others below it, when you look at it, then you see when the last of them was shown to hold and how long the current one has been worked on.
    - Proof: Given a Promise with none below it, when you look at it, then you see when the last piece of its work was finished and how long the current one has been going.
  - **P-62 HIGH_WATER**: An operator can see the most agents a project has had at one time.
    - Proof: Given a project that grew to five agents and is now at two, when you look at it, then you see that its highest number was five.
    - **P-63 AGENT_HISTORY**: An operator can see when each agent was added to a project or retired from it, and by whom.
      - Proof: Given a project whose lead has added and retired agents, when you open its history, then each addition and retirement is listed with its time and who did it.
  - **P-68 TOO_LONG**: An operator is told when work on an outcome is taking longer, or more attempts, than expected, not counting time spent waiting.
    - Proof: Given work that has passed its expected time, when it is still going, then you are told without looking.
    - Proof: Given work that has used less than its expected time, when it has also waited a long time for someone else, then it is not reported as taking too long.
    - Proof: Given work that has repeated a step more times than expected, when it is still within its expected time and nothing has failed, then you are told.
  - **P-72 OPTIONS**: An operator gets the reason and the options with every problem that needs them.
    - Proof: Given a problem that needs you, when you open it, then you see why it needs you, what caused it or that the cause is not known, and what you can do.
  - **P-75 YOUR_TASKS**: An operator can see the tasks waiting on them, not only the decisions.
    - Proof: Given work that needs you to do something yourself, such as open an account, when you look, then the task is listed with the work it holds up.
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
    - **P-36 UNAPPROVE**: An operator can take back an approval they gave for a role.
      - Proof: Given an approval you have taken back, when an agent next asks for that role, then it needs your approval again.
  - **P-83 CUT_OFF**: An operator can cut off an agent or a machine so that it can do nothing more on the bus.
    - Proof: Given an agent that is working, when you cut it off, then everything it tries on the bus from then on is refused.
    - Proof: Given a lost machine you have cut off, when it connects again, then no agent on it can do anything on the bus until you allow it.
    - Proof: Given an agent with open work, when you cut it off, then that work is still open and can be given to another agent.
  - **P-37 RULES**: An operator can change a project's rules and have the agents already in it, Claude or Codex, take them up.
  - **P-38 LIMITS**: An admin can set up projects and programs, with their names and seat limits, in one screen.
    - Proof: Given no project and no program, when you enter a name for each and the project's seat limit in the screen, then both exist as you entered them.
    - **P-10 FULL**: An operator or admin can see that a project is full before trying to join it. *(also under P-7 JOIN)*
  - **P-64 ROSTER_CHOICE**: An admin can choose whether leads may add and retire agents, for the whole system or for one project.
    - Proof: Given nobody has changed the setting, when a lead adds an agent within the project's limit, then the agent joins.
    - Proof: Given it is off for the system, when a lead in a project with no setting of its own tries to add or retire an agent, then it is refused.
    - Proof: Given a project with its own setting, when that differs from the system's, then the project's setting decides.
- **P-4 RUN**: An admin can run the bus on their own machines and keep it current.
  - Broken if: You have to rebuild projects by hand after an upgrade.
  - Broken if: You cannot apply a new version to the bus you already have.
  - **P-27 HEALTH**: An operator or admin can see, separately, whether the bus and each project and program are working. *(also under P-2 SEE)*
  - **P-39 INSTALL**: An admin can set up a machine for its Claude and Codex agents with one installer. *(also under P-5 VENDOR)*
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
- **P-5 VENDOR**: An operator is not locked to one AI vendor.
  - Broken if: Changing an agent's vendor means setting the project up again.
  - **P-39 INSTALL**: An admin can set up a machine for its Claude and Codex agents with one installer. *(also under P-4 RUN)*
  - **P-43 MIXED**: An operator can have Claude and Codex agents work in the same project.
    - **P-44 CODEXOK**: An operator can leave a Codex agent exchanging messages without approving each one.
      - Proof: Given a Codex session that is set up, when it replies to a message, then no approval prompt appears.
- **P-66 ON_COURSE**: An operator can count on a program staying pointed at its goal from first idea to tested result.
  - Broken if: The program's finished result turns out not to serve its goal.
  - Broken if: You have to read an agent's transcript to discover that work has drifted.
  - **P-67 DRIFT**: An operator is told when work is drifting from its program's goal.
    - Proof: Given a recorded goal that customers can order without an account, when work is proposed that would make every customer create one, then you are told which work conflicts with which goal before it goes ahead.
    - Proof: Given the same goal, when work is proposed that only offers an optional account, then you are not warned.
  - **P-69 RIGOR**: An operator can set how much rigor a program or project gets, including when to stop.
    - Proof: Given two projects set to different levels, when both have passed their required checks, then the lower one stops there and the higher one goes on to the extra checks its level asks for.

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
| Operator | P-1 DIRECT, P-2 SEE, P-3 CONTROL, P-5 VENDOR, P-66 ON_COURSE, P-6 START, P-7 JOIN, P-9 ASKS, P-10 FULL, P-11 FIX, P-12 CONTEXT, P-13 ASSIGN, P-14 OPENWK, P-15 ACTS, P-59 CARRY_ON, P-60 LAST_GOOD, P-85 LEFT_BEHIND, P-65 ABANDON, P-81 ONE_OWNER, P-17 PROJECT_LEAD, P-18 PROGRAM_LEAD, P-19 NEW_LEAD, P-56 ADD_AGENTS, P-61 LEAD_RETIRES, P-58 LEAD_TOLD, P-21 BACK, P-23 AUTOSTART, P-24 RETIRE, P-48 LEFTOVER, P-57 KEEP_WORK, P-25 NEEDED, P-26 PRESENT, P-27 HEALTH, P-28 STALL, P-29 WAIT, P-30 PROVEN, P-31 NEXT, P-32 DECIDE, P-33 RULING, P-82 RULING_LANDS, P-34 PHONE, P-55 MOVING, P-62 HIGH_WATER, P-63 AGENT_HISTORY, P-67 DRIFT, P-69 RIGOR, P-68 TOO_LONG, P-70 KEEP_GOING, P-71 RULE_ONCE, P-72 OPTIONS, P-73 WAITED, P-75 YOUR_TASKS, P-35 ROLE, P-83 CUT_OFF, P-36 UNAPPROVE, P-37 RULES, P-43 MIXED, P-44 CODEXOK, S-1 PROJECT_WALL, S-2 NO_SILENT_LOSS, S-5 NO_TYPED_IDS, S-6 HONEST_STATUS, S-7 SAFE_EXIT, S-8 EVERY_SYSTEM, S-9 NO_PERMISSION_BY_MESSAGE, P-46 NO_LOCAL_WALL, P-47 NO_CODEX_WAKE, P-76 NO_GUESSED_SKILL, P-77 NO_COSTS, P-80 NOT_HACKPROOF, P-86 NO_LOST_DISK |
| Admin | P-4 RUN, P-10 FULL, P-20 SIGNAL, P-27 HEALTH, P-49 ROSTER, P-50 ATTENTION, P-51 WHY_QUIET, P-52 HOLDING_UP, P-53 RESPONDING, P-54 WHERE_TO_GO, P-38 LIMITS, P-64 ROSTER_CHOICE, P-39 INSTALL, P-40 SETUP, P-41 UPGRADE, P-42 FAILED_UPGRADE, P-84 RECOVER, S-3 KEEP_ON_UPGRADE, S-4 KEEP_SETTINGS, S-8 EVERY_SYSTEM, P-45 NO_ROLLBACK, P-77 NO_COSTS, P-78 NO_OTHER_SYSTEM, P-79 UPGRADE_WORK, P-80 NOT_HACKPROOF |
| Joining | P-6 START, P-7 JOIN, P-9 ASKS, P-10 FULL, P-11 FIX, P-12 CONTEXT, P-56 ADD_AGENTS, P-35 ROLE, P-36 UNAPPROVE, P-39 INSTALL |
| Messaging & work | P-1 DIRECT, P-13 ASSIGN, P-14 OPENWK, P-15 ACTS, P-59 CARRY_ON, P-60 LAST_GOOD, P-85 LEFT_BEHIND, P-65 ABANDON, P-81 ONE_OWNER, P-17 PROJECT_LEAD, P-18 PROGRAM_LEAD, P-19 NEW_LEAD, P-20 SIGNAL, P-56 ADD_AGENTS, P-61 LEAD_RETIRES, P-58 LEAD_TOLD, P-21 BACK, P-57 KEEP_WORK, P-28 STALL, P-29 WAIT, P-82 RULING_LANDS, P-69 RIGOR, P-70 KEEP_GOING, P-43 MIXED, P-76 NO_GUESSED_SKILL, P-86 NO_LOST_DISK |
| Wake | P-15 ACTS, P-34 PHONE, P-47 NO_CODEX_WAKE |
| Security | P-3 CONTROL, P-9 ASKS, P-20 SIGNAL, P-35 ROLE, P-83 CUT_OFF, P-36 UNAPPROVE, P-37 RULES, P-64 ROSTER_CHOICE, P-44 CODEXOK, P-46 NO_LOCAL_WALL, P-80 NOT_HACKPROOF |
| Screen & UX | P-2 SEE, P-6 START, P-7 JOIN, P-9 ASKS, P-10 FULL, P-11 FIX, P-25 NEEDED, P-26 PRESENT, P-27 HEALTH, P-32 DECIDE, P-49 ROSTER, P-50 ATTENTION, P-51 WHY_QUIET, P-52 HOLDING_UP, P-53 RESPONDING, P-54 WHERE_TO_GO, P-55 MOVING, P-62 HIGH_WATER, P-63 AGENT_HISTORY, P-73 WAITED, P-75 YOUR_TASKS, P-38 LIMITS, P-64 ROSTER_CHOICE |
| Install & upgrade | P-4 RUN, P-39 INSTALL, P-40 SETUP, P-41 UPGRADE, P-42 FAILED_UPGRADE, P-84 RECOVER, P-45 NO_ROLLBACK, P-78 NO_OTHER_SYSTEM, P-79 UPGRADE_WORK |
| Providers | P-5 VENDOR, P-39 INSTALL, P-43 MIXED, P-44 CODEXOK, P-47 NO_CODEX_WAKE |
| Oversight | P-2 SEE, P-66 ON_COURSE, P-14 OPENWK, P-65 ABANDON, P-58 LEAD_TOLD, P-24 RETIRE, P-48 LEFTOVER, P-25 NEEDED, P-26 PRESENT, P-27 HEALTH, P-28 STALL, P-29 WAIT, P-30 PROVEN, P-31 NEXT, P-32 DECIDE, P-33 RULING, P-82 RULING_LANDS, P-34 PHONE, P-49 ROSTER, P-50 ATTENTION, P-51 WHY_QUIET, P-52 HOLDING_UP, P-53 RESPONDING, P-54 WHERE_TO_GO, P-55 MOVING, P-62 HIGH_WATER, P-63 AGENT_HISTORY, P-67 DRIFT, P-69 RIGOR, P-68 TOO_LONG, P-70 KEEP_GOING, P-71 RULE_ONCE, P-72 OPTIONS, P-73 WAITED, P-75 YOUR_TASKS, P-77 NO_COSTS |
| Agent lifecycle | P-59 CARRY_ON, P-60 LAST_GOOD, P-85 LEFT_BEHIND, P-81 ONE_OWNER, P-19 NEW_LEAD, P-61 LEAD_RETIRES, P-21 BACK, P-23 AUTOSTART, P-24 RETIRE, P-48 LEFTOVER, P-57 KEEP_WORK, P-25 NEEDED, P-50 ATTENTION, P-51 WHY_QUIET, P-53 RESPONDING, P-54 WHERE_TO_GO, P-63 AGENT_HISTORY, P-64 ROSTER_CHOICE, P-86 NO_LOST_DISK |
