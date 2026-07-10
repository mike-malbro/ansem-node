# Publish as `ansemlp_index_node`

Canonical public repo: **https://github.com/i-am-aemon/ansemlp_index_node**

Hub `/join` defaults `NODE_REPO_HINT` to that URL (`NEXT_PUBLIC_NODE_REPO_URL` optional override).

Package name: `ansemlp_index_node` (this folder may still live at `packages/ansem-node` in the hub monorepo).

## Current mirror (until ownership transfer)

Content is also at **https://github.com/mike-malbro/ansemlp_index_node**.  
Transfer to `i-am-aemon` was initiated — **accept it while logged in as `i-am-aemon`**.

## Option A — copy (fresh standalone)

```bash
cd /path/to/ansemindex/packages/ansem-node
git init
git add .
git commit -m "ansemlp_index_node — pull index, fund SOL, deposit independently, run fee ticks"
git branch -M main
git remote add origin https://github.com/i-am-aemon/ansemlp_index_node.git
# until transfer accepted:
# git remote set-url origin https://github.com/mike-malbro/ansemlp_index_node.git
git push -u origin main
```

## Option B — subtree from hub (keeps history)

```bash
cd /path/to/ansemindex
git subtree split -P packages/ansem-node -b ansemlp-index-node-publish
git push https://github.com/i-am-aemon/ansemlp_index_node.git ansemlp-index-node-publish:main
```

## After publish

1. Confirm `gh repo view i-am-aemon/ansemlp_index_node --web` (or mike-malbro mirror).
2. Railway: new service from the **node** repo, secrets only, `DRY_RUN=true` until ready.
3. Join page `/join` → “Node repo →” links here.

**Do not** put Mike’s private keys in the published repo. Influence / controller LP pubkey in docs is fine.
