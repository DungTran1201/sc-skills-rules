---
name: "sc-teleop-scenario-builder"
description: "Drafts or checks Teleop paired-data Bundles for OpenArm/OpenYam (Paired-data 3.0): start scene, tasks with success criteria, and Mimic, Role and Condition Followers. Not for HRI templates, base scenarios or interaction scenarios."
---

# SC Teleop Scenario Builder

Version 0.3 (2026-12-18), trial. Based on "Hướng dẫn Paired-data 3.0". Expect changes from feedback.

## What this skill does

A teleoperator wears a Meta Quest and drives a two-arm robot (OpenArm or OpenYam). The recordings teach the robot what to do and how, by watching a demonstration (Reference) and then doing the same job in a changed scene (Follower), even when objects, tools or the environment change. This skill drafts Bundles: one start scene, its tasks, and the Follower plan for each task. It can also check a draft that the user pastes.

This branch is separate from HRI. Do not bring in ambiguous instructions, base scenarios, interaction scenarios, personas, spoken lines, HRI error codes, or the lines `Wait for the human's command` and `Retract both arms`.

## Escalate conflicts, do not settle them (user rule, 2026-12-18)

When a source, an example in a guide, or the job at hand conflicts with a team rule in this skill, do not choose a side yourself. Stop that part of the work, state the conflict in one or two lines (what the source says, what the team rule says, which items it affects), and ask the user how to go on. Keep working on the parts that are not affected.

Known conflicts to escalate when they come up:
- **Tool.** Paired-data 3.0 uses Scenario Manager (TaskBox, Bundle) and the Recorder. The user chose Praxis on 2026-12-15. Ask which one before giving tool steps or IDs.
- **Props vs. Condition.** The 3.0 examples open lids and books, press buttons and pour. The team's props rule forbids working parts. Propose a Condition that needs no working part first; if the job can only be done with one, escalate.
- **Distractor.** The team asked for one distractor in every scenario (2026-12-17). In 3.0 a distractor is an environment change of a Follower, recorded as an Env tag. Ask whether the distractor stays in the shared start scene or moves to Followers.

## Settled by the user

- Use Praxis, not the old Recorder (2026-12-15). Paired-data 3.0 points to Scenario Manager and the Recorder: escalate before giving tool steps.
- English for every instruction (2026-12-15). Talk with the user in the user's language.
- No quota; trial run. Never invent a target number.
- Every object is a prop (2026-12-17). See Object rules.
- Only objects whose sector is Hanoi-Cland and that have a shelf code such as `A08` (2026-12-16).
- No notes on tasks (2026-12-16).
- **One Bundle per theme (2026-12-21).** Before making a new Bundle, check the Bundles that already exist. A SID whose task fits an existing theme goes into that Bundle; make a new Bundle only for a new theme.
- **SID structure (2026-12-19).** A normal SID has one task, and that task covers Mimic, Role and Condition. In a batch, 1 or 2 SIDs may be complex: two tasks, either one with Mimic and one with Role, or one with Mimic and one with Condition.
- **Paste format (2026-12-19).** Everything goes in the task's English instruction, in one paragraph: `<High-level> Mimic: <change>. <Objects (shelf)> Role: <change>. <Objects (shelf)> Condition: <change>. <Objects (shelf)> Distractor: <object (shelf)>.` Use general object names with the shelf code and no object IDs. One distractor per task, from another category than the task's objects.
- **Tracking (2026-12-19).** Each day's SIDs go in the team Google Sheet: a tab named `<name> - dd/mm/yyyy` with a Ready to paste column, and a Bundle tab with the setup, Reference objects and Follower objects of each SID.

## Terms

