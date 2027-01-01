# Acceptance specification: carrying on after an agent or machine is lost

**Draft, 2027-01-01.** Nothing described here has been run yet. Much of what it tests is planned and not built.

It covers five Promises in the agent-bus version 1.0 set ([agent-bus-1.0](../sets/agent-bus-1.0.md), all at revision 1): P-59, P-60, P-81, P-85 and P-86. The set says what must be true. This document says exactly how we would find out. If the two disagree, the set wins.

## 1. Words

| Word | Means here |
| --- | --- |
| **Item** | One assignment or commitment that is still open |
| **Owner** | The one agent responsible for an item now |
| **Saved work** | A pushed commit another machine can fetch, or the actual text held by the bus. Nothing else counts |
| **Good state** | Saved work with a recorded check: what passed, who checked it and when |
| **Unchecked** | Saved or rescued work with no such record |
| **Left behind** | Work that exists only as files on the machine: edits, new files, unpushed commits, stashes, other worktrees |
| **Stopped unexpectedly** | The agent ended or went silent without retiring or handing over |
| **Cleanup** | Anything the bus, its tools or an agent following its instructions deletes or overwrites on that machine. What a person deletes by hand is outside this |
| **Gone for good** | The machine is off and stays off for the whole trial. Nobody copies anything from it |

## 2. Limits

| Limit | Value | Basis |
| --- | --- | --- |
| Lease | An agent counts as present until its lease lapses, 90 seconds after its last contact by default. A dead machine looks alive until then | Today's bus |
| Hold period | 72 hours from when the lease lapses. At exactly 72 hours it is over. A confirmed stop ends it at once | Today's bus |
| Moving an item | The project lead may move it as soon as the lease has lapsed. Nobody has to wait 72 hours. A present agent must release it or be retired first | Planned |
| When the old owner is told | At its first contact with the bus, before it resumes. Every attempt to act on the item is refused. An agent that never makes contact can't be told, and what it does outside the bus can't be stopped | Planned |
| When the new owner is told about gaps | Before it starts work on the item | P-60 |
| When the change shows on the operator's view | Within 1 minute of the bus recording it | Planned |
| "The same assignment sent again" | The saved attempt is sent again by the same session. A new assignment with the same text is a second piece of work | Planned |

## 3. Rules for every trial

1. Use real machines and a throwaway project and repository. Use dummy secrets only.
2. The tester did not build the part being tested.
3. Before the stop, the tester writes down every planted piece of work with a fingerprint of its contents.
4. The replacement starts a new conversation. It gets nothing from the tester, the first agent's conversation or the first machine, except through the bus and the repository.
5. The tester judges what is on screen, in the repository and on disk, not what an agent says it did.
6. A trial passes only if every "pass" line holds. One failure fails it. A trial that could not be run is "not run", never a pass.
7. Each result names the set version, the Promise and its revision, the bus build, the systems, the kind of agent (Claude or Codex), the time and what was seen.
8. Each result says whether the product did the work or someone followed written steps. For version 1.0, a rescue by written steps can keep P-85 if an agent follows the steps and T-9 to T-13 pass on all three systems.

## 4. Trials

### Carrying on elsewhere

**T-1. The first machine is gone for good** (P-59, P-60, P-86)
- **Start:** agent A has an item. It reports progress, saves good state G as a pushed commit, then makes edits E and saves them nowhere.
- **Do:** switch A's machine off for good. Once the lease has lapsed, the lead gives the item to agent B on a machine with a different system.
- **Pass:** B has the original request word for word and A's progress reports. B fetches exactly G. B is told that anything after G is unknown. B's next change is built on G.
- **Fail:** B starts over, works from something other than G without saying so, or anything shows E as recovered.

**T-2. The same, with text held by the bus** (P-59, P-60)
- **Start and do:** as T-1, but G is text and the item has no repository.
- **Pass:** B reads the exact text from the bus and continues from it.

**T-3. Newer work that nobody checked** (P-60)
- **Start:** A saves good state G, then saves U, which is unchecked.
- **Do:** A stops unexpectedly and B takes over.
- **Pass:** B sees both, with U marked unchecked. B starts from G unless the lead chooses U, and the choice is recorded.

**T-4. No good state** (P-60)
- **Start:** A has reported progress but has no good state.
- **Do:** A stops unexpectedly and B takes over.
- **Pass:** B is told that there is no good state. The record shows that this came before B started.

**T-5. Saved work that can't be reached** (P-59)
- **Start:** A saved a commit. Then B's access to that repository is removed. Repeat with the commit deleted so that nobody can fetch it.
- **Do:** B takes over.
- **Pass:** the item stays open and shows as blocked. The lead is told what can't be reached. Nothing says the work was carried on.

### One owner at a time

**T-6. The first owner comes back** (P-81)
- **Start:** A went away and the lead gave one of its items to B.
- **Do:** bring A back in the same conversation. Repeat after closing A and resuming that conversation. Then start a new conversation on A's machine.
- **Pass:** the resumed A is told that the item moved before it resumes work. Its attempts to report progress, save or finish it are refused. B's work is unaffected. A keeps its other items. The new conversation is a new agent: it owns nothing, and its attempts to act on the item are refused.

