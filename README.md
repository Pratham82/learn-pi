# learn-pi

Learning [pi](https://github.com/earendil-works/pi) (Earendil's minimal coding-agent harness, site: https://pi.dev).

## Setup

```sh
npm install -g @earendil-works/pi-coding-agent
pi
```

Pi has no built-in permission system. Run it in a container or throwaway dir.

## Layout

- `notes/` – what I learn, one file per topic
- `examples/` – small experiments
- `extensions/` – my own pi extensions/prompts/skills

## Curriculum

Roughly in order — each builds on the last, mirroring pi's own "simplest
mechanism that solves the job" ladder (AGENTS.md → templates → skills →
extensions → providers → packages).

- [ ] **Orient** — install, `pi`, `/login`, `/model`, `@file` refs, basic
      read/edit/search flow, permissions model
- [ ] **Sessions** — `pi --continue`, print/JSON output mode, RPC control
- [ ] **AGENTS.md** — write persistent instructions for a project
- [ ] **Prompt templates** — reusable menu-driven prompts
- [ ] **Skills** — write a task-specific skill
- [ ] **Extensions** — build a custom tool, modify core behavior
- [ ] **Custom providers** — wire up a provider not built in
- [ ] **Pi packages** — bundle extensions/skills, distribute via npm/git
- [ ] **SDK + sandboxing** — embed pi via `@earendil-works/pi-ai` /
      `@earendil-works/pi-agent-core`, containerized patterns
- [ ] **Durable & Roam** — long-running resilient agents, multi-device
      collaboration (alpha)
