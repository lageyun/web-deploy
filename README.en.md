# LageSkills (拉格Skills): an Agent Skill that lets Claude Code, Codex and other AI coding agents deploy your project

[简体中文](README.md) | English

**Tell your AI one sentence and your local project goes live.**

This repository is an **Agent Skill** named `code-agent-deploy`. With it installed, you say "deploy this project" to an AI coding agent such as Claude Code, Codex or WorkBuddy. The agent follows the skill to make the project ready to deploy, hands the source to the [LageSkills](https://skills.lageyun.com/) platform through the `lagecli` command line, and gives you an HTTPS address when it is running. No Docker on your computer, no server to log in to, no deployment scripts to write.

[Platform](https://skills.lageyun.com/) · [Why us](https://skills.lageyun.com/why) · [Pricing](https://skills.lageyun.com/pricing) · [Tutorials](https://skills.lageyun.com/tutorials) · [Manual](https://skills.lageyun.com/guide) · [The skill: SKILL.md](skills/code-agent-deploy/SKILL.md) · [Feedback](https://github.com/lageyun/web-deploy/issues)

## At a glance

| | |
|---|---|
| What it is | A deployment skill (Agent Skill) for AI coding agents: a `SKILL.md`, reference documents and an example project |
| Skill name | `code-agent-deploy` |
| Works with | Claude Code, Codex, WorkBuddy and other AI coding agents that can run commands and install skills (in WorkBuddy's skill market it is "WEB Deploy") |
| Skill package | https://skills.lageyun.com/skill.zip |
| What it deploys | Anything reached through a URL: websites, web applications, backend API services |
| Stacks | Static sites (plain HTML, or a frontend built with Vite, Vue, React), Node.js (Next.js, Express and others), Python, Java (Spring Boot, WAR on Tomcat), Go, Rust, and any other project a Dockerfile can build |
| Databases | SQLite, MySQL 8.4, PostgreSQL 17 |
| What you need | Node.js 22 or later, and a mobile number (to sign up on the platform) |
| What you do not need | Docker, a server, SSH, a domain, a certificate |
| What you get | An HTTPS subdomain per project that does not change between deployments |
| Platform | [skills.lageyun.com](https://skills.lageyun.com/) (console at console.lageyun.com), a hosted service built for networks in mainland China; the console is in Chinese |
| License | The skill is open source under MIT |

## Get started

1. Open [skills.lageyun.com](https://skills.lageyun.com/) and sign up. You can also skip this and sign up on the authorization page at the first deployment. New accounts start on the free plan; its limits are on the platform's Plans page. Sign-up is by mobile number with an SMS code, and the console is in Chinese.
2. Open your AI coding agent in the project directory and send it this:

   ```text
   Install this agent skill https://skills.lageyun.com/skill.zip , then deploy the current project
   ```

   Once the skill is in, the agent follows it: it installs the deploy tool `lagecli`, then opens the platform's authorization page in your browser: sign in, check the code and press 授权 (Authorize), and `lagecli` receives a deploy key by itself, with nothing to copy or paste and no terminal to open. After that it lists the changes it wants to make to the project for you to confirm. In WorkBuddy you can also install the skill from [its skill market](https://skillhub.cn/skills/org-5k9f212o/code-agent-deploy).

After sending it you do two things: **approve once in the browser** and **confirm the changes the agent proposes**. Installing the skill and the deploy tool, preparing the project, packing and deploying are done by the agent. With the skill installed, later deployments only take "deploy this project".

## What you do not have to do

- **No Docker on your computer.** The image is built on the platform.
- **No server to log in to.** No SSH, no server account.
- **No deployment scripts to write.** The agent writes the Dockerfile, the health check and the deployment manifest from the skill's checklist, and shows you the changes first.
- **A failed deployment gets repaired.** The platform returns an error code, a category and the build log; the agent fixes the project from them and deploys again.
- **An address is assigned for you.** Each project gets an HTTPS subdomain that does not change between deployments.
- **Logs, rollbacks and settings are one question away.**
- **Built for networks in mainland China.** Dependencies are downloaded through mirrors there during the build.

## This is an Agent Skill

An Agent Skill is a set of instructions for an AI coding agent: a directory with a `SKILL.md` (which opens with the skill's name and what it is for) and the reference files it points to. The agent reads it when you ask for something it covers, and follows it. The skill in this repository is in [`skills/code-agent-deploy/`](skills/code-agent-deploy/):

| File | Contents |
|---|---|
| [`SKILL.md`](skills/code-agent-deploy/SKILL.md) | The agent's workflow, the rules it never breaks, and when to read which of the files below |
| [`references/lagecli-reference.md`](skills/code-agent-deploy/references/lagecli-reference.md) | The lagecli reference: commands, manifest fields, output and error codes |
| [`references/troubleshooting.md`](skills/code-agent-deploy/references/troubleshooting.md) | What to do when a deployment fails: where the evidence is, usual symptoms and causes, errors about the plan |
| [`references/operations.md`](skills/code-agent-deploy/references/operations.md) | After going live: status, logs, runtime parameters, sleep, public access, restoring data, deleting, rolling back |
| [`references/base-images.md`](skills/code-agent-deploy/references/base-images.md) | Conventions for base images and dependency downloads |
| [`references/stacks.md`](skills/code-agent-deploy/references/stacks.md) | How static sites, Java, Python, Go, Rust and the database services are set up |
| [`references/personal-configuration.md`](skills/code-agent-deploy/references/personal-configuration.md) | The rules for runtime parameters |
| [`references/example-nextjs-sqlite/`](skills/code-agent-deploy/references/example-nextjs-sqlite/) | A Next.js + SQLite example project that has passed acceptance |

The skill is only the instructions; the deploying is done by the `lagecli` command line. `lagecli` and the platform itself are not part of this repository: `lagecli` is installed from the platform, and the platform is a hosted service. The skill is public so that, before you hand a project to an agent, you can see the steps it will follow and what it is not allowed to do.

### Installing the skill

**Let the agent do it**: tell it "install this agent skill https://skills.lageyun.com/skill.zip". That is the first half of the sentence under "Get started".

**WorkBuddy**: you can also search its skill market for "WEB Deploy" and install it, or open [its page in the market](https://skillhub.cn/skills/org-5k9f212o/code-agent-deploy).

**By hand**: download the skill package and unpack it into a folder named `code-agent-deploy` in the agent's skills directory. The example uses `~/.claude/skills/`; use your agent's directory when it has another (the commands for Windows are in the [manual](https://skills.lageyun.com/guide) on the platform):

```bash
curl -fO https://skills.lageyun.com/skill.zip
unzip -o skill.zip -d ~/.claude/skills/code-agent-deploy
```

None of these needs `lagecli` first: on the first deployment the agent installs it from the platform, as the skill tells it to, and then opens the authorization page for you to approve once.

When `lagecli` is already installed it can install the skill too. It is the same copy, and when the platform publishes a new release the agent updates it before the next deployment:

```bash
npm install -g https://console.lageyun.com/downloads/lagecli
lagecli skill install     # into ~/.claude/skills/code-agent-deploy/; --project installs into this project's .claude/skills/
```

When the first command cannot download from the platform, use `npm install -g @lagecloud/lagecli` instead: the same `lagecli` is published on npm.

This repository can also be installed as a Claude Code plugin. Type in Claude Code:

```
/plugin marketplace add lageyun/web-deploy
/plugin install web-deploy@web-deploy
```

The plugin's skill is `web-deploy:code-agent-deploy` and is used when you ask to deploy the project; run `/plugin marketplace update web-deploy` later for new releases.

Or copy it from this repository:

```bash
git clone https://github.com/lageyun/web-deploy.git
mkdir -p ~/.claude/skills
cp -r web-deploy/skills/code-agent-deploy ~/.claude/skills/
```

Then start a new session in your AI coding agent and tell it, in the project directory, to deploy the project; there is no need to name the skill. If the agent does not follow the skill (it sits in a directory this agent does not read), add "follow ~/.claude/skills/code-agent-deploy/SKILL.md" to the sentence. Each step is explained in the [manual](https://skills.lageyun.com/guide) on the platform.

## What happens after you say it

1. The agent identifies the project: framework, start command, port, database, upload directories, runtime parameters.
2. It makes the project ready to deploy (Dockerfile, `.dockerignore`, `deploy.manifest.json`, a health check endpoint and so on) and shows you the whole diff once.
3. `lagecli` packs the source and uploads it. `.env` files and `node_modules` never go into the package; local databases and uploaded files are excluded by the `.dockerignore` the agent writes.
4. The platform builds the image and runs it, stage by stage: build → export → download → verify → provision → load → backup → start → health → entry → done.
5. On success the agent hands you the address. On failure it reads the error code and the logs, changes the project and tries again, at most 3 times on its own.

## What to say afterwards

| Say to the agent | Command it runs |
|---|---|
| Deploy this project | `lagecli deploy --wait` |
| Show the deployment status | `lagecli status` |
| Show the recent logs | `lagecli logs --tail 200` |
| Show the runtime parameters, then apply my changes | `lagecli config get` / `lagecli config apply` |
| Roll back to the previous version | `lagecli rollback --to <deployment ID>` |
| Restore the data from before the last deployment | `lagecli backups` / `lagecli restore` |
| Keep this project running, never asleep | `lagecli tier always-on` (takes one of the plan's always-on places) |
| I no longer need this project, deactivate it | `lagecli delete --confirm <project ID>` |
| Open the console | `lagecli console` |

## What can be deployed

- **Static sites**: hand-written HTML pages, or a frontend built with Vite, Vue or React, served by nginx with the single-page fallback and asset caching set up.
- **Node.js**: Next.js, Vite, Express and others. The repository includes a [Next.js + SQLite example project](skills/code-agent-deploy/references/example-nextjs-sqlite/) that has passed acceptance on the platform.
- **Python**: web services started with gunicorn or uvicorn.
- **Java**: Spring Boot, or a WAR on Tomcat.
- **Go**: HTTP services written with net/http, Gin, Echo, Fiber and others, compiled on the platform; the runtime image holds only the binary.
- **Rust**: HTTP services written with axum, actix-web and others, compiled on the platform; crates come from a mirror in mainland China and are cached between builds.
- **Databases**: SQLite by default; MySQL 8.4 and PostgreSQL 17 are provided by the platform, depending on your plan.
- **Data**: the database and the upload directories are persistent, and neither a deployment nor a rollback resets them. The database can be backed up automatically before every deployment.
- Any other project a Dockerfile can build into a linux/amd64 image that serves HTTP.

How each stack is set up is in the [stack conventions](skills/code-agent-deploy/references/stacks.md) and the [base image conventions](skills/code-agent-deploy/references/base-images.md).

## Keys and data

- The deploy key is stored only on your computer (`~/.lagecli/credentials`). Once you approve in the browser, the platform hands it to `lagecli` directly, not through the conversation with the agent; the skill also forbids the agent to read, print or ask for it. The authorization page shows the code and the network the request came from: turn down a link someone else sent you.
- `.env` files are never packed. Only the runtime parameters declared in the manifest are submitted, never a whole file.
- Local data is not uploaded by default. Your local database and uploaded files are migrated only before the project's first successful deployment, and only when you explicitly agree.
- Every deployment goes through the platform: the agent does not use SSH, connect to a server or drive a remote Docker.

## FAQ

### How do I get Claude Code or Codex to deploy my project?

Sign up at [skills.lageyun.com](https://skills.lageyun.com/), then send the agent the sentence under "Get started" from your project directory, and approve once in the browser at the first deployment. The agent installs this skill and `lagecli`, prepares the project, deploys it and hands you the address.

### Do I need Docker on my computer?

No. `lagecli` only packs the source; the image is built on the platform's server. Your computer needs Node.js 22 or later and nothing else.

### Do I need my own server, domain or certificate?

No. The project runs on the platform, which assigns each project an HTTPS subdomain and takes care of the certificate. The subdomain's prefix is the project ID by default, and you can ask the agent to change it.

### What if my project has no Dockerfile?

That is fine. The agent writes the Dockerfile, the `.dockerignore`, the deployment manifest `deploy.manifest.json` and a health check endpoint from the skill's checklist, and deploys only after you have confirmed the whole change. Afterwards your local `npm run dev` still behaves as before.

### What happens when a deployment fails?

The platform returns an error code, a category and the build or runtime log. When the problem is in the project, the agent says what its judgement rests on, changes the project and deploys again, at most 3 times on its own. When it is about your account, your plan or the platform, the agent stops and tells you what to do; it does not work around it. When a new version fails to start and the platform has restored the previous one, the address keeps serving the previous version and the agent tells you so.

### Will I lose data when I redeploy or roll back?

No. The database and the upload directories are persistent, and neither a deployment nor a rollback resets them. The platform can back the database up before every deployment and rollback, keeping the five most recent backups to restore from.

### Can the agent see my deploy key or the values in `.env`?

No. The deploy key goes from the platform straight to `lagecli` once you approve in the browser, not through the conversation; the skill also forbids the agent to read, print or ask for it. `.env` files do not go into the source package. The agent reads only the names of the variables in them, and only the runtime parameters declared in the deployment manifest are submitted.

### Is it free?

New accounts start on the free plan and can deploy straight away. The free plan's limits and the other plans are on the Plans page after you sign in.

### Does it work on networks in mainland China?

Yes, that is what the platform is built for. During the build, npm packages and binary dependencies are downloaded through mirrors in mainland China, and the skill tells the agent what to change when a dependency can only be fetched from abroad (Google fonts, for example).

### How do the skill, `lagecli` and the LageSkills platform fit together?

The skill is the instructions the agent reads (this repository). `lagecli` is the command line the agent runs to pack, upload and query. The platform builds the image, runs the project and assigns its address. The three are used together.

### How do I update the skill?

You do not have to. When the platform publishes a new `lagecli` or a new release of the skill, the agent notices before the next deployment and updates first, in whichever agent and directory the skill is installed (every copy carries a `release.json` that says which release it is).

### I have `appcli` installed. Do I need to do anything?

No. `lagecli` is what `appcli` was: it was renamed in 0.2.0, so that it cannot be mistaken for another tool of the same name on your computer. Once the skill has updated, the agent installs `lagecli` by itself and carries on with the sign-in and the projects you already have, without asking you to approve the computer again; the `appcli` that is installed can stay.

## Feedback

Questions and suggestions are welcome as [issues](https://github.com/lageyun/web-deploy/issues) in this repository.

## License

[MIT](LICENSE)
