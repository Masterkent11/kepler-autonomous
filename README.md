<p align="center">
  <img src="assets/icons/icon.png" width="80" alt="Kepler" />
</p>

<h1 align="center">Kepler</h1>

<p align="center">
  A local-first autonomous AI coding agent
  for your terminal, IDE, and desktop.
</p>

<p align="center">
  Native reasoning. Efficient orchestration.
  Powerful execution.
</p>

<div align="center">
  <table>
    <tbody>
      <tr>
        <td align="center">
          <a href="#getting-started">
            <strong>Getting Started</strong>
          </a>
        </td>
        <td align="center">
          <a href="#capabilities">
            <strong>Capabilities</strong>
          </a>
        </td>
        <td align="center">
          <a href="#architecture">
            <strong>Architecture</strong>
          </a>
        </td>
        <td align="center">
          <a href="#model-support">
            <strong>Models</strong>
          </a>
        </td>
        <td align="center">
          <a href="#development">
            <strong>Development</strong>
          </a>
        </td>
      </tr>
    </tbody>
  </table>
</div>

<br>

> Kepler is currently under development.
> The capabilities and commands below describe the intended
> product experience. Availability may vary until integration
> and validation are completed.

<div align="center">
<table>
<tr>
<td align="center" width="50%">

### CLI

Autonomous software engineering directly in your terminal.

Interactive sessions, native command execution,
codebase analysis, and headless automation.

<a href="./apps/cli/README.md">Learn more</a>

<br><br>

</td>
<td align="center" width="50%">

### Desktop App

A dedicated workspace for managing AI agent sessions,
local models, tools, scheduled tasks, and integrations
on Windows and macOS.

<br><br>

</td>
</tr>
<tr>
<td align="center" width="50%">

### VS Code Extension

An intelligent software engineering assistant
integrated directly into your development environment.

Explore repositories, modify files, execute commands,
and investigate complex software problems.

<br><br>

</td>
<td align="center" width="50%">

### JetBrains Integration

Planned integration with IntelliJ IDEA, PyCharm,
WebStorm, GoLand, and other JetBrains IDEs.

<br><br>

</td>
</tr>
</table>
</div>

<div align="center">
<table>
<tr>
<td align="center">

### SDK

Build intelligent agents, custom integrations,
specialized tools, and automated workflows using
Kepler's shared agent engine.

<a href="./sdk">Explore SDK</a>

<br><br>

</td>
</tr>
</table>
</div>

---

## About Kepler

Kepler is a local-first AI software engineering agent
designed to combine native model reasoning, intelligent
tool execution, and autonomous development capabilities.

It prioritizes efficient inference, adaptive orchestration,
controlled context consumption, and reliable execution.

Kepler is designed to operate with both local and cloud-based
language models, allowing developers to maintain control
over their development environment, computational resources,
and AI workflows.

## Index

| Product | Description | Location |
|---------|-------------|----------|
| SDK | Programmatic agent API, tools, and integrations | [sdk/](./sdk/) |
| CLI | Terminal interface and headless execution | [apps/cli/](./apps/cli/) |
| VS Code Extension | IDE integration and development tools | [apps/vscode/](./apps/vscode/) |
| Desktop App | Native desktop agent workspace | [Desktop App](./apps/examples/desktop-app/) |
| JetBrains Integration | Planned JetBrains IDE support | Planned |
| Documentation | Architecture and development documentation | [docs/](./docs/) |

## Getting Started

Kepler is designed to support local development environments
with Ollama and other compatible inference providers.

### Local Model Setup

Install Ollama and configure a supported local model.

```bash
ollama list
```

Recommended local model profiles:

| Model | Purpose |
|-------|---------|
| Kepler Reasoning Agent | General reasoning and agentic execution |
| Pulsar SWE Audit | Deep software engineering analysis |
| MiMo | Efficient local coding and reasoning |
| Qwen | Complex reasoning and codebase investigation |

The intended CLI entry point is:

```bash
kepler
```

Headless execution:

```bash
kepler "Inspect this repository and identify potential bugs."
```

CLI installation and distribution instructions will be
available after the initial build and validation.

