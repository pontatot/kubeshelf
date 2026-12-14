---
name: kubeshelf
description: How to work on the user's Kubernetes clusters when they keep one kubeconfig file per cluster (~/.kube/<name>.config) managed by the kubeshelf tools (kwhere, kswitch, kopen). Use whenever a task touches a cluster — "check namespace X", "which cluster has Y", "in the current/default kubeconfig", kubectl/helm against a cluster, reading pods/logs/secrets, switching the default kubeconfig or namespace, opening k9s.
---

# Working on clusters with kubeshelf

The user keeps **one kubeconfig file per cluster**: `~/.kube/<name>.config`. `~/.kube/config`
is a symlink to the current default, managed by `kswitch`. A terminal can also be **pinned** to
one config with `kswitch --here <cfg> [-n ns]`, which exports `KUBECONFIG=<overlay>:~/.kube/<cfg>.config`
in that shell only (the overlay, under `$XDG_RUNTIME_DIR/kubeshelf`, holds that shell's namespace).

The directory and suffix can be changed with `KUBESHELF_CONFIG_DIR` (default `~/.kube`) and
`KUBESHELF_CONFIG_SUFFIX` (default `.config`). If they are set, use them wherever this skill says
`~/.kube/<cfg>.config`.

| Command | Use it yourself? | Effect |
|---|---|---|
| `kswitch -l` / `kswitch --current` | yes, read-only | list configs / show the default config and its namespace, and the pinned one if your shell is pinned |
| `kwhere [-p] [-q] [-s] <ns>` | yes, read-only | which configs' clusters have namespace `<ns>` (parallel, exit 1 if none) |
| `kswitch <cfg> [-n ns]` | **only when asked** | repoints `~/.kube/config` for all of the user's shells; `-n` **writes** the namespace into the kubeconfig file |
| `kswitch -r` | **only when asked** | removes the default symlink |
| `kswitch --here <cfg>` / `kswitch --here -r` | **never** | pins / unpins a shell. Yours would only last for one command (each runs in a fresh shell) and leave an overlay file behind: `--kubeconfig ... -n ...` does the job. See *Pinned terminals* |
| `kopen` / `k9s` | **never** (interactive TUI) | suggest the user runs `kopen <cfg> -n <ns>` in their terminal |

With `KUBESHELF_WRAP_K9S=1`, `k9s` is a shell function wrapping `kopen` in the user's interactive zsh.

## Workflow

1. **Resolve the cluster to a config name, then stick to it.**
   - "current / default kubeconfig" → `kswitch --current`, then use that config name.
     The user may switch the default during a session (from another terminal too), so
     resolve it again each time they mention a "new default".
   - "the cluster in my terminal / this shell": if you were started from that terminal and it
     is pinned, `kswitch --current` shows it (see *Pinned terminals*). Otherwise you can't see
     another terminal's pin: ask which config, or ask the user to run `kswitch --current` there.
   - "namespace X" with no cluster named → `kwhere -q X`. Add `-p` for a substring match, and
     `-s` to avoid clusters using a credential plugin (EKS/GKE/OIDC) that could need a login.
     If several configs match, ask which one. If none matches, say so. Don't guess.
   - Names only → `kswitch -l`.
2. **Run every command with an explicit kubeconfig**, never through the symlink:
   ```sh
   KC=~/.kube/<cfg>.config
   kubectl --kubeconfig "$KC" -n <ns> get pods
   helm --kubeconfig "$KC" -n <ns> list
   ```
   Don't run `kswitch` to "get onto" a cluster: that changes global state for the user's
   other terminals and k9s, and `-n` edits their kubeconfig file (terminals pinned with
   `--here` keep their own namespace).
   Use `kswitch` only when the user asks to switch, and then report what it changed (it prints
   the new link and namespace). `kswitch --here` is no substitute (see the table).
3. **Errors**: `Forbidden` on listing namespaces means credentials limited to one namespace
   (`kwhere` marks these `(scoped credentials)`). Use the context namespace:
   `kubectl --kubeconfig "$KC" config view --minify -o jsonpath='{..namespace}'`.
   Timeouts or unreachable clusters: report them and don't retry in a loop. If `KUBECONFIG` is
   set but `kswitch --current` doesn't show a pin, kubectl ignores the symlink. Point that out.

## Pinned terminals (`kswitch --here`)

Your shell inherits `KUBECONFIG` from the terminal that started you. If that terminal was
pinned, so are you: plain `kubectl`, `helm` and `kopen` (without a config name) go to the
pinned cluster and namespace, not to the default. `kwhere` ignores the pin.

- Check with `kswitch --current`. When pinned, it prints `This shell is pinned to: <cfg>` and
  that shell's namespace, then the `Current default config: <cfg>` line.
- "This terminal / the current cluster" while pinned → the pinned config and namespace.
  "The default kubeconfig" → the `Current default config` line, never the pin. If the request
  is ambiguous and the two differ, ask.
- Still pass both explicitly: `kubectl --kubeconfig ~/.kube/<cfg>.config -n <pinned ns>`. The
  pinned namespace lives only in the overlay, so `--kubeconfig` alone falls back to the
  namespace saved in the file.
- Never run `kswitch -n` while pinned: it rewrites the overlay, which belongs to the user's
  terminal, and changes its namespace under them.
- The pin is frozen when you start. If the user re-pins or unpins that terminal later, your
  `KUBECONFIG` goes stale: kubectl fails (`cannot locate cluster ...`), `kswitch --current`
  reports a wrong mix of config and namespace, or, after an unpin, kubectl silently uses the
  file's namespace. If the user mentions changing the pin, or `kswitch --current` looks off, ask
  which config and namespace to use.

## Safety rules

These are defaults. Instructions from the user or their own configuration take precedence.

- **Production is sensitive.** Treat any config, namespace, host or container whose name has
  `prod` / `production` as a whole segment (`shop-prod`, `prod-db`; not `producer`) as a
  sensitive remote target. Treat the other clusters with the same care.
- **Stay within what the user authorized.** When they grant access ("check namespace X in the
  current default kubeconfig"), stay in that config and namespace. Approval for one namespace
  or cluster does not carry over to another, or to a later "new default".
- **Read-only by default**: `get`, `describe`, `logs`, `top`, `auth can-i`, `kwhere`.
  Before anything that mutates (`apply`, `delete`, `edit`, `patch`, `scale`, `rollout restart`,
  `exec` with side effects, `helm upgrade`, `kswitch`), confirm first unless the user explicitly
  asked for exactly that.
- **Secrets**: read only the secret and the keys the task needs. Use them directly in the
  check (e.g. pipe them into the test command) instead of printing them. When you report, mask
  values (`user=a***`, `password=<redacted>`). Never write them to files outside a temporary
  directory, to memory, or to any external service.
- **Kubeconfig files hold credentials**: don't `cat` them. For details, use
  `kubectl --kubeconfig "$KC" config view --minify` (redacts secrets) or a jsonpath for
  `server` / `namespace`. Never copy or edit a `~/.kube/*.config` unless asked.

## Handy recipes

```sh
kwhere -q monitoring | head -1                       # first config having 'monitoring'
for f in ~/.kube/*.config; do echo "$(basename "$f" .config): $(kubectl --kubeconfig "$f" config view --minify -o jsonpath='{.clusters[0].cluster.server}')"; done
readlink ~/.kube/config | xargs basename | sed 's/\.config$//'   # current default name, plain
cat ~/.cache/kubeshelf/namespaces/<cfg>              # cached namespaces, no network call
kubectl --kubeconfig "$KC" auth can-i --list -n <ns> # what these credentials may do
```

`kswitch -l` and `kswitch --current` print for humans: a header, indentation and
`(current default)` / `(pinned in this shell)` labels. Read them, but don't parse them in
scripts. Use `ls ~/.kube/*.config`, `readlink ~/.kube/config` or `kwhere -q` instead.
