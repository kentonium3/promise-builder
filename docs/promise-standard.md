---
doc_type: rfc
status: draft
version: 0.15.0
created: 2026-12-29
---

# The Promise standard (draft 0.15)

**Status:** approved on 2027-01-01 as the current draft. It follows draft 0.14, approved the same day, and settles
in R-3 that a change to only a Promise's name or parents keeps its revision number. Items marked **[proposed]** are the
draft's own suggestion and have not been ruled on.

## 1. What this is for

A **Promise** is a plain sentence about what will be true for a person. A **Promise set** is the
group of Promises a product, project or program commits to.

A set is not a to-do list. Nothing is checked off and removed. It is a committed set of
expectations that the work is built against and can be measured against at any later time. The set
for version 1.5 says what 1.5 promises, permanently. That is what makes it possible to say how 1.6
differs, and what the policy for 1.5 still is.

The same set can guide building, drive QA scenarios, and be what results are tracked against. This
standard says what a Promise and a set are, so that every tool reads them the same way. It does not
say how they are stored, who does the work, or how the work is kept moving.

MUST, SHOULD and MAY have their BCP 14 meanings when written in capitals.

## 2. Writing a Promise

| Test | A Promise | Not a Promise |
| --- | --- | --- |
| Says what will be true | "An operator gets an agent back with its work." | "Add a resume command." (a task) |
| Names a person who would notice | "An admin can…" | "The store uses format 9." (a mechanism) |
| States value, not feeling | "…without typing any ID." | "Operators feel confident." |
| Can be shown false | "A full project cannot be chosen." | "Joining is intuitive." |
| Makes one claim | "An admin can set seat limits." | "Joining is fast, safe and clear." |
| Stays true after delivery | "Upgrades keep projects." | "As a user I want upgrades…" (closed when built) |
| Says something of its own | A sentence you could break | "Security" (an area label) |

Some fragments in the middle column are shortened to show one test. A full Promise passes them all.

A one-off result, such as a finished migration, is work. The Promise is what stays true because of
it: "An admin finds every project in the new version."

### 2.1 Promise or specification?

**A Promise says what a person can count on. A specification says what the product must do to make that
true.** A Not-supported Promise (3.2) says what a person cannot count on.

This sets the floor for a set. Stop adding Promises when the next sentence down would only say how the
one above it is kept, or how to check it. The floor is about what a sentence says, not how many tiers
down it sits.

A sentence below the floor fails at least one of these tests:

1. **Redesign.** If it were built a completely different way, would the person still want this to be true?
   If not, it is specification or design.
2. **Loss.** If only this failed and everything above it held, would the person have lost something they
   were counting on? If not, it is a detail of its parent.
3. **Restatement.** Does it say something its parent does not? If it only shows the parent working, it is
   proof.

The second and third tests compare a Promise with its parents, so they apply only where it has one.

| Level | Says | Example |
| --- | --- | --- |
| Promise | What a person can count on | "An operator can have interrupted work continue from its last known good state." |
| Proof | A case that shows it holding or failing | An agent vanishes. The next one continues from the last recorded state. |
| Specification | Exact behavior, limits and edge cases | What counts as a recorded state, and who may write one |
| Design | How it is built | Which record holds it |

A specification can change with every redesign while the Promise above it stays the same. Each item in a
specification should name the Promise it serves, by ID.

A specific detail still belongs in a Promise when it is the thing the person values. "An operator is never
asked to type an ID" is specific, but the operator would notice at once if it broke.

## 3. The parts

### 3.1 IDs and names

Every Promise has a permanent ID, such as `P-14`, and usually a name, such as "Install". Everything
that refers to a Promise uses the ID. The name is only there to help people, so it can stay short and
can change without breaking anything. Tools should show both.

IDs are given out in order, by the one place where the set is written. The number says nothing about
order or importance.

### 3.2 Types

- **Promise:** the ordinary type. It sits in the tree.
- **Standing Promise:** applies to everything in the set, or to everything in named areas. It does
  not sit in the tree. "Standing" says how widely it applies, not how long it lasts: every Promise
  lasts.
- **Not-supported Promise:** says plainly what a person cannot rely on. "An admin cannot reverse an
  upgrade; recovery is by fixing forward." It stays in the set like any other, because it informs
  policy for that release. It does not sit in the tree. That it stays is ruled; making it a type of
  its own is **[proposed]**.

