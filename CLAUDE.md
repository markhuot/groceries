# CLAUDE.md

Workflow, product preferences, and store details live in [AGENTS.md](AGENTS.md).
That file is canonical — read it before working on the list, and record new
preferences there rather than here.

## Always deploy after changes

Any change to `web/index.html` must be deployed before the turn ends. The list is
useless sitting on disk; the point is reading it on a phone in the store. Do not
wait to be asked, and do not batch several changes into one deploy at the end.

```sh
vercel deploy --prod
vercel cache purge --type cdn --yes
```

The purge is not optional. The production alias caches hard, and a deploy without
it can serve the previous list for 15+ minutes — long enough to shop off a stale
list. Skipping it has repeatedly made a good deploy look like a failed one.

Then verify against the production URL, not the deployment URL:

```sh
curl -s https://groceries-five-snowy.vercel.app | grep -c 'class="product" data-uid'
```

Expect `x-vercel-cache: MISS` and `age: 0` on the first request after a purge.

## Committing

Deploying is automatic. Committing is not — ask first, every time.