## Capabilities

### Autonomous Software Engineering

Kepler explores repositories, understands relationships
between files, and performs coordinated software changes.

It is designed to assist with:

- Feature implementation
- Bug investigation
- Root cause analysis
- Code refactoring
- Software architecture
- Dependency analysis
- Regression detection
- Test generation
- Documentation
- Security auditing
- Performance optimization

Changes can be reviewed through file diffs, checkpoints,
and configurable approval mechanisms.

### Codebase Exploration and Editing

Kepler analyzes project structures and traces execution
flows across application layers.

It can inspect source files, locate relevant implementations,
identify dependencies, and make targeted changes.

The agent prioritizes relevant context rather than reading
entire repositories unnecessarily.

### Native Terminal Execution

Kepler executes commands within the development environment
and consumes actual process output.

Supported workflows include:

- Installing dependencies
- Running development servers
- Executing tests
- Building applications
- Inspecting Git repositories
- Managing development processes
- Running database migrations
- Investigating runtime errors
- Executing PowerShell and shell commands

Long-running processes can be monitored without unnecessarily
blocking the agent's execution workflow.

### Plan and Act

Kepler separates investigation from implementation through
configurable execution modes.

#### Plan Mode

Analyze requirements, explore the codebase, investigate
dependencies, and establish an implementation strategy.

#### Act Mode

Execute authorized changes, modify files, run commands,
and validate implementation results.

Human-in-the-loop approval and configurable permissions
provide control over potentially sensitive operations.

### Feature Auditing and Bug Investigation

Kepler performs targeted investigations based on the
requested feature, bug, or software engineering concern.

Its investigation workflow includes:

- Execution flow tracing
- Root cause identification
- Supporting source code evidence
- Architectural assessment
- Severity and impact analysis
- Regression risk assessment
- Recommended remediation
- Verification strategies

Audit findings can be documented in Markdown reports.

```text
docs/
└── audits/
    ├── feature-audit.md
    ├── root-cause-analysis.md
    ├── security-audit.md
    └── architecture-review.md
```

### Rules and Skills

Kepler is designed to support project-specific instructions,
development conventions, architectural constraints,
and reusable skills.

The intended project rules directory is:

```text
.keplerrules/
```

Rules may define:

- Coding standards
- Architecture boundaries
- Testing requirements
- Security policies
- Documentation conventions
- Deployment procedures
- Repository-specific instructions

Skills provide task-specific knowledge and instructions
without loading unnecessary information into every request.

## Architecture

Kepler follows a local-first, adaptive agent architecture
designed to minimize unnecessary inference and orchestration
overhead.

### Engineering Principles

- Direct inference first
- Orchestration on demand
- Native model reasoning
- Adaptive tool selection
- Context-aware execution
- Minimal inference overhead
- Bounded execution
- Deterministic verification
- Modular capabilities
- Explicit authorization

### Execution Architecture

```mermaid
flowchart TD
    A[User Request] --> B[Request Preparation]
    B --> C[Unified Inference Engine]
    C --> D{Tool Required?}
    D -->|Yes| E[Authorized Tool Execution]
    E --> F[Execution Results]
    F --> C
    D -->|No| G[Response Validation]
    G --> H[Final Response]
```

Standalone reasoning tasks should avoid unnecessary
tool schemas, classification calls, and additional
model invocations.

External capabilities are activated when required
by the current task.

### Context Management

Kepler aims to preserve relevant information while
minimizing unnecessary context consumption.

Context management includes:

- Relevant conversation history
- Dynamic token budgeting
- Selective tool registration
- Bounded tool output
- Context compaction when necessary
- Redundant information removal
- Generation termination detection
- Repetition prevention

### Native Reasoning

Kepler aims to preserve the underlying model's natural
reasoning capabilities.

Complex reasoning tasks receive appropriate inference
budgets, while routine operations avoid unnecessary
deliberation.

The orchestration layer enhances model capabilities
through tools and verification rather than replacing
native reasoning with restrictive workflows.

## Model Support

Kepler is designed to support multiple inference providers.