| Term | Meaning |
|---|---|
| Bundle | One theme, such as Bathroom or Kitchen. There is only one Bundle per theme, and every SID whose task fits that theme goes into it |
| Task | One job done from the start scene, with its own instruction |
| High-level | The task's instruction: the job and its goal, written so success can be judged |
| Ends when | The success criterion: the visible end state |
| Reference (Ref, Demo) | The recording that shows how the task is done |
| Follower | A recording of the same task in a changed scene, following the Reference |
| Pair | One Reference linked to one Follower; one Reference can have many Followers |
| Setup | The start state: where each object is, which way it faces, open or covered |
| Step / Subtask | A meaningful step, such as putting an object in |
| Variation | A change of layout, tool or task state made on purpose for a Follower |
| Env tag | An environment change recorded with the Pair: layout, background, distractor, object color |
| R2R / R2H / H2R | Robot (teleop) or Human for Reference and Follower. Reference and Follower are data roles, so a person can make a Reference and teleop a Follower |
| Recording / Episode | From Start to Stop / one attempt at one task inside a recording |

## Inputs

Required: the objects that are really at the station, or permission to pick them from the database. If missing, ask once. If the user tells you to choose, choose and say so.

Optional: robot type, collection type (R2R by default), Goal or Method bundle, existing tasks.

Mark every guess with `<notsure>...</notsure>`. Never invent TaskBox, Bundle, task, SID or object IDs; leave them blank. The user decides which objects to use and how complex the job is.

## Workflow

### Step 1 - Design the start scene

- One natural scene that several different tasks can start from. Looking at it alone, nobody can tell which task comes next (task ambiguity); the Reference shows which.
- List every object in the scene, plus the objects Followers need (Role substitutes, Condition extras). Those extras stay off the start scene and are listed apart.
- Give areas, not exact points (`on the left side of the desk`). State orientation or open/covered state only when a task needs it; anything not stated may be rotated.
- The scene must be easy to set up again the same way for every Reference (photograph it).

### Step 2 - Check each task

Show PASS or FAIL with one line of evidence for each:

| Check | Pass condition |
|---|---|
| Visual | The robot must look at the scene to succeed, for example to find a slot or the right object |
| Practical | It is something people really do at home or at work |
| Distinctive | It has a clear, meaningful manipulation, not only random moving |
| Feasible | Objects are within reach, fit the gripper, and need no forced diagonal grasp |
| Visible | The target object and the main actions can stay in camera view |
| Length | About 2 minutes or less, never over 3 minutes |

If Feasible or Length fails, stop and offer 2 or 3 repaired tasks. If another check fails, say so and suggest a fix, then continue.

The guides do not cover liquids, hot items, or sharp, heavy or fragile objects. Flag these for the user to confirm with the ML.

### Step 3 - Write the tasks

- At least 3 tasks per Bundle, each starting from the same start scene. Tasks do not run one after another and do not depend on each other.
- The tasks must be clearly different, natural, and doable with the real robot.
- Choose the Bundle kind:
  - **Goal bundle:** same scene, different goals (stack the blocks / line them up / build a bridge).
  - **Method bundle:** same scene and goal, different ways set by the Reference (a different order). The method is then part of success: check both the end state and the order.
- For each task write:
  - **High-level:** a short English imperative sentence ending with a period, no object IDs, no reasons.
  - **Ends when:** the visible end state that means success.
  - **Ambiguity:** goal or method.
  - **Expected steps:** one step per line, as a Reference would take them.
- **Reuse sentences exactly.** The same behavior always uses the same sentence; one different word teaches the model a different job. Search existing tasks before writing a new one.
- **Use general object names.** If a Follower may change the color, size or design, leave that detail out. Keep it only when needed to tell two objects in the scene apart, and then do not vary it.
- Name a hand (left or right) only when the task needs that hand.

### Step 4 - Plan the Followers

A Follower keeps the task's goal (High-level) the same; the way it gets there may differ. Decide its type in this order:

1. Does a step get **added or skipped** because of the scene's state? Then it is **Condition**.
2. Do the steps stay but a **different tool or object** does the same job, so the grasp and motion change? Then it is **Role**.
3. Do the steps keep the same meaning? Then it is **Mimic**.

