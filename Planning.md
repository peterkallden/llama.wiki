# Planning

Planning concepts are related but not interchangeable:

| Concept | Purpose | Execution identity |
| --- | --- | --- |
| Family | Bounded catalog namespace used to stage tool exposure. | None |
| Workflow | Compact recipe and optional slots for composing operations. | None; expands to a plan |
| Blueprint | Host-owned reusable task template with intent, constraints and success criteria. | Instantiated into a plan |
| Procedure | Durable learned or curated guidance. | None; never grants authority |
| Plan | Active turn-specific execution structure. | Yes |
| Observation | Typed result or evidence attached to work. | Belongs to the plan/research context |

The normal path is:

```text
request -> select families -> optional workflow -> ordinary plan
        -> host validation -> execution -> observations -> review
```

Workflow, blueprint and procedure must not become parallel execution models.
The plan owns the active turn's identity; research owns its temporary gaps,
tasks, sources and evidence inside the same bounded turn context.