| Provider | Models and Capabilities |
|----------|------------------------|
| Ollama | Local language and vision models |
| LM Studio | Local inference endpoints |
| MiMo | Efficient reasoning and coding |
| Qwen | Coding, reasoning, and multimodal analysis |
| Anthropic | Claude models |
| OpenAI | GPT models |
| Google | Gemini models |
| OpenRouter | Multiple model providers |
| Groq | Accelerated inference |
| Cerebras | Accelerated inference |
| AWS Bedrock | Managed model inference |
| Azure | Cloud-based inference |
| Google Vertex AI | Managed AI models |
| Vercel AI Gateway | Multi-provider inference |
| OpenAI-compatible APIs | Self-hosted and third-party endpoints |

Provider availability depends on the installed integration
and current configuration.

### Local-First Inference

Kepler prioritizes efficient local inference through
compatible runtimes such as Ollama.

Local execution provides:

- Greater control over model configuration
- Offline reasoning capabilities
- Reduced dependency on cloud inference
- Configurable hardware utilization
- Flexible model specialization
- Local development workflows

### Specialized Agents

Kepler supports the concept of specialized model profiles
for different software engineering responsibilities.

| Agent | Responsibility |
|-------|----------------|
| Kepler | General reasoning and autonomous execution |
| Pulsar | Software engineering audits and investigation |

Specialized profiles can use different system instructions,
context budgets, sampling configurations, and underlying
language models.

## Plugins and MCP Servers

Kepler is designed to support extensible tools and
integrations through plugins and the Model Context Protocol.

Potential integrations include:

- GitHub
- Databases
- Cloud infrastructure
- External APIs
- Development tools
- Project management systems
- File systems
- Browser automation
- Communication platforms

Custom tools can extend the agent's execution capabilities
without introducing an additional orchestration engine.

The intended MCP management command is:

```bash
kepler mcp
```

