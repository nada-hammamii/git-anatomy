# Architecture

Git Anatomy is a static web app that teaches Git by showing what each command really does. A small Git engine written in TypeScript runs in the browser. The UI renders its state (working directory, index, object graph, remote) and replays the effects of every command, step by step.

This document records the design decisions. Each decision lists the alternatives considered and the trade-off, so every choice can be defended. The delivery plan lives in [PLAN.md](PLAN.md).

## 1. Goals and non-goals

Goals

- Make Git's model visible: objects, refs, HEAD, index, working directory, remotes.
- Let the learner type real commands and see the real consequences, not a scripted animation.
- Run entirely in the browser, hosted for free on GitHub Pages.
- Stay small enough that every line can be explained.

Non-goals

- Being a complete Git. No packfiles, hooks, submodules, binary files, or config.
- Matching real Git's performance. Repositories here hold tens of commits, not millions.
- Replacing the Git documentation. The command reference covers only what the engine supports.

## 2. Inspiration

[Gitualize](https://gitualize.com) shows Git commands as animations over a fixed sample repository, organized in three sections: command reference, scenarios, playground. Git Anatomy keeps that shape and the "one file, three places" view (working directory, staging area, last commit), and differs on three points:

- Every visualization is produced by the engine. Demos are scripts fed to the same engine as the playground, so they cannot drift from what the sandbox does.
- Scenarios are checked exercises. Each step is validated on the repository state, with hints.
- The project is open source (MIT), and the test suite verifies hashes against real Git.

No content or wording is copied from Gitualize.

## 3. Product shape

Three sections, reachable from the top navigation:

- **Commands**: one page per supported command, with a short description, the supported options, and a "Show visualization" demo run by the engine.
- **Scenarios**: guided exercises with narrative, expected result, hints and progress.
- **Playground**: a free terminal on an empty or preset repository, with reset, undo and a "teammate pushes to origin" button.

All three share the anatomy view:

```
┌─────────────────┬─────────────────┬─────────────────┐
│ Working dir     │ Index (staging) │ HEAD commit     │  "one file, three places"
├─────────────────┴─────────────────┴─────────────────┤
│ Local repository: commit graph, branches, HEAD      │
├─────────────────────────────────────────────────────┤
│ origin: commit graph (shown once a remote exists)   │
├──────────────────────────┬──────────────────────────┤
│ $ terminal               │ What just happened       │
│                          │ ⏮ ◀ ▶ ⏭   step 2 / 5    │
└──────────────────────────┴──────────────────────────┘
```

After each command, the "What just happened" panel lists the effects in plain language ("wrote blob ce01362 for README.md", "moved refs/heads/main from 2e039ac to 7f1d0e4"), and the playback bar replays them one at a time on the graph.

## 4. The Git model

### 4.1 Objects

Three object types, exactly as in Git:

- **blob**: file content.
- **tree**: a directory. A list of entries (mode, name, oid), sorted the way Git sorts them.
- **commit**: tree oid, parent oids (none for the root commit, one normally, two for a merge), author, committer, message.

Objects are immutable and content-addressed. The object id (oid) is the SHA-1 of the serialized object, in the same byte format as Git: `"<type> <size>\0<content>"`, with tree entries serialized as `"<mode> <name>\0<20-byte oid>"`. Consequence: a blob containing `hello\n` gets oid `ce013625030ba8dba906f756967f9e9ca394464a` here as in real Git, and the empty tree gets `4b825dc642cb6eb9a060e54bf8d69288fbee4904`. The test suite checks both.

The object store is a `Map<Oid, GitObject>`. Nothing is ever deleted (Git's garbage collection is out of scope). This is what makes `reset` and `rebase` recoverable, and lets the UI draw unreachable commits with a dashed outline.

**Decision: SHA-1 implemented in TypeScript, synchronous.**

- Web Crypto (`crypto.subtle.digest`) is asynchronous. It would force the whole engine to be async, which hurts the pure-function design and makes tests noisier.
- A fake id (counter or random) is simpler, but loses the lesson that ids derive from content.
- An npm package would work, but SHA-1 is about 60 lines with RFC 3174 test vectors. Writing it keeps the engine free of runtime dependencies and is a better learning investment.

### 4.2 Working directory and index

- Working directory: `Map<path, string>`. Text files only, paths use `/` for subdirectories. No permissions, no symlinks.
- Index: `Map<path, Oid>`, mapping each tracked path to a blob oid. `git add` writes the blob and updates the entry. `git commit` builds one tree per directory from the index, then writes the commit.
- `git status` compares three maps: the HEAD tree (flattened), the index, and the working directory. Untracked means in the worktree but not in the index. Modified means the worktree content hashes differently from the index entry. Staged means the index differs from the HEAD tree. Deleted is the same comparison in the other direction.

### 4.3 References and HEAD

- `refs: Map<string, Oid>` with full names: `refs/heads/main`, `refs/remotes/origin/main`, and later `refs/tags/v1`.
- HEAD is either symbolic, `{ kind: 'branch', ref: 'refs/heads/main' }`, or detached, `{ kind: 'detached', oid }`.
- A commit on a branch moves the branch. A commit while detached moves HEAD itself. That difference is the whole "detached HEAD" lesson.

### 4.4 Remote

- A remote is another `Repository` value held in the same `World`: `{ local: Repository | null, remotes: Map<string, Repository> }`. `origin` has objects and refs but no worktree or index, like a bare repository.
- `push` copies the objects reachable from the local branch that the remote lacks, then updates the remote ref only if the move is a fast-forward. Otherwise the push is rejected, as in Git. It also updates `refs/remotes/origin/<branch>` locally.
- `fetch` is the reverse: copy missing objects, update `refs/remotes/origin/*`. It never touches local branches.
- `pull` is `fetch` followed by `merge` of the remote-tracking branch into the current branch.
- `clone` creates `local` from `origin`, with `refs/remotes/origin/*` and a local `main` checked out.
- The "teammate pushes" button commits directly on origin, so the learner can experience a rejected push and the fetch-then-merge sequence.

### 4.5 Merge, rebase, reset

- Merge base: the lowest common ancestor, found by walking parents from both tips.
- Fast-forward when the current tip is an ancestor of the other tip: the ref simply moves.
- Otherwise a 3-way merge per path, comparing base, ours and theirs blobs. Changed on one side only: take that side. Same change on both sides: take it. Different changes: conflict. In v1 the conflict markers wrap the whole file (`<<<<<<< HEAD`, `=======`, `>>>>>>> feature`). The repository enters a merge state (`MERGE_HEAD`, conflicted paths), and `git add` then `git commit` conclude it with a two-parent commit. Line-level merging needs a diff algorithm (Myers) and is a v2 item together with `git diff`.
- Rebase in v1 is linear only. Each commit of the current branch is replayed onto the target with the same 3-way merge. On conflict the rebase aborts and restores the previous state with a message. `--continue` is v2.
- Reset: `--soft` moves the branch. `--mixed` also resets the index to the target tree. `--hard` also resets the worktree. The three modes are what make the three columns of the anatomy view meaningful.

### 4.6 Determinism

Commit hashes depend on author, committer and timestamps. The engine uses a fixed identity (`Git Anatomy <learner@git-anatomy.dev>`) and a simulated clock stored in the state, starting at a fixed epoch and advancing 60 seconds per commit. The same commands give the same hashes on every machine, so tests can assert exact oids and a scenario's expected state is reproducible.

## 5. Engine design

- **Pure functions.** `run(world, argv): CommandResult` where `CommandResult = { world, stdout, stderr, exitCode, effects }`. The input `World` is never mutated. Every command returns a new value and shares the unchanged parts.
- **Effects.** A typed list of what changed: `object-written`, `ref-updated`, `head-moved`, `index-updated`, `worktree-updated`, `merge-state-changed`. The UI explains and animates from this list. Undo is a pop on the history of results.
- **Output.** `stdout` mimics real Git (`[main (root-commit) 2e039ac] Add homepage`, `Already up to date.`, `error: failed to push some refs`), because recognizing the real messages is part of learning.
- **Parser.** A small tokenizer handles quotes and `--flag=value`. Each command declares its options in a table that serves both the parser and the command reference page. No yargs: the parser is about 80 lines, and parsing `git commit -m "two words"` is itself a teaching point.

**Decision: immutable state with hand-written copies (`new Map(old)`).**

- A mutable `Repository` class is shorter to write, but then the UI cannot diff before and after, tests must snapshot carefully, and undo needs a separate mechanism.
- Immer would remove the copying boilerplate. The data is tiny, so copying costs nothing. Immer stays an option if updates become verbose.

## 6. UI design

- **React + TypeScript strict + Vite.** Next.js brings a server and SSR that a static site does not need. Svelte and Vue are fine, but React is what most teams ask about.
- **App state: `useReducer` + Context.** The reducer wraps the engine: `{ history: CommandResult[], cursor }`. Zustand or Redux are not needed yet. Revisit if prop drilling hurts.
- **Routing: react-router in hash mode** (`#/commands/git-commit`), because GitHub Pages serves no fallback for deep links. The `BrowserRouter` plus `404.html` trick works but is hacky. A hand-rolled router would be reinventing a standard tool.
- **Commit graph: hand-written SVG.** Rows follow topological order, newest first. Lanes are assigned the gitk way: the first parent inherits the lane, other parents open new lanes. Branch and HEAD labels anchor to their commit. Unreachable commits are dashed. D3 has its own learning curve and layout is the interesting part. gitgraph.js or react-flow would hide the mechanics.
- **Animation.** Effects replay one by one. Nodes and labels move with CSS transitions on `transform`. The playback bar offers first, previous, next, last, and speed. Framer Motion would be a dependency for something CSS does well at this scale.
- **Styling: CSS Modules** with CSS variables for theming (light and dark in the polish step). Tailwind is faster but teaches less CSS.
- **Accessibility.** Terminal and playback reachable by keyboard, text labels on SVG nodes, and no information carried by color alone: dashed means unreachable, the label text names the branch.

## 7. Scope of v1

Commands (14):

| Group | Commands |
| --- | --- |
| Start | `init`, `clone` |
| Snapshot | `add`, `commit`, `status`, `log` |
| Branch | `branch`, `switch` (`checkout` accepted as an alias for the same cases), `merge`, `rebase`, `reset` |
| Remote | `fetch`, `push`, `pull` |

Scenarios (4):

1. **First commits**: working directory, index, objects. `init`, `add`, `commit`, `status`, `log`.
2. **Branches and merge**: fast-forward, 3-way merge, a conflict and its resolution.
3. **Rewriting history**: the three modes of `reset`, `rebase`, detached HEAD.
4. **Working with a remote**: `clone`, `push`, a teammate's push, rejected push, `fetch`, `pull`.

Playground: free terminal, reset, undo, preset repositories, "teammate pushes" button, contextual hints.

Out of v1, by priority:

1. `diff` and line-level merge (Myers).
2. `reflog`, with a "recover lost work" scenario.
3. `stash`, with an "urgent fix mid-feature" scenario.
4. Tags, with a "tag and ship" scenario.
5. `cherry-pick`, `revert`.
6. `rebase --continue` and interactive rebase.
7. Share a repository state by URL. Persist the playground in localStorage.
8. French and other languages. Themes and a color-blind mode. Cheat sheet and glossary.

## 8. Quality and delivery

- **Tests: Vitest.** Engine: unit tests per command plus scenario tests (a sequence of commands, then assert the final state and exact oids). Known-answer tests against real Git for blob, tree and commit hashes. UI: React Testing Library for the terminal and the explanation panel. A Playwright smoke test is v2.
- **Lint and format.** ESLint (flat config, typescript-eslint, react-hooks) and Prettier. Scripts: `npm run lint`, `npm run typecheck`, `npm test`, `npm run build`.
- **CI.** GitHub Actions on every pull request: lint, typecheck, test, build. Deploy: on push to `main`, build and publish to GitHub Pages with the official Pages actions. Vite `base` is `/git-anatomy/`.
- **Budget: zero.** Public repository, GitHub Actions free minutes, GitHub Pages. No external service at runtime.
- **Branching.** One pull request per step, squash-merged into `main`, which stays green.

## 9. Repository layout

```
src/
  engine/          pure TypeScript, no React
    objects/       sha1, serialization, object store
    commands/      one file per command
    parser/        tokenizer and option tables
    merge/         merge base, 3-way merge
    explain/       effects to plain-language text
    index.ts       run(world, argv)
  ui/
    components/    Terminal, AnatomyPanels, CommitGraph, Playback, ...
    graph/         layout algorithm (pure, tested)
    pages/         Commands, CommandPage, Scenarios, ScenarioPage, Playground
    state/         reducer and context
  content/
    commands/      reference text and demo scripts per command
    scenarios/     scenario definitions: steps, hints, predicates
docs/              this document and the plan
```

## 10. Glossary

- **blob, tree, commit**: the three object types. Content, directory, snapshot.
- **oid**: object id, the SHA-1 of an object's serialized bytes.
- **ref**: a named pointer to a commit, such as a branch or a tag.
- **HEAD**: where you are. Usually a pointer to a branch, sometimes directly to a commit (detached).
- **index**: the staging area, the list of what the next commit will contain.
- **worktree**: the working directory, the files you edit.
- **merge base**: the most recent commit two branches share.
- **fast-forward**: a merge that only moves a ref, because one tip is an ancestor of the other.
- **remote-tracking branch**: `origin/main`, your local copy of where `main` was on origin at the last fetch.
