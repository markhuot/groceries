# CLAUDE.md

Workflow, product preferences, and store details live in [AGENTS.md](AGENTS.md).
That file is canonical — read it before working on the list, and record new
preferences there rather than here.

## Standing instructions

Mark has given standing authorization for all of the following. Do them without
asking, every time:

- Deploy to production (`vercel deploy --prod`) and purge the CDN cache after any
  change to `web/index.html`.
- Commit to the worktree's branch as you go, and push that branch after changes.
- Record new product picks in AGENTS.md.

## Always deploy after changes

Any change to `web/index.html` must be deployed before the turn ends. The list is
useless sitting on disk; the point is reading it on a phone in the store. Do not
wait to be asked, and do not batch several changes into one deploy at the end.

**Worktree gotcha: link the project first.** A fresh worktree has no `.vercel/`
directory, so it isn't tied to a Vercel project. Running `vercel deploy --prod`
there silently creates a brand-new project named after the worktree directory
(e.g. `lse_9243c012-...`) and deploys to that, so the real site never updates.
Before the first deploy in any worktree, run:

```sh
vercel link --project groceries --yes
cat .vercel/project.json   # projectName must be "groceries"
```

`.vercel/` is gitignored, so this is needed once per worktree. Then deploy:

```sh
vercel deploy --prod
vercel cache purge --type cdn --yes
```

Confirm the output says `Aliased https://groceries-five-snowy.vercel.app`. If it
aliases some other URL, the deploy went to the wrong project.

The purge is not optional. The production alias caches hard, and a deploy without
it can serve the previous list for 15+ minutes — long enough to shop off a stale
list. Skipping it has repeatedly made a good deploy look like a failed one.

Then verify against the production URL, not the deployment URL:

```sh
curl -s https://groceries-five-snowy.vercel.app | grep -c 'class="product" data-uid'
```

Expect `x-vercel-cache: MISS` and `age: 0` on the first request after a purge.

## Committing and pushing

Committing and pushing are automatic. Work happens in a per-ticket git worktree, so
commits are cheap and stay off `main` until the ticket lands. Commit each change to
the worktree's branch as you go, in logical steps with clear messages. Do not ask
first.

Always push the worktree's branch to `origin` after making changes:

```sh
git push -u origin HEAD
```

Never push to `main` directly; that still needs explicit confirmation. Leave merging
to the ticket's completion run.
