English | [简体中文](README.zh-CN.md)

# Ai-Dev-Workflow-For-UnrealEngine

This is a streamlined AI collaboration workflow I put together during game development, and I plan to keep using it in future projects.
It mainly addresses two things:

1. Making document locations and responsibilities clear.
2. Keeping the development workflow consistent and reducing errors.

As a project grows, unclear documentation and an unclear process for turning requirements into features make it easy for AI to dump shit everywhere. These skills standardize where documents go, how requirements are clarified, how plans are made, and how finished work is checked, covering a simple UE project development pipeline.

## Installation and initialization

First, run this command:

```sh
npx --yes skills add senler007/Ai-Dev-Workflow-For-UnrealEngine --skill '*' --agent codex --global --copy --yes
```

Then open a new project in Codex and send this:

```text
Use $setup-senler-skills to initialize this project.
```

The installation command installs the skills; initialization then creates or updates the core project documents and configures the development workflow to use them. Existing content is preserved, and worldbuilding and module documents are added only when needed. These rules guide future work and help keep the project organized.

The workflow uses globally installed skills. Existing project-local copies are preserved but are not used. When adopting the workflow in an existing project, initialization consolidates confirmed information from old documents into the fixed structure, updates navigation, and retains the original files with links to the current documentation.

`AGENTS.md`, `README.md`, and `Docs/ProjectOverview.md` follow [fixed templates](skills/project-documentation/references/document-templates.md). AI fills in confirmed project content while preserving headings, order, and formatting. Template changes require an explicit user request. The overview has exactly four sections: 核心体验, 游戏循环, 文档导航, and 其他重要资料; general workflow notes and template catalogs are not added to it.

## Essential project documents for game development

A project needs clear documentation conventions, or things get painful later.
Use the following shared document structure with my skill set. All paths are relative to your own project root.

- `Docs/ProjectOverview.md`: One-sentence introduction, core experience, game loop, document navigation, and project-specific references such as Figma.
- `AGENTS.md`: Team working rules, development workflow, and rules for using skills.
- `README.md`: Repository overview, resource directories, naming, and asset management conventions.
- `CONTEXT.md`: Project terminology and its meanings.
- `Docs/Worldbuilding.md`: Worldbuilding (optional; generally for lore and other narrative material).
- `Docs/Modules/<feature>.md`: Design, responsibilities, implementation, and maintenance entry points for actual modules, created as features need them.

## From requirements to implementation

**Whatever the requirement, you only need to invoke one skill: use $grilling when you describe what you want. It will keep asking about the unclear parts of your requirements. You can use it for any feature to avoid rework or results you're unhappy with.** The other skills are invoked automatically; you don't need to invoke them yourself. If you're curious, here's what they do.

| Skill | What it does |
| --- | --- |
| `setup-senler-skills` | Initialize project documents and the development workflow. |
| `grilling` | Clarify requirements, boundaries, and acceptance criteria. |
| `ask-plan-build` | Present the clarified requirements and plan together for one confirmation, then implement. |
| `unreal-project` | Set UE project rules for C++ and Blueprint responsibilities, resource organization, asset operations, and verification. |
| `code-review` | Check whether changes meet requirements and project rules. |
| `project-documentation` | Maintain project documents and keep them consistent with the implementation. |
| `figma-task-steward` | Manage Figma tasks, assign dedicated chats, run implementation tasks one at a time, and handle handoffs to reduce repeated coordination. |

**And finally, go be a badass, bro!**
