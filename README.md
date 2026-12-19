# GitHub Repository Discovery

**Discovery V1.5** is an Agent Skill for finding and evaluating open-source repositories, libraries, forks, Agent Skills, and compatibility or troubleshooting evidence.

它是一套给 Agent 的检索方法，不是搜索引擎、插件或后台程序。适用于开源工具选型、查漏候选，以及核实版本兼容性和故障案例。

## Start here / 使用方法

1. Open [`SKILL.md`](SKILL.md) to read the full workflow.
2. In a client that supports Agent Skills, place `SKILL.md` inside a skill folder named `github-repository-discovery` using that client's installation method. Alternatively, give an Agent the file and ask it to apply the workflow to your question.
3. Tell the Agent your platform, must-have features, and constraints. For example: “Use Discovery V1.5 to find actively maintained command-line PDF tools that preserve vector paths. Include promising low-star projects and verify the key claims against source.”

## What it does / 检索方式

- Searches public repositories, code and files, community discussions, and relevant registries when the client provides access.
- Expands across synonyms, older names, forks, upstream dependencies, and alternative implementations.
- Cross-checks candidates, records coverage limits, and distinguishes official claims, source evidence, and local tests.

Discovery does not bundle search indexes, require a particular paid service, or automatically install third-party tools. The Agent should report which sources it actually used and which it could not access.
