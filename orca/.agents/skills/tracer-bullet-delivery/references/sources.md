# Sources and local adaptations

Author: Ting Zhou

The delivery procedure combines the following sources. It is a local workflow,
not a complete installation of either upstream orchestration system.

- Matt Pocock, [To Tickets](https://github.com/mattpocock/skills/blob/4ae2317ddb22b046e26455e4f9c9b3aaaf62212d/skills/engineering/to-tickets/SKILL.md): narrow complete slices, explicit dependencies and fresh-context sizing.
- Matt Pocock, [TDD](https://github.com/mattpocock/skills/blob/4ae2317ddb22b046e26455e4f9c9b3aaaf62212d/skills/engineering/tdd/SKILL.md): incremental behavior tests at public boundaries.
- Lauren Tan (poteto), [pstack orchestration](https://github.com/cursor/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/poteto-mode/playbooks/orchestrate.md): one owner, one initial completed unit, direct evidence and bounded replanning.
- Lauren Tan (poteto), [pstack Interrogate](https://github.com/cursor/plugins/blob/6b0300214a09fd6029cfb7077043125758cd1fd2/pstack/skills/interrogate/SKILL.md): verified findings tied to intent.
- Google, [The Standard of Code Review](https://google.github.io/eng-practices/review/reviewer/standard.html): continuous improvement with proportionate review.

The four adjacent `principle-*` skills were installed from `cursor/plugins` at
`6b0300214a09fd6029cfb7077043125758cd1fd2`. Each preserves its MIT license and source attribution. Local changes
enable automatic invocation, remove dependencies on uninstalled pstack
workflows, respect the project's branch baseline and keep published slices
passing. The remaining principle wording is retained.

The local delivery skill makes one review session cover behavior and standards,
uses the approved task as authority for routine test boundaries, and keeps
human feedback asynchronous within authorized scope. It does not invoke the
upstream `to-tickets`, `code-review`, `architect`, `arena` or `poteto-mode`
workflows. Those remain available outside this delivery procedure; the user
can explicitly choose another workflow. Supervised dispatches continue
through Orca.
