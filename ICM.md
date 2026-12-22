# ICM

ICM is the Interpretable Context Methodology. It is a plain-file workspace layout where folders carry sequence, hierarchy carries context scope, and markdown files carry state.

ICM comes from Van Clief and McDermott, arXiv:2603.16021, under the MIT license. This page is a short VESO guide. The paper and the original method are authoritative.

## When to use ICM

Use ICM for new workspaces and long-lived agent-facing documentation. Use it when an agent must read a small set of files, do one step, and leave a checkable output.

Findings do not need ICM. Use the finding template in `veso-findings`. Do not use ICM for a one-off task, a chat answer, or a real-time multi-agent system.

## The five layers

- **L0 `AGENTS.md`**: the entry file. It answers "where am I" and "where do I go next". Keep it small. It routes and does not hold content.
- **L1 root `CONTEXT.md`**: the workspace map. It names the stages and the shared references.
- **L2 stage `CONTEXT.md`**: the control point. It names the inputs, the job, the output, and the check.
- **L3 `references/` or `_shared/`**: stable material used on every run. Examples are rules, schemas, styles, and templates.
- **L4 `output/`**: the result of one run. Treat it as a product, not as a reference.

Keep L0 to L2 short. A stage plus its inputs must stay under about 8,000 tokens.

## Minimal layout

```text
AGENTS.md
CONTEXT.md
01_research/
  CONTEXT.md
  output/
02_build/
  CONTEXT.md
  output/
_shared/
  style.md
_templates/
_tools/
```

Create only folders that a real step uses. Do not add empty process folders or speculative depth. Copy a template to start a new unit of work.

## Stage contract

Every working folder has a `CONTEXT.md`. Use this shape:

```markdown
# 02_build - turn the result into an artifact

One job: build the artifact from the research output.

## Inputs

- Working (this run): `../01_research/output/research.md`
- Reference (every run): `../../_shared/style.md`

## Process

1. Check that each input exists and is not empty.
2. Build the artifact.
3. Write the result to `output/`.

## Outputs

- `artifact.md` -> `output/`

## Check

A script or a person checks that the artifact has every required section.
If a script does the check, write `check.md` beside the result. The first line is `pass` or `fail: <reason>`.
```

List exact paths in `Inputs`. Split working inputs from reference inputs. Put long rules in L3 files, not in the contract. Number the process steps.

## Rules that keep the workspace usable

1. **One folder, one job.** Each folder does one step or holds one kind of thing.
2. **One home per fact.** Link to a fact instead of copying it.
3. **Use relative links.** A link or input path must resolve from its file.
4. **Use plain text.** Use markdown with YAML front matter where it helps.
5. **Keep status on disk.** A file or a status line shows what exists. Do not keep status only in chat.
6. **Rebuild indexes by script.** Do not hand-edit a generated index.
7. **End each step at a check.** A person, a script, or a small model must check the output before the next step starts.
8. **Load only what the step needs.** Prevent excess context and do not compress it later.
9. **Use templates.** A new unit of work starts as a copy of a template in `_templates/`.
10. **Keep the method apart from the instance.** When a layout repeats, extract the blank template before the live files diverge.

These rules are defaults. If a workspace breaks one on purpose, write the reason in its nearest `CONTEXT.md`.

## Walk test

Before you publish an ICM workspace, walk it cold as an agent with no memory:

1. Open `AGENTS.md`. Can you find the current task within two more reads?
2. Open a stage folder. Does `CONTEXT.md` name exact inputs, one job, outputs, and a check?
3. Can you state status from files on disk alone?
4. Does a routing file carry content that belongs on a shelf?
5. Does one fact appear in two places?
6. Do all links and input paths resolve?
7. Does one contract plus its inputs stay under about 8,000 tokens?

Fix the structure when a check fails. Do not add an explanation to hide the failure.

## ICM and VESO

Use ICM in `veso-engine` for agent-facing maps, processes, and new workspaces. Keep the source tree authoritative. A map card must cite `path:line` and must not replace the source.

Use the [veso-findings](https://github.com/veso-labs/veso-findings) finding template for evidence. Findings do not need ICM layers.
