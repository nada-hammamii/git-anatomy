# Plan

One pull request per step, on a `feat/…`, `chore/…` or `docs/…` branch, squash-merged into `main`. Every step has a "done when" that can be checked, and `main` stays deployable after each merge. Design decisions are in [ARCHITECTURE.md](ARCHITECTURE.md).

## Conventions

- Commit messages follow Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`, `test:`), in English, without trailers.
- Checks before opening a PR: `npm run lint`, `npm run typecheck`, `npm test`, `npm run build`.
- A PR description states the goal, what changed, how to test, and includes a screenshot or GIF when the UI changes.

## Milestones

| Milestone | Steps | Outcome |
| --- | --- | --- |
| M1 Engine core | PR 2, PR 3 | A tested Git engine with real hashes, no UI |
| M2 Visible | PR 4, PR 5 | Commands typed in the browser, graph with branches and animation |
| M3 Full model | PR 6, PR 7, PR 8 | Merge, rebase, reset, remote |
| M4 Learning | PR 9, PR 10, PR 11 | Scenarios, playground hints, command reference |
| M5 Ship | PR 12 | Polished, documented, shareable demo |

## Steps

### PR 0 — docs: architecture and plan

Branch `docs/architecture-and-plan`.

- Files: `docs/ARCHITECTURE.md`, `docs/PLAN.md`. `README.md` and `LICENSE` form the initial commit on `main`, because a pull request needs a base commit.
- Done when: both documents are merged and linked from the README, and every step below has a "done when".

### PR 1 — chore: bootstrap

Branch `chore/bootstrap`.

- Vite + React + TypeScript strict, ESLint flat config, Prettier, Vitest, `.editorconfig`, `.gitignore`.
- GitHub Actions: `ci.yml` (lint, typecheck, test, build on pull requests) and `deploy.yml` (build and publish to GitHub Pages on push to `main`).
- A placeholder page with the project name, and one trivial test so the pipeline runs end to end.
- README: CI badge and link to the live site.
- Done when: CI is green on the PR, and `https://nada-hammamii.github.io/git-anatomy/` shows the placeholder after merge.

### PR 2 — feat: object store

Branch `feat/object-store`.

- `sha1.ts` with RFC 3174 test vectors.
- Serialization of blob, tree and commit in Git's byte format. Tree entries sorted the Git way.
- `Repository` and `World` types, `writeObject`, `readObject`.
- Done when: the blob `hello\n`, the empty tree, and a commit with the fixed identity and clock hash exactly like real Git (oids written in the tests), and the `engine/objects` module has 100% coverage.

### PR 3 — feat: core commands

Branch `feat/core-commands`.

- Working directory and index in the state. Simulated clock.
- Commands: `init`, `add`, `commit`, `status`, `log`. Tokenizer and option tables.
- `stdout` text matching real Git for these commands.
- Effects emitted by every command.
- Done when: a scenario test runs `init`, `add`, `commit` twice and asserts the exact oids; `status` is tested for untracked, modified, staged, deleted and clean; the tokenizer handles quotes.

### PR 4 — feat: UI shell

Branch `feat/ui-shell`.

- App layout with navigation (Commands, Scenarios, Playground) and hash routing.
- Playground page: terminal, the three panels (working dir, index, HEAD commit), objects list, and the "What just happened" panel with step-by-step playback in text form.
- Reducer and context wrapping the engine, with undo.
- Done when: on the live site you can type `git init`, `git add`, `git commit` and watch the three panels and the effects change; the terminal and explanation panel have component tests.

### PR 5 — feat: branches and commit graph

Branch `feat/branches-graph`.

- Commands: `branch` (create, list, delete), `switch`, `checkout` alias, detached HEAD.
- SVG commit graph: pure layout function (rows and lanes), nodes, edges, branch and HEAD labels.
- Animated playback: effects move nodes and labels with CSS transitions. Playback bar with first, previous, next, last and speed.
- Done when: two diverging branches render with their labels and `HEAD → main → <oid>`; the layout function is unit-tested on a fork and a diamond; the playback replays a commit creation step by step.

### PR 6 — feat: merge

Branch `feat/merge`.

- Merge base, fast-forward, 3-way merge per path, conflict markers, merge state.
- File editor in the working directory panel to resolve a conflict, then `add` and `commit` conclude the merge.
- Done when: tests cover fast-forward, clean 3-way, and conflict then resolution with a two-parent commit; in the UI a conflicted file is highlighted and can be resolved.

### PR 7 — feat: reset and rebase

Branch `feat/reset-rebase`.

- `reset --soft`, `--mixed`, `--hard`. Linear `rebase`, abort on conflict.
- Reachability computation. Unreachable commits drawn dashed.
- Done when: tests show, for each reset mode, exactly which of index and worktree change; a rebase test asserts that the replayed commits have new oids and the old ones become unreachable; the graph animates the rebase.

### PR 8 — feat: simulated remote

Branch `feat/remote`.

- `World` with named remotes. Commands: `clone`, `fetch`, `push`, `pull`.
- Origin panel in the anatomy view. "Teammate pushes to origin" button.
- Done when: a test pushes, simulates a teammate push, gets a rejected push, then `fetch` and `merge` make the next push succeed; the same flow works in the UI with `origin/main` labels.

### PR 9 — feat: scenario engine and first scenarios

Branch `feat/scenarios`.

- Scenario format: steps with narrative, a predicate on the state, hints, and a difficulty and step count shown on the list page.
- Scenarios 1 (First commits) and 2 (Branches and merge).
- Done when: each step is validated by the state, not by the typed string (`switch` and `checkout` both pass); hints appear after a failed attempt; progress persists while navigating.

### PR 10 — feat: remaining scenarios and playground

Branch `feat/scenarios-remote-sandbox`.

- Scenarios 3 (Rewriting history) and 4 (Working with a remote).
- Playground presets (empty, three commits, two branches, with remote), reset, contextual "likely next commands" hints.
- Done when: all four scenarios complete end to end in the browser, and the playground opens on any preset.

### PR 11 — feat: command reference

Branch `feat/command-reference`.

- One page per supported command: description, supported options from the parser table, and a "Show visualization" demo script run by the engine.
- Done when: all 14 commands have a page, every demo runs without error in a test, and the options listed match the parser table (asserted by a test).

### PR 12 — docs: polish and release

Branch `docs/polish`.

- README with a GIF, badges (CI, Pages, license), a "how it works" section.
- Light and dark theme, keyboard navigation, responsive layout for small screens.
- Done when: Lighthouse accessibility score is at least 90 on the playground, and the README explains the project to someone who has never seen it.

## Backlog (v2)

Ordered by priority, see section 7 of the architecture document.

1. `diff` and line-level merge.
2. `reflog` and a "recover lost work" scenario.
3. `stash` and an "urgent fix mid-feature" scenario.
4. Tags and a "tag and ship" scenario.
5. `cherry-pick`, `revert`.
6. `rebase --continue`, interactive rebase.
7. Share state by URL, localStorage persistence.
8. Languages, themes, color-blind mode, cheat sheet, glossary page.