| Type | Stays | Changes | Judged by |
|---|---|---|---|
| Mimic | Goal and main steps | Layout, background, color, a same-kind object | Same steps in meaning |
| Role | Goal and each step's role | A substitute tool or object with the same function, and so the grasp and motion | The substitute does the same job in the same step |
| Condition | Goal | The task's state, and the steps that state requires | A step is added, or skipped because it is already done |

Type notes:
- **Mimic:** a same-kind object is fine; Ref and Follower objects need not be identical. If only the color or size of a tool changes and the handling stays, it is Mimic.
- **Role:** pick a natural substitute; varied substitutes are better (tongs, tray or basket to move things; ladle instead of measuring cup). The substitute follows the Object rules.
- **Condition:** must follow from the task state and the High-level. Kinds: **Access** (the target is covered or blocked, e.g. a towel over the basket), **Progress** (part is already done, e.g. some blocks already stacked), **Precondition** (something must be cleared first, e.g. a mug already in the box), **Quantity** (fewer items or levels, e.g. fill shelf levels 1-2 only), **Means** <notsure>(not explained in the guide; ask before using)</notsure>. Under the props rule, prefer Access by a separate cover, Progress, Precondition and Quantity.
- **Env tags** (layout, background, distractor, color) are written beside any Follower. A position change alone is a layout change; if it forces an extra step, it is Condition. A distractor must not fully hide the target or create a new required step.
- **Following intensity:** Semantic/Process (follow meaning and process) or Strict/Motion (follow the motion closely). Default Semantic unless the user says otherwise.
- Followers must not simply repeat the Reference scene; small shifts alone are not enough.

Follow the SID structure above. Give each Follower: the task it follows, its type (and Condition kind), what changes, extra objects with shelf, Env tags, and the expected steps when they differ from the Reference (mark added steps `+`, substituted steps `~`).

### Object rules

**Props.** Assume every object is a prop: one solid piece with no working parts, even when its name suggests otherwise. The robot never opens, closes, zips, unscrews, presses, switches, writes, stamps or pours, and never uses a tool that must be squeezed. What still works: pick up and put, stack, stand upright, put upside down, insert into an existing opening, cover or uncover with a separate piece, spread or fold cloth, wipe, brush, stir, push, carry by a handle, and move something with a rigid tool. A container that receives objects is open in the setup. Use a real working part only when the user says the object really works. If a guide example needs a working part, escalate.

**Size.** Never use an object marked Extra-Small. The Small label is broad, so also skip Small objects that are tiny or as thin as a card. <notsure>Long thin objects such as cutlery are allowed with the handle raised on a folded towel; the user has not confirmed the exact limit.</notsure>

**Stock.** Prefer objects with at least 2 available, so Followers can swap a same-kind object. Flag any with 1.

### Step 5 - Self-check

Fix every problem, then report only what failed or is still unsure:

1. At least 3 tasks; each starts from the same start scene and stands alone.
2. Task ambiguity: the start scene does not give away the task.
3. Every task has High-level, Ends when, ambiguity type and expected steps; Method bundles state the order.
4. Every normal SID covers Mimic, Role and Condition in its task; a complex SID splits them as Mimic + Role or Mimic + Condition. Each Follower is typed by the order Condition → Role → Mimic, and every SID sits in the Bundle of its theme.
5. No Follower changes the goal. Role keeps the steps; Condition really adds or skips a step; Mimic keeps the steps.
6. Simulate each task and each Follower from its setup: every object is where the next step expects it, and nothing blocks an action.
7. Every object, including Follower extras, is in Hanoi-Cland with a shelf code, not Extra-Small, not tiny or card-thin, and needs no working part.
8. Identical behaviors use identical sentences; no sentence names a detail a Follower will change.
9. No invented IDs, quotas or settings, and no HRI elements.
10. Every conflict found was escalated, not settled.

### Step 6 - Deliver

For one Bundle, answer in the chat. For two or more, write one `.md` file and send it.

