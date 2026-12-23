# swpx-access
Landing pages with guidance for users that need to access the platform.

`index.html` is the staging access page, served by GitHub Pages. It takes a QA user, on macOS or Windows, step by step through opening the SSH tunnel to staging, and then to staging's screens at `http://127.0.0.1:8080/` and the tunnel's other addresses.

This repository is public, but the page isn't: everything in it is encrypted. Any one of the team's desk passwords opens it, in the browser. Without one, all anyone sees is a password box.

## Protection

- The page's text is encrypted with AES-256-GCM under a random key, new for each build.
- That key is stored once per desk, encrypted under a key derived from the desk's password with PBKDF2-SHA256 (600,000 iterations and a random salt). Any desk's password opens the page, which then fills in that desk's ID.
- When the page carries SSH keys, a desk's private key is inside that desk's entry only: no other desk's password opens it. Every entry is padded to one size, so the page doesn't show which desks have one.
- The page loads nothing from anywhere and keeps nothing in the browser. Its Content-Security-Policy allows no connections, and runs only its own script, pinned by hash. GitHub Pages serves every FastFin project site from one origin, so browser storage would be shared with them.
- seed-gui's desk passwords are 32 random bytes (43 characters), so guessing them against the published page isn't feasible. The builder warns about any password under 16 characters.

**Git keeps every version.** An old `index.html` in the history still opens with the passwords it was built with, and still holds any keys it carried. When someone leaves, or a password or key leaks, change the credential itself (reset the desk's password; remove the key from `authorized_keys` on both hosts), then rebuild the page.

## Maintenance

The builder is `access/build-access-page.html` in swpx-deploy. It isn't here because it holds the page's text, hosts included, in the clear.

1. Open it in Chrome, Edge, Firefox or Safari. It's one file, and it works offline.
2. Paste the desk logins: seed-gui's `gui-logins.jsonl` as it is, or a JSON array, `[ {"password":"…","username":"QALGUI1"}, … ]`.
3. Optionally, load an SSH private key for each desk. Desks without one get swpx-deploy's make-your-own-key steps instead.
4. Check the connection settings, which come from swpx-deploy's README.
5. Build, download `index.html`, and commit it here.

Never commit the logins, the keys or the builder here. `.gitignore` refuses their usual names, but check `git status` before you push.

## Publishing

In Settings › Pages, under Build and deployment, choose **Deploy from a branch**: `main`, `/ (root)`. The page is then at `https://fastfin.github.io/swpx-access/`. `.nojekyll` makes Pages serve the files as they are.
