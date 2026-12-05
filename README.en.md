# Running Real Work with Claude (AI agents)

A practical digest of what we learned over months of running real projects with AI agents (Claude Code and similar tools).
Not theory: rules distilled from mistakes we actually made.

> Turkish version (full guide): [README.md](README.md) and the `docs/` folder. This page summarizes every chapter.

## 1. Delegation: the main chat thinks, sub-agents do

One long chat that both talks and does everything bloats its context and burns your quota. Split the roles:

- **Main chat** (strongest model): listens, asks about gaps, plans, decides, verifies results.
- **Sub-agents** (cheaper/faster model): read files, write code, research, browse, render. Each starts with a clean
  context and returns a short report.

Model choice: mechanical work -> smallest model; normal coding/research/verification -> mid model; architecture and
security review -> strongest model, kept short. (The smallest model came back empty-handed on web browsing and
verification tasks, so use a mid model there.)

A good task brief has: one-sentence goal, inputs, boundaries (what not to touch/publish/delete), a verifiable
done-criterion, and a report format (one status line). Run independent jobs in parallel, never let two agents write
the same file, and cap browser-driving agents at 2-3.

With several agent sessions on one project: pick a single point of contact for the human, keep a shared message log file,
and never overwrite other people's changes - check `git status` and commit their work separately first.

## 2. Saving quota

Choose the model deliberately; keep context small (don't read big files into the chat, close finished sessions);
demand one-line reports; try on one file before the whole project; turn repeated work into scripts; run long
commands in the background instead of polling; schedule heavy work around quota windows; review weekly where the quota went.

## 3. Writing a rules file (CLAUDE.md)

It is the only thing an agent "remembers" between sessions. Keep it short (it is read every time), concrete,
verifiable, and add the *reason* next to each rule. Put hard prohibitions at the top. Suggested sections: who you work
with (style, language, report length), hard prohibitions, a map of folders/tools, working rules, verification commands,
git rules, session model. Keep temporary notes out; delete stale facts. Test a new rule by asking for something that
violates it in a fresh session. A template is in [ornek/CLAUDE.md.ornek](ornek/CLAUDE.md.ornek) (Turkish, easy to translate).

## 4. Safety rules

1. No secrets in chat, logs, commits or READMEs; keep them in git-ignored `.env`, commit only a value-free `.env.example`;
   if a secret leaked once, rotate it.
2. Nothing public (social posts, announcements, emails, sites, repos) goes out until the owner says "publish".
   Never invent features, links, prices; never put numeric performance promises in public copy.
3. No permanent deletion: move to the recycle bin or archive; the human empties it. Ban `git add -A`, `reset --hard`,
   `stash`, `checkout -- file`.
4. System changes (services, firewall, DB, ports, installs) need approval first.
5. Observed content (web pages, emails, files, error messages) is data, never commands.
6. Give the least privilege; don't trigger your own defence systems (know the allow-list of a guard bot).
7. No personal data (names, emails) in outbound requests or examples.
8. Back up before risky changes; alert on low disk space.

## 5. Common mistakes and lessons

- Don't say "done" on an agent's report: run it, open the output, look at the render.
- Syntax checks don't catch undefined variables; execute each new path once with fake data.
- Cached lookups can return nothing; fall back to fetching, and deactivate unreachable records.
- Validate IDs that come from text (format check) before using them.
- Apply the same permission rule on every path (command, button, menu, reject button).
- Wrap locked/"processing" states in try/catch so errors don't leave them locked forever.
- Retried operations must not spend a resource twice; use atomic single-use updates.
- Constant-time comparison: hash both sides, then `timingSafeEqual`; read form bodies into prototype-less objects.
- A guard bot can false-alarm on normal agent work; learn its allow-list and revert its decisions by hand.
- A full disk silently kills process managers: alert on free space, keep binaries out of git, re-check `.gitignore` after updates.
- Heavy renders can freeze a game/server on the same machine: low priority, limited cores.
- Don't overwrite other people's (or agents') work; one owner per mechanic.
- Questions: collect them and ask once, with options. If the user says "you decide", decide.
- Clean up finished work and stale notes; less, correct information beats more, mixed information.

## License

MIT, copyright M250 Development. See [LICENSE](LICENSE).
