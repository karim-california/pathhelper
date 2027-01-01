# AI Merge Hunk Packet: `skill.md`

Preserve target-specific lines and incorporate upstream GitMap rules.

## Upstream Lines Absent Locally
```diff
+ - `gitmap clone|cfr|cfrp <url|ssh-url> --pssh "<ssh-email>"`: Provisions/reuses an isolated key in `~/.ssh/gitmap-pssh/<hostAlias>/id_ed25519`, writes the `Host <hostAlias>` stanza to `~/.ssh/config`, registers a write Deploy Key when authenticated, clones with `core.sshCommand` + `user.email`, and synchronizes GitHub Desktop (`gitmap gd sync-ssh`).
+ ## Repo-Scoped HTTPS-to-SSH Conversion & Isolation (`RCA-84`, `RCA-91`)
+ 1. **Repo-Scoped-Only `CanConvertToSSH`:** `CanConvertToSSH` (`cli/cloner/safe_pull_ssh.go`) checks `gitutil.HasRepoLocalAccessToken` (embedded URL credentials `https://user:token@...` and repo-local `.git/config` `http.*.extraheader`), custom SSH host aliases, and repo-local `core.sshCommand` ONLY. Ambient OS credentials in Windows Credential Manager never block HTTPS-to-SSH conversion for plain HTTPS remotes, and `QueryGitCredentialFill` is strictly guarded with `-c credential.interactive=never`, `BuildSafeGitEnv()`, and a `5s` timeout.
+ 2. **`RCA-84` `Host gitlab.com` Isolation:** Global SSH config automation (`ssh deploy-keys`) may add `IdentitiesOnly yes` to `Host github.com`, but MUST NEVER add or modify a global `Host gitlab.com` stanza or overwrite repo-local `core.sshCommand` / `folder_ssh_bindings`.
+ 3. **`RCA-01.10` Byte-Exact `insteadOf` Hygiene:** Verified `url."git@github.com:".insteadOf` rules MUST use exact zero-whitespace prefixes (`https://github.com/`) and strip any corrupted whitespace-padded entries while preserving PAT-embedded remotes (`RCA-88`).
```
