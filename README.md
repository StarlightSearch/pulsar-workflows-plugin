# Pulsar Workflows plugin

Build, run, test and improve [Pulsar Workflows](https://workflows.pulsarbot.cloud) from Claude Code, Cursor or Codex. Your agent becomes the workflow builder: it lists your workflows, writes a workflow's `SKILL.md` and scripts, runs it in Pulsar's sandbox, keeps test cases, and reads the full traces of past runs to work out why a run went wrong and what to change.

## What you get

- **The Pulsar Workflows MCP server** (`https://workflows.pulsarbot.cloud/mcp`), with tools for projects, workflows, files, runs, test cases, run traces, the knowledge base and app connections.
- **Five skills** that teach your agent how to use them well:
  - `build-workflow`: pick the project, write SKILL.md, declare secrets and connected apps, get a first run working.
  - `test-and-improve`: run, read every result, fix the instructions, keep test cases.
  - `learn-from-runs`: find failed or slow tool calls, read a call or a subagent's answer whole, read full traces and the instructions a run had, and turn run history into concrete improvements.
  - `call-workflows-api`: call a workflow from your own code, with the TypeScript SDK ([`@starlightsearch/workflows`](https://www.npmjs.com/package/@starlightsearch/workflows)), the Python SDK ([`pulsar-workflows`](https://pypi.org/project/pulsar-workflows/)) or the HTTP API with curl: keys and slugs, waiting, structured output, files, idempotent retries and errors.
  - `embed-workflows-ui`: let a web app's users run workflows and see progress and results in the app: the server route that keeps the key out of the browser (`@starlightsearch/workflows/server`), per-user scope, following a run, and the React UI kit (`@starlightsearch/workflows-react`).

## Try it

Ask your agent, in your own words. For example:

- **Build a workflow:** "Build a Pulsar workflow that takes an invoice PDF and returns the supplier, total and due date as JSON. Test it on this invoice."
- **Find out what went wrong:** "Why did the last run of my invoice workflow fail? Fix the instructions and run it again."
- **Call it from your code:** "Call my invoice workflow from this Python backend when a customer uploads a PDF, and save the total."
- **Check a change:** "Run all the test cases of my invoice workflow and tell me which ones fail."

Your agent picks the skill that fits. Runs use your organisation's credit.

## Install

**Claude Code**

```
/plugin marketplace add StarlightSearch/pulsar-workflows-plugin
/plugin install pulsar-workflows@starlightsearch
```

**Cursor**: open Customize → Plugins → Add → From GitHub Repository, paste `https://github.com/StarlightSearch/pulsar-workflows-plugin` and import. Then choose Add next to pulsar-workflows under Starlight Search.

**Codex**

```
codex plugin marketplace add StarlightSearch/pulsar-workflows-plugin
```

Then run `codex`, open `/plugins`, choose the Starlight Search marketplace and install **Pulsar Workflows**.

Each of these installs the MCP server and the skills together. The first time your agent uses a Pulsar tool, your browser opens to sign in to Pulsar Workflows with your usual account and allow access. You need a Pulsar Workflows account: sign up at https://workflows.pulsarbot.cloud.

### On a server or over SSH

Signing in sends your browser back to `localhost` on the machine running the agent. If the agent runs on a Raspberry Pi, a server or in a session over SSH, your laptop's browser cannot reach that address, so the page after sign-in says it cannot connect. Two ways round it:

- **Use a project API key** (no browser at all). In Pulsar Workflows, open your project's **Agents** page and choose **Create a key for a server**, then follow the steps it shows. The key acts as that one project: it cannot delete workflows or connect apps, and you can revoke it on the project's API keys page.
- **Sign in anyway**: finish signing in in your laptop's browser, then copy the whole address from its address bar (it starts `http://localhost:` and carries `code=`) and paste it where the agent asks for it. The code works once and only for a few minutes. Or connect with `ssh -L <port>:localhost:<port>`, using the port in the sign-in link, and the sign-in completes by itself.

More: https://workflows.pulsarbot.cloud/docs/agents#server.

Using another agent? The same server works anywhere that supports remote MCP servers with OAuth; see https://workflows.pulsarbot.cloud/docs/agents.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| The Pulsar tools are missing, or need sign-in | In Claude Code, open `/mcp`, choose **pulsar-workflows** and sign in. In Cursor or Codex, sign in from its MCP settings. |
| After sign-in the browser cannot connect to `localhost` | The agent runs on another machine: see [On a server or over SSH](#on-a-server-or-over-ssh). |
| A project or workflow is not found | Sign in with the account that can open that project in Pulsar. A project API key sees only its own project. |
| `connection_missing` | An app the workflow uses is not connected in the project. Ask your agent for the link to connect it; a project admin opens it. |
| `insufficient_credits` | Your organisation is out of credit. An owner or admin adds credit in Usage & billing. |
| `forbidden` with a project API key | A key cannot delete workflows or connect apps. Sign in as a person with access to the project. |
| A run failed or gave a wrong answer | Ask your agent why. It reads the run's trace with the `learn-from-runs` skill. |

Still stuck? See [Support](#support).

## Layout

One repository serves three agents. Keep the copies in step when you change the server or bump the version:

| File | Read by |
| --- | --- |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json` | Claude Code |
| `.cursor-plugin/plugin.json` (server inline), `.cursor-plugin/marketplace.json` | Cursor |
| `plugin.json`, `mcp.json` ([Agent Plugins](https://agent-plugins.org) standard), `.agents/plugins/marketplace.json` | Codex, and any agent that reads Agent Plugins |
| `skills/` | all of them |

The skills install our packages at exact versions (`@starlightsearch/workflows@0.3.1`, `@starlightsearch/workflows-react@0.1.1`, `pulsar-workflows==0.1.1`). When a package is released, update the version in the skills and here, and release the plugin with it.

## What it sends, and where

- The tools talk to Pulsar Workflows at `https://workflows.pulsarbot.cloud/mcp`, over HTTPS, signed in as you. Input files too large for a tool call, and downloads of files a run made, go straight to and from Pulsar's file storage on Amazon S3, through links that Pulsar signs and that expire. Sign-in is handled by WorkOS AuthKit (`real-pleasure-88.authkit.app`); the plugin stores no credentials.
- The tools send what you ask your agent to do: workflow files you write, run inputs (text and files), test cases, knowledge files you add. They read back workflows, run results, files and traces from the projects you can open in Pulsar, and nothing else.
- Running a workflow executes it in Pulsar's sandbox and counts toward your organisation's usage. A workflow can act on apps connected to its project (for example Linear or Gmail), exactly as when you run it in the Pulsar web app.
- Code your agent writes with `call-workflows-api` or `embed-workflows-ui` calls `https://workflows.pulsarbot.cloud/api/v1` with a project API key that you create in Pulsar and keep in your own environment. The key goes to that address only, unless you set `PULSAR_WORKFLOWS_BASE_URL` to your own deployment.
- For that code, those two skills have your agent add our own packages to your project: `@starlightsearch/workflows` and `@starlightsearch/workflows-react` from npm, `pulsar-workflows` from PyPI. All three are published by Starlight Search under the MIT license. The plugin itself needs none of them, and installing the plugin installs no package.
- The plugin contains no scripts, hooks or executables: only manifests, the MCP server address and five Markdown skills with their reference files. Everything the skills tell your agent is in this repository; none of them loads instructions from a server. (The MCP server also has a `get_authoring_guide` tool, which returns the workflow format reference to agents that do not have this plugin.)

Privacy policy: https://pulsarbot.cloud/privacy. Terms: https://pulsarbot.cloud/terms.

## Support

Open an issue at https://github.com/StarlightSearch/pulsar-workflows-plugin/issues.

## License

MIT, see [LICENSE](LICENSE).