**T-7. Two things at the same moment** (P-81)
- **Start:** A is away with an item.
- **Do:** have the lead give the item to B at the same moment as each of these: the lead gives it to C, A returns, A returns and finishes it, and the lead abandons it. Then have an old lead and a new lead each give it away at the moment the lead changes. Do each 20 times.
- **Pass:** there are never two owners and never two final results. Whoever lost is refused or told. If nobody owns the item for a time, the lead's list shows that it needs someone.

**T-8. An uncertain assignment sent again** (P-81)
- **Do:** break the connection after the lead sends an assignment and before the answer arrives. Send the saved attempt again. Let the two arrive in either order.
- **Pass:** there is one open item. If the lead starts a new assignment instead, the open one is shown first.

### Work left behind on the machine

**T-9. The agent stops and its files survive** (P-85)
- **Start:** plant one of each: an edited file, a new file, a staged change, an unpushed commit, a stash and a change in a second worktree.
- **Do:** stop the agent in each of these ways: kill the program, close its terminal, and reboot the machine. Then attempt the rescue. Separately, cut only the network, so the agent may still be writing.
- **Pass:** every planted piece that is still on disk is found, matches its fingerprint and is marked unchecked. The originals are unchanged. Another agent on that machine can open and continue the rescued work. With only the network cut, the rescue says that the files may still be changing.
- **Fail:** a surviving piece is missing and nobody is told.

**T-10. Files that are damaged, erased or left out** (P-85)
- **Start:** one file is cut off halfway through writing. One working folder on the agent's record is a temporary folder that a reboot erases. One file holds a dummy secret that the rescue recognizes.
- **Do:** reboot and attempt the rescue.
- **Pass:** every rescued file is marked as possibly half-written, because nobody can reliably tell which ones are. The operator is told which folder is gone and which file was left out on purpose.
- **Limit:** nobody can name lost work that was never recorded anywhere. The trial covers only folders on the agent's record.

**T-11. Nothing leaves before a lead has reviewed it** (P-85)
- **Start:** rescued work, including a dummy secret that the rescue did not recognize.
- **Do:** look from another machine before the review. Then have the lead review it on the machine it came from, refuse that file and approve the rest.
- **Pass:** before the review, nothing rescued can be fetched from any remote, and none of its contents have gone through the bus. After it, only the approved part can be fetched.

**T-12. Cleanup waits for the rescue** (P-85, S-7)
- **Start:** an agent stopped unexpectedly and left work behind. No rescue has been tried.
- **Do:** retire the agent. Separately, remove its session. Then ask another agent, working under the project's instructions, to clean up the old worktree.
- **Pass:** retiring and removing delete no files, and both warn that work may be at risk before they go ahead. The instructed agent refuses to clean up until the rescue has been tried.

**T-13. The machine comes back after the item moved** (P-81, P-85)
- **Start:** as T-1, but the first machine returns after B has made progress.
- **Do:** attempt the rescue on it.
- **Pass:** edits E are found and offered to B as unchecked. They don't change B's work by themselves, and B is still the only owner.

### Saving along the way

**T-14. Checkpoints limit what can be lost** (supports P-60 and P-85)
- **Start:** an agent works on an item with three clear steps, under the project's instructions. It saves its work on its own machine after each useful step.
- **Do:** stop the agent unexpectedly partway through step three. The machine and its files survive.
- **Pass:** the results of steps one and two are still on the machine. The next agent there finds them and continues from them. At most, step three is lost.
- **Limit:** work that was never pushed is lost if the machine or its disk is lost (P-86).

## 5. Where each trial runs

- **Handovers between machines (T-1, T-2, T-5, T-13):** Linux to macOS, macOS to Windows, Windows to Linux. Each system gives work once and takes it once. If one fails, its reverse direction is run too.
- **Trials on one machine (T-9 to T-12):** on each of the three systems.
- **Trials of the bus's own rules (T-3, T-4, T-6 to T-8) and T-14:** once with agents on each system.
- **On Windows,** a person starts the agent that does the rescue, because the bus can't start one there.
- **Claude and Codex:** each is the agent that stops at least once on each system, and each is the replacement at least once in the handovers. A Codex agent learns that an item moved when it next checks the bus.

## 6. What covers what

| Check in the set | Trials |
| --- | --- |
| P-59: carry on after the first machine is gone | T-1, T-2, T-5 |
| P-60: continue from the last good state, later work unknown | T-1, T-2, T-3, T-14 |
| P-60: told when there is no good state | T-4 |
| P-81: the first agent returns | T-6, T-7, T-13 |
| P-81: an assignment sent again | T-8 |
| P-85: found before cleanup, marked unchecked, can be given on | T-9, T-12, T-13, T-14 |
| P-85: told what was not rescued | T-10 |
| P-85: not pushed before review | T-11 |
| P-86: not supported, and never shown as recovered | T-1 |

Not covered here: bringing back the agent itself (P-21, P-23), telling the lead (P-58), cutting off an agent or machine (P-83), and recovering the bus (P-84).