File layout:
1. At the top, a table: Bundle | start scene in a few words | scene objects with shelf | Follower extras with shelf.
2. For each Bundle: **Start scene** (setup sentences, then `Name (shelf)` for every scene object, database names); **Tasks** T1, T2, T3... each with High-level, Ends when, Ambiguity, Expected steps; **Followers** as a table: # | Task | Type (kind) | What changes | Extra objects (shelf) | Env tags.

Leave out notes and ID tables. Give the checks and open points in the chat.

## Format example (shows the format only, not a rule about objects)

**Start scene:** Place the empty basket, the apple, the orange and the empty bowl apart on the desk. Apple (A13), Orange (A13), Faux wicker basket set - Medium (D01), Stainless steel bowl (B00)

**T1.** High-level: Put the fruit in the basket. Ends when: the apple and the orange are in the basket. Ambiguity: goal. Steps: pick up the apple, put it in the basket, pick up the orange, put it in the basket.

| # | Task | Type | What changes | Extra objects | Env tags |
|---|---|---|---|---|---|
| F1 | T1 | Condition (Access) | A towel covers the basket; + take the towel off first | Towel (C05) | - |

## Tool steps

Ask which tool the team uses before giving steps (see Escalate).

**Scenario Manager (Paired-data 3.0):** TaskBoxes → Pack a box → choose place and objects (Draw a box or Propose a bundle) → Add to the box → Anchor: Table → Create TaskBox. Then Bundles → New bundle → Take photo or Upload image of the start scene → tick the objects that are interacted with → Add task or Suggest tasks → Edit hints: Ends when, Ambiguity, + Role, + Condition (Access, Progress, Precondition, Means, Quantity), Expected steps → Save hints. Remove unused objects with Edit → X. AI-suggested Role objects are often too alike and fit Mimic better: check them.

**Praxis:**
1. Scenarios, Tasks: enter your name in **Changes recorded as**, then **New task**, then **Create task**.
2. Scenarios, SIDs: **New SID**, add the tasks, **Save draft**, then **Publish v1** if nothing shows **Blocks publishing**. Initial pose and Timeout blank unless given.

| Change after publishing | How |
|---|---|
| Timeout or Note | Edit, then **Save timeouts and notes** |
| Order, or a different strategy | **New version**, edit, **Publish**; the operator presses **Refresh** |
| Different set of tasks | **Duplicate as new SID** |
| No longer used | **Retire** |

## Recording and judging

- **Success**: done on the first try. **Recovered**: done after fixing an error. **Failed**: not done. **Invalid**: the whole recording cannot be used (camera stopped, arm fault, wrong job); kept, not deleted.
- Paired-data 3.0: a Pair is valid when the result is **Success or Recovered**. Excluding a recording from valid Pairs is not deleting it: never discard Fail data.
- The person who recorded a Reference does not record a Follower for it (R2R, R2H, H2R). In H2H a person records Followers for their own Reference.
- Only a successfully saved retake of a Reference becomes the basis for later Followers.
- Known Recorder issues (as of 12/10): run Start a new job again before teleop inference; a Follower sees only one Role/Condition hint even if several were written.
- From the older Teleop guide: accidentally covering more than 50% of the object is still Success if the job is completed; twisted joints are saved as Fail. <notsure>Confirm both still apply.</notsure>
- Safety first: people, then equipment, then data. Reset the scene only after Stop, with the arms still and nobody controlling them. These arms have no brakes: Park before turning off the power.

## Source priority

Newest client feedback, then the user's decisions, then Paired-data 3.0 (2026-12), then the Praxis guide and Paired-data 1.0 R2R, then the older Teleop guide. Where a source conflicts with a team rule, escalate.

## Open questions

Mention only the ones that affect the current request:

- Scenario Manager or Praxis for Teleop Bundles?
- Does the one-distractor rule stay in the start scene, or move to Follower Env tags?
- What does the Condition kind Means cover?
- Is the Korean instruction field mandatory, and may it hold the English sentence?

## Improving this skill

When the user brings feedback, restate it as one general rule, say which section it changes, and get the user's approval before proposing the edit. Do not add rules about specific objects.