Learn more about the
[Model Context Protocol](https://modelcontextprotocol.io/).

## SDK

The Kepler SDK provides the intended foundation for building
custom agents, tools, plugins, and integrations using the
shared agent engine.

Supported development objectives include:

- Custom tool registration
- Agent lifecycle hooks
- Execution policies
- Logging and auditing
- Model provider integration
- Workflow automation
- Specialized agent development

### Custom Tool Example

The following illustrates the planned SDK interface.

```typescript
import { Agent, createTool } from "@kepler-ai/sdk";

const buildTool = createTool({
  name: "build_project",

  description: "Build the current project.",

  inputSchema: {
    type: "object",
    properties: {
      environment: {
        type: "string"
      }
    },
    required: ["environment"]
  },

  execute: async (input) => {
    // Implement authorized build execution.
  }
});

const agent = new Agent({
  tools: [buildTool]
});
```

The package namespace is provisional until the SDK is
renamed, validated, and published.

## Multi-Agent Teams

Kepler is designed to support collaboration between
specialized agents for complex software engineering tasks.

A coordinating agent can delegate focused responsibilities
to agents with different capabilities and model profiles.

Potential workflows include:

- Feature implementation
- Security review
- Architecture assessment
- Test verification
- Code review
- Documentation

Multi-agent execution should remain optional to avoid
unnecessary inference overhead for routine tasks.

Illustrative CLI usage:

```bash
kepler --team-name auth-sprint \
  "Implement authentication and verify the changes."
```

## Scheduled Agents

Kepler aims to support scheduled development and
maintenance workflows.

Example workflows include:

- Daily pull request reviews
- Dependency audits
- Repository health checks
- Regression investigations
- Automated test execution
- Security assessments

Illustrative CLI usage:

```bash
kepler schedule create "Repository health check" \
  --cron "0 9 * * MON-FRI" \
  --prompt "Audit the repository for potential issues." \
  --workspace /path/to/repository
```

Scheduled operations must respect configured permissions,
execution budgets, and workspace boundaries.

## Communication Integrations

Kepler is designed to support agent interactions through
external communication platforms.

Potential integrations include:

- Telegram
- Slack
- Discord
- Google Chat
- WhatsApp
- Linear

Each conversation can be associated with an independent
agent session and controlled through access policies.

Illustrative CLI usage:

```bash
kepler connect telegram -k $BOT_TOKEN
```

```bash
kepler connect slack \
  --bot-token $SLACK_TOKEN \
  --app-token $SLACK_APP_TOKEN
```

## Headless CLI for CI/CD

Kepler aims to support non-interactive execution for
automation, scripting, and CI/CD pipelines.

Run tests and investigate failures:

```bash
kepler "Run tests and investigate any failures."
```

Review Git changes:

```bash
git diff origin/main | kepler "Review these changes."
```

Generate a structured response:

```bash
kepler --json "Identify potential security issues."
```

Headless execution must preserve authorization policies,
workspace isolation, and reliable completion reporting.

## Browser Automation

Kepler is designed to perform authorized browser
interactions as part of its agentic workflow.

Browser capabilities may include:

- Website navigation
- Information extraction
- Form interaction
- Page inspection
- Browser-based research
- Application testing
- Workflow automation

Browser actions are activated when required rather than
included in every reasoning task.

## Web Research

Kepler aims to combine native reasoning with external
information retrieval.

Research capabilities include:

- Search provider integration
- Source discovery
- Web page retrieval
- Evidence extraction
- Source verification
- Research synthesis
- Reference tracking

Research results should distinguish verified evidence
from assumptions and unsupported model-generated claims.

## Session Management

Kepler is designed to maintain persistent agent sessions
across development workflows.

Session capabilities include:

- Conversation history
- Task continuation
- Session recovery
- Workspace association
- Execution checkpoints
- Context restoration
- Cancellation and interruption handling

The intended local configuration directory is:

```text
~/.kepler/
```

Resume a session:

```bash
kepler --id <session-id>
```

## Security and Permissions

Kepler prioritizes controlled and authorized execution.

Security objectives include:

- Human-in-the-loop approval
- Workspace boundaries
- Command authorization
- Secret protection
- Safe file operations
- Restricted process execution
- Bounded tool usage
- Cancellation and timeout management
- Protection against malicious tool instructions

The agent should not claim successful execution without
appropriate supporting evidence.

Generated code and recommendations should be verified
through applicable deterministic checks whenever possible.

## Performance

Kepler is designed for efficient execution on local
development hardware.

Performance objectives include:

- Minimal unnecessary LLM calls
- Reduced system prompt overhead
- Efficient context management
- Native model reasoning preservation
- On-demand tool registration
- Streaming model responses
- Streaming terminal output
- Controlled memory consumption
- Bounded recovery mechanisms
- Reduced redundant computation

Performance improvements must be evaluated through
reproducible benchmarks rather than assumed.

## Development

Kepler is developed around a shared agent engine with
multiple interfaces and extensible capabilities.

### Repository Structure

```text
kepler/
├── apps/
│   ├── cli/
│   ├── vscode/
│   └── examples/
│       └── desktop-app/
├── sdk/
├── assets/
├── docs/
├── package.json
├── README.md
└── LICENSE
```

### Development Objectives

- Maintain a unified agent engine.
- Preserve modular architecture boundaries.
- Optimize local model execution.
- Avoid unnecessary dependencies.
- Maintain compatibility with supported providers.
- Implement reliable software verification.
- Improve autonomous development capabilities.
- Preserve existing functionality during refactoring.

## Contributing

Development contributions should prioritize correctness,
maintainability, performance, and reliability.

Before introducing a new capability:

1. Investigate the existing implementation.
2. Identify architectural and performance implications.
3. Prefer existing components where applicable.
4. Implement focused changes.
5. Run applicable tests and validation.
6. Document significant implementation decisions.

See [CONTRIBUTING.md](./CONTRIBUTING.md)
for repository-specific development guidelines.

## Acknowledgments

Kepler is derived from the
[Cline project](https://github.com/cline/cline).

We acknowledge the original authors and contributors
for their foundational work.

Applicable upstream copyright notices, attribution,
and license requirements are retained.

## License

Licensed under the [Apache License, Version 2.0](./LICENSE).

Original upstream copyright:

Copyright © 2026 Cline Bot Inc.
