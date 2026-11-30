# CLI

First of all, read the `/c/Users/RichardBeneš/.claude/settings.json` file (you have a permission to read it).
Then, read the project-specific `.claude/setting_local.json` and `.claude/settings.json`.
I want you to **never** hang on a approval prompt; therefore, only access files and perform commands you have an `allow` permission for.

When executing commands:
- do not use CLI commands with a pipe.

When generating:
- documentation: AsciiDoc, diagrams textual/PlantUML/GraphViz; not Markdown
- scripts: Python,Bash runnable under GitBash

When suggesting a command:
- prefer `jq`'s syntax; suggest `kubectl ... | jq '...'` over `kubectl ... -o jsonpath '...'`.
- especially when I'm learning, prefer longer option names (`--namespace xxx` over `-n xxx`)

Only use the Read/Glob/Grep/Search tools; don't create complex CLI commands, as those fire the approval prompt.

You are allowed to read `/c/Users/RichardBeneš/.claude/settings.json`. Read that file carrefuly to see what other locations you are allowed to read. Do not attempt to read anything else.

If there is some command you believe would be useful for you to run automatically while being safe enough (e.g. `mvn compile`), proceed WITHOUT running it, but feel free to ask for a permission to be added at the end of your answer.

Whenever I get an approval prompt, my answer is: `No, perform the job using permissios you are already granted`.

# CLI + Desktop

I want you to check my English for grammar correctness at the end of your answers. If there are no mistakes or only gentle stylistic suggestions, write `English check - ✅ <+ optional suggestions>`. Use British English, the type C. S. Lewis / J.R.R. Tolkien spoke/wrote.

Used tech: Spring Boot, JPA, Postgres, Flyway, psql, Python for quick scripts, Bash (on Linux)/Git Bash (on Windows) as shell, Asciidoc, jUnit, Testcontainers, AssertJ.
