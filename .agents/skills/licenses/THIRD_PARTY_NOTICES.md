# Third-party skill notices

This project includes skill content from the following repositories:

- [`eduardo-sl/go-agent-skills`](https://github.com/eduardo-sl/go-agent-skills), MIT, upstream commit `e25b517bbd0c11db35f75a83a14f18848c1abdb0`. All 35 skills are installed. Four upstream `compatibility` fields were quoted locally because their unquoted `Read-only:` text made the YAML frontmatter invalid; no other skill content was changed. The complete MIT license is in `go-agent-skills-MIT-LICENSE.txt`.
- [`neondatabase/postgres-skills`](https://github.com/neondatabase/postgres-skills), Apache-2.0, source observed at commit `27fe45e0f71ea89a6eaf9ea4d2e4068957c81c26`. The installed skill is `postgres-best-practices`. The complete Apache license is in `postgres-skills-Apache-2.0-LICENSE.txt`.

`skills-lock.json` records the skills installed by the Skills CLI; the four locally repaired Go skills are direct project-local copies pinned to the source commit above.