### 3.3 Areas

An **area** is a label. It has a name and no sentence. There are two lists, kept apart:

- **Roles:** the people a Promise is for, such as operator or admin.
- **Topics:** what it is about, such as security or installation.

### 3.4 The tree

Only ordinary Promises sit in the tree. One may sit under one or more parents. An ordinary Promise
with no parent is top tier. The standard sets no number of tiers. Three is usual.
Every other Promise is one tier below its lowest parent **[proposed]**.

Children that hold do not prove that their parent holds. A parent is judged on its own proof.

### 3.5 Proof

- A **top-tier** Promise uses "broken if you see" statements: "You have to copy text from one agent's
  window into another's." One sighting shows the Promise is broken. No sightings does not show that it
  holds.
- For **any other** Promise, proof is optional. Where given, it is a check that can pass or fail, for
  example Given / When / Then.

Give enough cases to show the Promise holding or failing, not every combination. The full list of
combinations is specification.

Proof is attached to a Promise. It is not the Promise. Results are kept elsewhere and point to it.

### 3.6 Sets and releases

A set belongs to one product, project or program, and to one version of it. A project need not be a
product, and its version may be a milestone or a date.

- A **planned** set can still change.
- A **committed** set cannot. Later versions get their own set.

A later set starts from the last one. The two sets are compared directly, whatever edits came between:

| Result | Meaning |
| --- | --- |
| Carried | Same Promise, unchanged except perhaps its name or its parents |
| Reworded | Same meaning, new words |
| Changed | Same Promise, different meaning, scope or proof |
| Added | Not in the last set |
| Dropped | In the last set, not in this one |

Dropping a Promise from 1.6 does not touch the 1.5 set. A committed Promise that turns out to be
false is broken. It is not edited or removed.

## 4. Required core

### Promise

- **R-1.** A Promise MUST have an ID that is unique within its product, project or program. The ID
  MUST be short and MUST NOT describe the Promise. It MUST NOT change, and MUST NOT be reused for a
  different Promise. References MUST use the ID, never the name.
- **R-2.** A Promise SHOULD have a name: a short label for people. Names need not be unique. A name MAY
  change without a new revision, except in a committed set, which keeps the names it was committed with.
- **R-3.** A Promise MUST have a revision number. A revision listed in a committed set, or named
  by a recorded result, MUST NOT change, and MUST stay readable. Any later edit MUST use a new revision
  number, unless it changes only the name (R-2), the parents (R-7), or both. Such an edit MUST keep the revision
  number. Drafting edits before that need no history.
- **R-4.** Where a set lists a different revision of a Promise than the set it follows, it MUST say
  whether the Promise is reworded or changed between those two sets.
- **R-5.** A Promise MUST have one statement, a type, and at least one role.
- **R-6.** A Promise MAY have topics and proof. A top-tier Promise SHOULD have at least one "broken
  if you see" statement.
- **R-7.** An ordinary Promise MAY name one or more parents, by ID. A parent MUST be an ordinary
  Promise in the same set. Parents MUST NOT form a loop. Where a Promise sits belongs to the set: different
  parents in another set do not make it changed, and need no new revision.
- **R-8.** A Promise MUST NOT carry a status, result or completion figure. Those are worked out from
  evidence.
- **R-20.** A Promise SHOULD pass the tests in section 2.1. What fails them SHOULD NOT be a
  Promise of its own. It belongs in proof, specification or design.

### Areas

- **R-9.** An area MUST have a name that no other area in the set uses, and MUST NOT have a statement. Each area MUST be either a role or
  a topic. A role MUST stand for people, never a system or an agent. Every area a Promise names MUST be
  defined in its set.

### Standing Promises

- **R-10.** The ID of a Standing Promise MUST be `S-` and a number. Every other ID MUST be `P-` and a
  number.
- **R-11.** Standing and Not-supported Promises MUST NOT have parents or children.
- **R-12.** A Standing Promise MUST say what it applies to: the whole set, or one or more areas. With
  several areas it applies to the Promises that carry all of them. What it applies to is separate
  from the roles it is for.
- **R-13.** Where a spec-kitty charter is present, a Standing Promise MUST be available in the
  charter's directive format. Appendix A gives the field mapping.

### Sets

