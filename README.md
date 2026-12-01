# The NexusFrontier Institute

NexusFrontier Institute is a project built to serve as a high-performance central control panel and repository for advanced STEM resources. Moving away from the traditional, rote-learning paradigms of backdated educational systems, this portal is engineered practically to streamline technical bookmarks, research and innovations.

## What this will be

A single, organised place for STEM learners and researchers to find:

- **Curated bookmarks** — the best free learning resources, organised by subject, not scattered links.
- **Research notes** — short, readable notes and summaries of papers, topics and experiments.
- **Learning paths** — a suggested order to study a subject, from basics to advanced.
- **Practice material** — problems, quizzes and simulations that test understanding, not memorisation.

The goal is practical: a student should be able to open the portal, pick a subject, and know exactly what to study next.

## Status

> **Early stage.** This repository currently holds the project vision (this README), a deployment workflow (`.github/workflows/aws.yml`) and an empty placeholder file (`Research work`). There is no application code yet. Contributions that build the foundation — documentation, curated resources, structure — are the most useful right now.

## Planned structure

```text
.
├── README.md                  # Project vision and guide (this file)
├── CONTRIBUTING.md            # How to contribute
├── docs/
│   └── stem-resources.md      # Curated free STEM resources, by subject
├── research/                  # Research notes and summaries (one file per topic)
├── resources/                 # Bookmarks and learning paths, by subject
└── .github/workflows/aws.yml  # Deploy workflow (needs configuration, see below)
```

## Proposed roadmap

- **Phase 1 — Foundation (now):** clear docs, curated resource lists, research-note template, contribution guide.
- **Phase 2 — Static portal:** a simple, fast website (no login) that presents the bookmarks, notes and learning paths.
- **Phase 3 — Interactive features:** quizzes, progress tracking, search — only after Phase 2 is solid.

This roadmap is a proposal. The maintainer decides the final direction.

## Deployment note

`.github/workflows/aws.yml` is set up to build a Docker image and deploy to Amazon ECS on every push to `main`, but it is **not configured yet**: the environment values are still placeholders (`MY_AWS_REGION`, `MY_ECR_REPOSITORY`, …), and there is no `Dockerfile` or ECS task-definition file in the repo, so the workflow cannot succeed as it stands. Configuring deployment is a separate task from adding content — please open an issue before changing the workflow.

## Contributing

Contributions are welcome — especially curated resources, research notes and documentation. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first. Every link and fact in a contribution must be verifiable, and only freely accessible resources should be listed.

## License

MIT — see [LICENSE](LICENSE).
