# The builder's cheat sheet

For people building something real with an AI coding agent who are not programmers, and for founders just getting started. The agent can write the code. Your job is to know what the parts are called, what they do and how they connect. This page is the vocabulary and the parts list we wish we had been handed.

It is a reference, not a read. Skim it, then ask your assistant: "Teach me the words on this page I don't know, five at a time, with an example from my project."

## 1. The words

### Saving your work (git)

| Word | Plain meaning |
|---|---|
| repository (repo) | Your project's folder, with its whole history |
| commit | A saved checkpoint you can go back to |
| branch | A parallel copy to try something without touching the working version |
| merge | Fold a branch back in |
| pull request | A proposed change, laid out so it can be reviewed before it goes in |
| diff | Exactly what changed, line by line |
| push | Send your commits to the copy on GitHub |
| .gitignore | The list of files git must never save, such as passwords |

The habit that matters: commit every time something works. It is your undo button.

### Putting it online

| Word | Plain meaning |
|---|---|
| build | Turn code into a program that runs |
| image / container | The program packed with everything it needs / that package running |
| deploy | Put a new version where real people use it |
| rollback | Go back to the previous version |
| environment | A separate copy: "dev" to play in, "prod" is the real one |
| CI | Checks that run by themselves on every push |
| health check | An address that answers "I'm alive" |
| environment variable | A setting handed to the program when it starts |

### Servers and the web

| Word | Plain meaning |
|---|---|
| DNS record | Maps your name (yoursite.com) to a server |
| TLS certificate | The padlock: proves the site is yours and encrypts traffic |
| reverse proxy / ingress | The front door that sends each request to the right program |
| port / firewall | The doors on a server / which ones are open |
| SSH | Logging in to a server's terminal with a key |
| CDN | A network that sits in front of your server and speeds it up |
| Kubernetes, pod | A system that keeps your containers running / one running unit in it |

### Data

| Word | Plain meaning |
|---|---|
| source of truth | The one place that wins when two copies disagree |
| backup, restore | A copy / proving the copy works. A backup you never restored is a hope |
| migration | A controlled change to the shape of your data |
| object storage | Cheap storage for files and backups |

### Security

| Word | Plain meaning |
|---|---|
| secret | A key or password. Never in code, never pasted into a chat |
| least privilege | Each key can do only what its job needs |
| rotation | Replacing a key, on a schedule or after a leak |
| SSO / OIDC | One sign-in handled by a login service, so you never store passwords |
| rate limit | A cap on how often one caller can ask |
| untrusted input | Anything a stranger can send you. Assume it is hostile |

### Working with agents

| Word | Plain meaning |
|---|---|
| context window | What the agent can see right now. Outside it, it knows nothing |
| expert / subagent | A helper with one job and its own written instructions |
| MCP server | A plug that gives the agent a tool: a database, a browser, your calendar |
| handover | A written "where things stand" for the next session |
| gate | A check that must pass, and that you have seen fail |
| spend cap | A daily limit on what the AI is allowed to cost |

## 2. Why we build in Rust

We are not Rust purists. We use it because it suits code an AI writes.

- **The compiler is a strict reviewer that never gets tired.** Whole classes of bugs, memory errors above all, do not compile.
- **Its error messages say what is wrong and usually how to fix it.** An agent reads the message, fixes the line and tries again without you.
- **One program, one file.** No runtime to install on the server, a tiny container, little to attack.

The cost is slower builds and a steeper language. With an agent doing the typing, that trade got much better. For a quick script or a web front end, use what fits.

## 3. Parts that work

Open source, or free to start, that we run ourselves. You do not need all of it. Start with the first three rows and add a part when you feel the lack of it.

| You need | We use | What it does |
|---|---|---|
| A language | [Rust](https://www.rust-lang.org) | Services and command-line tools |
| A web server | [axum](https://github.com/tokio-rs/axum) | Answers web requests |
| A database | [SQLite](https://sqlite.org), [SurrealDB](https://surrealdb.com) | One file to begin with; a fuller database when you outgrow it |
| Sign-in | [Keycloak](https://www.keycloak.org) | Login and single sign-on, so you never store passwords |
| Email | [Stalwart](https://stalw.art), [lettre](https://github.com/lettre/lettre) | A mail server / sending mail from your program |
| Running it | [Docker](https://www.docker.com), [MicroK8s](https://microk8s.io) | Packages your program / keeps it running on one server |
| The padlock | [cert-manager](https://cert-manager.io) with [Let's Encrypt](https://letsencrypt.org) | Free certificates, renewed for you |
| Watching it | [Prometheus](https://prometheus.io), [Grafana](https://grafana.com) | Numbers, alerts and dashboards |
| Crash reports | [Bugsink](https://www.bugsink.com) | Tells you when something broke for a user |
| Backups | [rclone](https://rclone.org) to object storage | Copies off the server, on a schedule |
| Checks on every push | [GitHub Actions](https://github.com/features/actions), [cargo-deny](https://github.com/EmbarkStudios/cargo-deny) | Runs your tests; flags risky dependencies |
| Finding leaked keys | [gitleaks](https://github.com/gitleaks/gitleaks) | Scans your history for secrets |
| A test machine | [Proxmox](https://www.proxmox.com) | Many small computers inside one cheap box at home |

Before you install any of it, have your agent verify the repository. The wording is in [BUILDERS-START-HERE.md](BUILDERS-START-HERE.md).

## 4. How we write an expert

An expert is a page of instructions for one area of the project. Ours all have the same parts:

1. **One line on what it owns**, and what it hands to another expert.
2. **Read first:** the two or three documents it must open before it touches anything.
3. **Hard rules**, numbered. Short.
4. **Decisions already made**, with dates, so they are not argued again.
5. **Traps:** what went wrong before, and what was tried and ruled out.
6. **How to report:** the answer first, then what was checked, then what was not.

And one rule that does more than any other: every claim is tagged **proven** (here is the file or the output), **assumed**, or **unknown**. "Unknown" is always allowed. A confident guess is not.

A blank page is in [templates/expert-template.md](templates/expert-template.md).

## 5. Five habits

- **See the test fail first.** A check that cannot fail tells you nothing.
- **Write the way back before the change.** If you can't say how to undo it, don't do it yet.
- **The real system needs your yes, every time.** Having the password is not permission.
- **One fact, one place.** Point to it from everywhere else.
- **Write down dead ends.** Otherwise the agent will suggest them again next week.

## Use this page

Paste it into your assistant and say:

> Read this cheat sheet. Ask me what I'm building, then tell me which five words and which three parts matter most for it, and what I can ignore for now.