- **R-14.** A set MUST name what it is for, its version, and whether it is planned or committed. It
  MUST list exactly one revision of every Promise in it, including Standing Promises and what is not
  supported. There MUST be only one set for each version of the same thing.
- **R-15.** A committed set MUST NOT change, and MUST stay readable. Delivering, testing or breaking
  a Promise MUST NOT remove it.
- **R-16.** A set that follows another MUST name it, by what it is for and its version. Every Promise in either set MUST be reportable
  as carried, reworded, changed, added or dropped. A dropped or changed Promise SHOULD have a reason.

### Tools

- **R-17.** A set MUST have one place where it is written. Copies MUST NOT be edited as if they were
  the source.
- **R-18.** A tool that cannot read part of a set MUST say so. It MUST NOT skip that part silently.
- **R-19.** A result MUST name the set (what it is for and its version), the Promise and its revision.

## 5. Example

Not normative. The field names are not settled.

```json
{
  "for": "example-bus",
  "version": "1.6",
  "state": "planned",
  "follows": { "for": "example-bus", "version": "1.5" },
  "areas": { "roles": ["Operator", "Admin"], "topics": ["Joining", "Install & upgrade"] },
  "promises": [
    { "id": "P-1", "name": "Run the bus", "rev": 1, "type": "promise", "roles": ["Admin"], "topics": ["Install & upgrade"],
      "statement": "An admin can run the bus on their own machines and keep it current.",
      "broken_if": ["You have to rebuild projects by hand after an upgrade."] },
    { "id": "P-2", "name": "Install", "rev": 2, "change": "reworded", "type": "promise", "parents": ["P-1"],
      "roles": ["Admin"], "topics": ["Install & upgrade", "Joining"],
      "statement": "An admin can set up a machine for its agents with one installer.",
      "proof": ["Given a new machine, when the installer finishes, then an agent on it can join a project."] },
    { "id": "S-1", "name": "No typed IDs", "rev": 1, "type": "standing", "roles": ["Operator"],
      "applies_to": "whole set",
      "statement": "An operator is never asked to type an ID.",
      "proof": ["Wherever an operator would need an ID they are offered a choice, and can finish without typing one."] },
    { "id": "P-3", "name": "No rollback", "rev": 1, "type": "not-supported", "roles": ["Admin"], "topics": ["Install & upgrade"],
      "statement": "An admin cannot reverse an upgrade; recovery is by fixing forward." }
  ],
  "dropped": [ { "id": "P-4", "name": "Paste to join", "rev": 1, "reason": "The join form replaces it." } ]
}
```

## 6. Left out of the core

These parts of earlier drafts are not required. They could return as an optional, stricter layer once real use
shows a need: content fingerprints, versioned check plans, rules for judging and expiring evidence,
measured targets with baselines, composition rules for parents, agreement between scopes, and
reporting rules.

**Approvals** are not in this standard. Who approves a Promise or a set, and the record of it, will
belong to Decisions. Until then, this standard can show what was committed but not who approved it.

**Rigor levels** (crude, lean, balanced, commercial-grade) are named but not defined, so they are not
here. The first prototype uses balanced.

## 7. Open

1. Should a "broken if you see" sighting be recorded against the top-tier Promise? **[proposed]**
   Yes, as a result under R-19, never inside the Promise.
2. May a point release drop or weaken a Promise? **[proposed]** Yes, if the comparison shows it with
   a reason.
3. Should Not-supported be its own type? **[proposed]** Yes.
4. How does a Promise relate to Wayfinder's Objective and Product Promise? Not needed for the core.

## Appendix A. Standing Promise as a charter directive

Checked on 2026-12-29 against the directive schema (version 1.0) in an installed
spec-kitty build. An example Standing Promise passed. The schema's current upstream source was not found, so
check again before building.

| Directive field | From the Standing Promise |
| --- | --- |
| `schema_version` | `1.0` |
| `id` | ID, such as `S-1` |
| `title` | Name. The format requires one, so a Standing Promise used this way needs a name |
| `intent` | Statement |
| `enforcement` | `required` |
| `scope` | What it applies to, as text |
| `validation_criteria` | Proof. Left out when there is none |

The format accepts no other fields, so it has no place for roles or a revision. **[proposed]** The
directive is a copy: a reader finds both by looking up the ID in the set.
