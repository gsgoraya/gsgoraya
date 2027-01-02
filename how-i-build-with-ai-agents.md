# How I build with AI agents
 
Agentmatica is an AI chat agent for online stores. I designed and built it. My business partner runs it now, and makes smaller changes with AI coding agents. Of the 898 commits in the main app, about half carry an agent co-author line, from Claude Code or Cursor. The real share is higher.
 
## From idea to live
 
1. **Issue first.** Work starts as a GitHub issue on our project board.
2. **Fit check.** Before any code, the agent says what real problem this fixes, with evidence from logs, data or code. It also says what it could break and whether it survives our hosting limits. Streaming chat replies failed this check.
3. **Branch.** Work happens on a branch, usually in its own git worktree.
4. **Test locally.** The agent runs against a local Supabase database, with a stand-in that answers model calls for free.
5. **Pull request and merge.** I open the pull request. Merging to main deploys to production by itself, so we batch changes on a staging branch.
6. **Verify.** "It works" needs proof: a live test, production logs or production data.
 
## Rules and context the agent gets
 
- `CLAUDE.md` imports `AGENTS.md`, so Claude Code, Cursor and Codex read the same instructions.
- `RULES.md` holds the team rules. Each came from a real incident and says why it exists.
- Two always-on Cursor rules cover the repo layout and the chat architecture.
- Skills: one that edits customer-facing copy into plain language, and a marketing pack pinned by hash in a lock file.
- Claude Code's memory, which keeps my standing preferences between sessions.
 
For big jobs I run parallel sessions, and I ask a second agent to review the first one's plan.
 
## What checks the work
 
- About 3,700 unit tests with Vitest, plus a separate database test setup.
- Type check and lint. One `prelaunch` script chains env validation, tests, lint and a production build.
- The deploy build validates the environment and its own output.
- Public copy gets a second read against the source after that plain-language edit, because those edits have dropped hedges and invented details.
- An eval for reply quality: a stronger model compares the agent's past replies with the store's live website and the owner's rules. Across 66 past replies it flagged 15, and 12 were real mistakes. On 20 hand-marked replies it caught all 8 wrong ones with no false alarms. Those are small samples, and the feature is on a branch, not live.
 
## One thing an agent got wrong
 
Early on, the coding agent kept fixing chat bugs with word matching. To detect a two-product request it looked for "and" in the shopper's message. That breaks on the next phrasing.
 
I wrote an always-on rule: the language model interprets language, and our code never branches on the visitor's words or on anything specific to one store. Instead we count what the model did, such as how many catalog searches it ran in a turn. Then I had the agent audit every regex in the pipeline and remove the old shortcuts.
 
## What I always decide myself
 
- Whether a finding is a real problem. The agent discusses before fixing.
- Pushing, opening pull requests and merging.
- Production deploys and database migrations.
- Anything touching a live customer's agent. I see the exact change first.
- Posting to GitHub or anywhere public.
- Spending on paid model calls, with a cap I set.
- Secrets. I enter them myself.
- Trade-offs. I turned down a speed change worth about a second because it was too risky.
 
