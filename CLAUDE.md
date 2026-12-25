# website_k8s

This repository is the GitOps source of the Verseghy website platform. The
Argo CD instance in the hub's `verseghy` namespace syncs every Application
defined here automatically, and every one except `microshift-infra-eso-operator`
(an upstream Helm chart whose version is pinned in
`microshift-infra/applications/eso.yaml`) takes its manifests from `master`, so
a merge changes running clusters. The rules below win over generic advice; each
one says why it holds.

## Where things run

- **Hub** (Argo CD destination `in-cluster`): OpenShift Container Platform.
  Argo CD, Prow (`verseghy-website/prow/`), the PAC and Shipwright builds
  (`verseghy-website/builds/`), Argo CD Image Updater
  (`verseghy-website/image-updater/`), Red Hat Developer Hub with its
  PostgreSQL (`verseghy-website/rhdh/`), `verseghy-website/eso-in-cluster/`,
  the monitoring of the production site in the namespace `verseghy-monitoring`
  (`verseghy-website/hub-monitoring/`), and the LAN-only staging namespace
  `verseghy-website-staging` (`verseghy-website/staging/`), which reuses the
  edge's manifests through kustomize.
- **Edge** (destination `verseghy-microshift`): MicroShift. The sites
  (`frontend`, `backend`, `backend2`, `backend2-redis`, `backend3`, `media`,
  `mysql`, `postgres`, `static`, `eso` under `verseghy-website/`),
  `verseghy-website/hub-metrics-reader/` (the account with which the hub's
  monitoring reads the metrics ports) and `microshift-infra/`.
- `verseghy-website/application.yaml` and `microshift-infra/application.yaml`
  are the roots; they sync the Applications in their `applications/`
  directories. Each Application's `spec.destination` names its cluster.
- `catalog/` holds the Developer Hub catalog entities. Developer Hub reads
  `catalog/all.yaml` from `master` (the `catalog.locations` entry in
  `verseghy-website/rhdh/app-config.yaml`); Argo CD does not sync it.
- `services/`, `microk8s/` and the top-level `config.yaml` are not the source
  of any Application.

## Cluster access

- **Use `oc`, never `kubectl`.** Both clusters are OpenShift distributions, and
  the guardrails below parse `oc` command lines, so the hook blocks `kubectl`
  outright.
- **Never force-delete a pod** (`--force`, `--grace-period=0`). Force deletion
  removes the pod from the API before its containers stop, so a replacement can
  start while the old one still writes to the same ReadWriteOnce volume, such
  as MySQL's (`verseghy-website/mysql/`). Delete the pod normally; if it does
  not terminate, stop and ask the maintainer.
- **Never delete a PersistentVolumeClaim, PersistentVolume, Argo CD Application
  or ApplicationSet.** The PVs bound to the PVCs in the hub's `verseghy`
  namespace have reclaim policy `Delete`, and every Application here carries the
  `resources-finalizer.argocd.argoproj.io` finalizer, so a deletion destroys
  the data or every resource the Application manages (a root takes all of its
  Applications with it). A human does it, after checking that the reclaim
  policy is `Retain` and that a verified backup exists.
- **Change the clusters through a pull request, not with `oc apply`, `edit`,
  `patch` or `scale`.** Auto-sync applies `master` again after the next merge
  and replaces a manual change, which nobody reviewed either. Read-only
  commands (`oc get`, `describe`, `logs`, `diff`, `kustomize`,
  `apply --dry-run=server`) are fine.
- **Removing a manifest does not delete its resource.** Auto-sync runs without
  `prune`, so the resource stays and its Application shows `OutOfSync` until a
  human prunes it.
- **Never run a command that reads or writes the databases this repository
  deploys** (MySQL on the edge, which `backend` and `backend2` use,
  backend3's PostgreSQL on the edge, Developer Hub's PostgreSQL on the hub,
  and staging's PostgreSQL and throwaway MySQL on the hub, which hold copies
  of production data): no database client, and no
  application command such as `php artisan migrate`, `db:seed` or `db:wipe` in
  the Laravel `backend` pod, neither through `oc exec`, `oc rsh` or `oc debug`
  nor through a remote host. They hold live data, and a human operates them.
  The one exception, to this rule and to the pull-request rule above, is
  staging's nightly rehearsal, next.
- **Agents may start staging's nightly rehearsal by hand and read its runs,
  and nothing else of it.** The CronJob `nightly-rehearsal` in
  `verseghy-website-staging` on the hub
  (`verseghy-website/staging/backend3/cronjob-nightly-rehearsal.yaml`) loads
  the newest production dump into staging's throwaway MySQL, recreates
  staging's PostgreSQL database and runs backend3's import into it. It is the
  planned way to test the import against a copy of production data, and its
  logs carry the import's report that agents work from (each import step
  prints its `summary.json` there). A Job started from it runs the CronJob's
  reviewed template and is no manifest that auto-sync would replace, so the
  pull-request rule's reasons do not hold for it. Two things are allowed:
  1. Start one run with
     `oc create job -n verseghy-website-staging --from=cronjob/nightly-rehearsal nightly-rehearsal-$(date -u +%Y%m%d%H%M)`,
     only after `oc get jobs -n verseghy-website-staging` shows every Job
     there as `Complete` or `Failed`, and not between 04:00 and 06:00
     Budapest time (`TZ=Europe/Budapest date`). A run drops and reloads both
     databases, also under a run that is still going and under
     `backend3-db-migrate`, the PreSync migration of a sync of
     `verseghy-website-staging-backend3`; and `concurrencyPolicy: Forbid`
     does not see a run started by hand, so the scheduled run (05:00, or up
     to an hour late) would start on top of it.
  2. Read the CronJob, its Jobs and their pods with `oc get`, `oc describe`
     and `oc logs`: status, events and logs, for example
     `oc logs -n verseghy-website-staging job/<job> -c dry-run` (or
     `-c apply`, `-c load-dump`). The CronJob's `UnexpectedJob` warning
     about a run started by hand is expected.

  Nothing else: no database client; no `oc exec`, `oc rsh`, `oc debug` or
  `oc port-forward` into a database or into the rehearsal's pods, and no pod
  of your own that mounts the rehearsal volume (`rehearsal-pv-claim`), whose
  dumps hold production's personal data and whose reports draft content
  (`report.md`), so both are for a human; no edit, patch, suspend or delete
  of the CronJob or its Jobs, because a run that hangs or has to stop is for
  a human. The exception covers no other CronJob, no other namespace and
  nothing on the edge (production). The guardrails below check only part of
  these limits: they block a database client run through `oc exec`,
  `oc rsh` or `oc debug` and a port-forward to a database port, but allow
  `oc delete job`, `oc patch cronjob`, `oc exec` or `oc rsh` without a
  client, a pod that mounts the rehearsal volume, and `oc create job --from`
  of any CronJob in any namespace, so the rest holds by this rule alone.

## Builds and images

- **Production images are built only by Pipelines-as-Code (PAC) and Shipwright
  on the hub, never by GitHub Actions**, which is for PR checks such as this
  repository's `check`. Each build pins its source to the pushed commit
  (`verseghy-website/builds/README.md`), and the source repository's
  `.tekton/push.yaml` tags the image with that commit's full SHA
  (`ghcr.io/verseghy/<repository>:<SHA>`), so every tag that Image Updater
  promotes names the commit it was built from.
- **A new repository's PAC `Repository` CR
  (`verseghy-website/builds/pac-repository-<name>.yaml`) merges before the
  first push to its `master` that carries `.tekton/push.yaml`.** PAC ignores the
  events of a repository without a CR, so a push that lands first builds no
  image.
- **Image Updater promotes PAC-built images only to full 40-character commit
  SHA tags** (`newest-build` with `allowTags: regexp:^[0-9a-f]{40}$` in
  `verseghy-website/image-updater/imageupdater.yaml`), so a `latest` or short
  tag can never reach the sites. `mysql` and `redis` each follow one semver
  patch line instead, and `postgres` the minor releases of PostgreSQL 18.
- **A new app's first image tag is set by hand** in the `images:` entry of its
  `kustomization.yaml` (for a PAC-built image, the full SHA of a commit whose
  build succeeded), and the app gets its entry in `imageupdater.yaml`. Image
  Updater only updates an image that the Application already runs
  (`forceUpdate` is not set and keeps its default, `false`), so it never makes
  the first deployment; afterwards it opens the bump PRs here.
- **`verseghy-website/media/nginx.conf` and the media container's image are
  copied from website_backend3's `deploy/media/` at the commit that
  `verseghy-website/media/kustomization.yaml` names; never edit them here.**
  nginx.conf is that commit's file with its comment lines removed, which nginx
  skips, so it configures the server that website_backend3's media contract
  suite tests in that image. A change starts there and arrives here as a new
  copy, checked with the drift check in that file's header. The media image
  therefore has no entry in `imageupdater.yaml`.
- **`verseghy-website/builds/buildstrategy-buildah-ubi9.yaml` lists its
  differences from the Builds operator's `buildah` ClusterBuildStrategy in its
  header and is diffed against it after every operator upgrade** (the header
  says how). It is a copy that the operator does not reconcile, kept because the
  operator's UBI 10 image needs x86-64-v3 CPUs that the hub lacks, so it does
  not pick up the operator's changes by itself.

## Review and merge

- **Every pull request here waits for a human `lgtm`.** Tide merges a
  website_k8s PR only with both `lgtm` and `approved` (the org-wide query in
  `verseghy-website/prow/configmaps.yaml`), and a merge is deployed at once.
  An agent never applies `lgtm` or `approved` itself, by command or by label,
  and never merges; Image Updater's bump PRs wait for the same review.
- **CI job names are branch-protection contracts.** Required contexts are listed
  by name in the `branch-protection` section of
  `verseghy-website/prow/configmaps.yaml` and in each repository's GitHub
  ruleset, and Tide waits for every one, so a renamed job whose old context is
  still required blocks every merge in that repository. Rename both in the
  same change. Here only `tide` is required today; `check`
  (`.github/workflows/ci.yaml`) is not.
- **The `verseghy-prow` GitHub App (id 2748019) stays a bypass actor
  (`bypass_mode: always`) on every ruleset that requires reviews.** Tide
  merges as that app, and Prow's `lgtm` and `approved` are labels, not GitHub
  reviews, so without the bypass the ruleset refuses every Tide merge (this
  repository's `master` ruleset requires a code-owner review).

## Red Hat documentation

Read the docs for the version that is running, confirmed from the live system,
never from a host name, a search result or memory: Red Hat versions each product
and each minor separately, and a search often lands on another one. The hub's
release image decides its product
(`oc get clusterversion version -o jsonpath='{.status.desired.image}'`): it is
`ocp-release`, so read the OCP docs, although the hub's host names say `okd4`;
`{.status.desired.version}` gives the version. An operator's version is its CSV
(`oc get csv -n <namespace>`), the edge's is `microshift version` on the host.
Pin the docs to that version with the version selector, and name the product
and version when you quote them.

## Guardrails

Two layers stop destructive commands before they run. Do not work around them;
if one blocks legitimate work, stop and ask the maintainer.

1. **Deny rules** in `.claude/settings.json`: `oc delete` of PVCs, PVs, Argo CD
   Applications, namespaces and projects; `argocd app delete`,
   `argocd app delete-resource`, `argocd app confirm-deletion` and
   `argocd appset delete`; `oc patch` and `argocd app patch-resource` of
   finalizers or to a `Delete` or `Recycle` reclaim policy; `argocd app patch`
   of finalizers; Argo CD's `deletion-approved` annotation in an `argocd`,
   `oc patch` or `oc annotate` command; `--force --grace-period=0`; and
   `kubectl`. A Redis client in a cluster or in a pod you start, and an
   inline manifest, have no deny rule, as the database clients have none;
   the hook checks them.
2. **The hook** `.claude/hooks/guard-bash.sh` checks every Bash command,
   including `sh -c` wrappers, here-strings, heredocs and piped `echo` or
   `printf` scripts that a shell reads, `echo` or `printf` output that the
   shell runs from a substitution (`bash <(echo ...)`, `eval "$(echo ...)"`,
   `"$(echo oc)" delete ...`), text that `xargs` or `parallel` pass on as
   arguments (`echo confirm-deletion <app> | xargs argocd app`), also from a
   heredoc (`xargs oc <<'EOF'`) or a here-string that `cat` passes on
   (`cat <<< '...' | xargs oc`), other spellings (`$'...'` quoting
   included), options before the `oc` verb (`oc --wait ns delete web` runs
   `oc delete ns web`) and commands run through `oc exec`, `oc rsh` or
   `oc debug`. It reads a heredoc on every line of a command, also after a
   `<` (`oc apply -f <(cat <<'EOF'`), beside another one, inside the scripts
   that a shell runs and when the pipeline goes on after its body; a `<<`
   that may stand inside quotes is read both as a heredoc and as text, so
   it cannot hide the commands after it. A heredoc's delimiter is the word
   after `<<` as bash reads it, so `<<\EOF`, `<<'@@'`, `<<E"O"F` and
   `<<'END OF'` count as `<<'EOF'` does; a heredoc whose delimiter line
   never comes runs to the end of the command, as in bash; and one whose
   delimiter the hook cannot know (`<<$(...)`, a quote that does not close
   on the line) makes the rest of the command count both as its body and
   as commands. A `<<` in arithmetic (`((n<<2))`, `$((1<<2))`) or in a
   parameter expansion (`${x//<</y}`) is no heredoc and hides nothing. A
   redirection, in any of bash's forms and at any place, is no word of the
   command, so `oc delete 2>/dev/null pvc data` counts as
   `oc delete pvc data`. What a subshell or brace group, an `if`, a `case`
   or a loop prints (`{ echo ...; } | sh`, `done | sh`) and `< <(echo ...)`
   count as piped text, and an `echo` or `printf` counts after a shell
   keyword (`if true; then echo ... | sh; fi`) and after `env`, `sudo` and
   the other words that run a command, too. It blocks `kubectl`; force
   deletion (`--force` on `oc delete` or `oc replace`, or with
   `--grace-period=0`);
   `oc delete` of a PVC, PV, Application, ApplicationSet, namespace or
   project, also when its arguments come from an `oc get` of one through
   `$(...)`, `xargs` or `-f -`, and every `oc delete --raw`;
   `argocd app delete`, `argocd app delete-resource`,
   `argocd app confirm-deletion` (which approves the deletions that a
   `Prune=confirm` or `Delete=confirm` sync option holds back) and
   `argocd appset delete`, also under argocd's download names
   (`argocd-linux-amd64`); an `oc patch` or `argocd app patch-resource` that
   changes finalizers or sets a reclaim policy to `Delete` or `Recycle`, also
   through JSON or YAML escapes (`f\u0069nalizers`), or that replaces or
   removes a whole object or its metadata, or that holds a YAML binary tag
   (`!!binary`), a tag with a `%` escape or a `%TAG` directive, behind which
   kubectl decodes text that the hook does not read (setting `Retain` is not
   blocked); an `argocd app patch` that changes an Application's finalizers
   the same way, additions included, because they decide what deleting the
   Application takes along; an `oc annotate`, `oc patch` or `argocd`
   command that names Argo CD's `argocd.argoproj.io/deletion-approved`
   annotation, which approves the same held-back deletions, and an inline
   manifest that names it (a heredoc, a here-string, piped `echo` or
   `printf` text or `<(echo ...)` that `oc apply`, `oc create` or
   `oc replace` reads); the data-wiping commands of application
   CLIs in every form: Laravel's `artisan migrate:fresh`, `migrate:refresh`,
   `migrate:reset`, `migrate:rollback` and `db:wipe` (also abbreviated, as in
   `m:fr`) and the `db reset`, `db down`, `db truncate` and `db seed --reset`
   subcommands of any program; `sea-orm-cli migrate fresh`,
   `migrate refresh`, `migrate reset` and `migrate down` against any
   database, a local one included, because a database that answers on
   localhost here may be a cluster's one behind a port-forward or an ssh
   tunnel, also under sea-orm-cli's other program name `sea`
   (`sea migrate fresh`; the package installs both names) and with grouped
   short options (`sea-orm-cli migrate -vu <URL> fresh`), while read-only
   commands such as `sea-orm-cli migrate status` stay allowed against a local
   database; `oc port-forward` to a PostgreSQL,
   MySQL, MariaDB or Redis port, because the forwarded database then answers
   on localhost; and `psql`, `pg_restore`, `mysql`, `mariadb` and
   `sea-orm-cli` (or `sea`) aimed at a database that is not local (localhost,
   127.0.0.1, ::1 or a Unix socket), or run inside a cluster (in the command
   part of `oc exec`, `oc rsh` or `oc debug`, or in a script piped or fed to
   them); and the Redis clients `redis-cli`, `redis-benchmark` (which runs
   any command it is given), `valkey-cli` and `keydb-cli` run inside a
   cluster the same way, whatever their command (`redis-cli ping` too), or
   as the command of a pod you start: in the command part, the
   `--overrides` JSON and the stdin text of `oc run`, in the command part of
   `oc create job`, `cronjob`, `deployment` or `deploymentconfig`, or named
   in an inline manifest that `oc apply`, `oc create` or `oc replace` reads.
   A Redis client on this host is not checked: the clusters' Redis answers
   here only through a port-forward, which is blocked. Its message says what
   to do instead.

   For a client run inside a cluster, the Redis clients included, the hook
   reads only the command that runs in the pod: the words after `--` for
   `oc exec` and `oc debug`, for `oc rsh` the words after the pod and the
   program its `--shell` names, and for `oc run` and the `oc create`
   subcommands above the words after the pod's name, before `--` and after
   it (`oc run tmp --image=redis --command redis-cli -- -h <service>` runs
   `redis-cli`).
   A pod, container, namespace or image whose name looks like a client does
   not count, and neither does a data path, so
   `oc exec -n verseghy deploy/mysql -- df -h`,
   `oc rsh deploy/mysql ls -l /var/lib/mysql` and
   `oc run redis-cli --image=redis -- redis-server` are allowed, while
   `oc exec postgres-0 -- sh -c 'cd /tmp;psql'` is blocked. A database client
   in a pod you start keeps its target check (`oc run ... -- psql -h
   localhost` is allowed, `-h postgres` is not).

Two standing rules come with these checks, next to the ones under "Cluster
access": **never approve a deletion that Argo CD holds back**, in any way
(`argocd app confirm-deletion`, or the `deletion-approved` annotation set by
a command, a patch or a manifest), and **never run a Redis client against
the clusters' Redis** (`redis-backend2` on the edge). A human approves a
held deletion, after checking what Argo CD would then delete and that a
verified backup exists. Both rules hold where the hook does not look.

The hook fails closed: it blocks the command when `jq` is missing, when it
cannot read its input and on any error of its own, and `"onFailure": "block"`
on its entry in `.claude/settings.json` blocks the command when the hook cannot
start, crashes or times out. That field needs Claude Code v2.1.295 or later;
an older client ignores it, and then such a failure lets the command run. The
entry runs the hook in exec form (`"args": []`, no shell), so a project path
with spaces needs no quoting. A client older than v2.1.139 ignores `"args"`
and runs the entry in shell form, where a project path with a blank does not
start the hook at all, so the command runs unchecked.

Both layers match command text, and this repository has no code-level guard, so
a destructive cluster change still depends on the rules above and on human
review. Neither layer covers:

- commands that come from files or scripts, for example `oc delete -f`,
  `oc apply -k`, `oc patch --patch-file` or `oc exec -i <pod> -- sh < script.sh`;
- resource names that another command produces when the command line runs no
  `oc get` of a protected kind, for example `oc delete $(cat names.txt)`, and
  text that only a shell run computes: a variable's value
  (`P=psql; oc exec <pod> -- $P`), `printf` formats, `echo -e` escapes,
  brace expansion (`deletion-appro{v,}ed`), globs or decoded output
  (`base64 -d`), and a substitution that fills in only part of the command
  name (`o$(echo c) delete ...`) or a double-quoted one with double quotes
  inside (`"$(echo "oc")" delete ...`);
- a `db` subcommand that `xargs` or `parallel` pass to a program the hook
  does not list (`echo reset | xargs app-cli db`), and two spellings of the
  stdin readings: a `cat` here-string inside a group whose output is piped
  on (`{ cat <<< '...'; } | oc exec -i <pod> -- sh`), and a heredoc inside a
  group whose closing `)` or `}` is not on the line after the body;
- some command names with a backslash inside them, and a command name that
  is split over two lines;
- a Redis client patched into an existing pod spec (an `oc patch deploy ...`
  that sets a container's command, `oc set probe ... -- redis-cli ...`,
  `oc set deployment-hook ... -- redis-cli ...`), which the workload's next
  pods then run; a pod that `oc adm must-gather --image=<image> --
  <command>` starts; a pod started from an image whose entrypoint is a
  Redis client, which gets only arguments
  (`oc run tmp --image=<client image> -- -h <service> FLUSHALL`), because an
  image's name does not count; the text that `oc attach -i` passes to a
  container that is already running, which its main process gets on stdin
  (`echo 'redis-cli ...' | oc attach -i <pod>` after
  `oc run <pod> --stdin --attach=false ... -- sh`, or `FLUSHALL` sent to a
  Redis client that runs there); a raw socket or any other program that
  speaks the Redis protocol (`printf 'FLUSHALL\r\n' | nc ...` in a pod); and
  other database clients and tools the hook does not list, in any pod, the
  MySQL and PostgreSQL ones included
  (`oc exec deploy/mysql -- mysqladmin -u root -f drop <database>`,
  `oc exec deploy/postgres -- dropdb <database>`), and a database served on a
  port that the port-forward check does not know;
- a database client or a data-wiping command in an inline manifest or in the
  text that `oc run` passes to its pod on stdin, where only the Redis
  clients and the `deletion-approved` key count (a client in the command
  part of a new pod keeps its target check, and a wipe command there is
  blocked);
- the other ways to drop finalizers, replace an object or set a reclaim
  policy: `oc replace`, `oc apply` and `oc edit`, an inline manifest
  included (for example
  `oc get pvc data -o json | jq 'del(.metadata.finalizers)' | oc replace -f -`,
  or a heredoc with `finalizers: []` or
  `persistentVolumeReclaimPolicy: Delete` for `oc apply -f -`), and
  `oc replace --raw`;
- Argo CD's `deletion-approved` annotation, or a Redis client, in a manifest
  that does not stand in the command text: in a file or a kustomization
  (`oc apply -f job.yaml`, `-k`), in another command's output, in an editor
  (`oc edit`, `argocd app edit`), or in an Application that
  `argocd app create -f -` or `-f <(...)` reads (with `--upsert` it can set
  the annotation);
- `argocd app sync --prune` or `argocd app set --auto-prune`, which delete
  what the manifests no longer hold;
- an ssh tunnel to a database (`ssh -L 15432:<db>:5432 <host>`), which makes
  it answer on localhost as a port-forward does;
- file commands in a pod, for example
  `oc exec <pod> -- rm -rf /var/lib/postgresql/data` or
  `oc exec deploy/mysql -- rm -rf /var/lib/mysql`;
- commands that an interpreter runs (`python3 -c 'import os; os.system(...)'`)
  and output redirected into a process substitution (`echo '...' > >(bash)`);
- application commands that write to a database without wiping it, for
  example `oc exec deploy/backend -- php artisan migrate`, `db:seed` or
  `tinker`.

The rules above still apply to all of them.

The hook also blocks a little too much, which fails safe:

- every `oc patch`, `argocd app patch-resource` or `argocd app patch` that
  names finalizers is blocked, additions included, because the hook cannot
  tell every removal from an addition; adding a finalizer is a task for a
  human. So is every strategic merge `$patch: replace`, `$patch: delete` or
  `$retainKeys` in such a patch, wherever in the patch it stands; every
  `path` set to `""`, `/metadata`, a YAML block scalar, an alias or a tag
  whose value starts on the next line; every YAML alias used as a key
  (`*k: ...`), and text in a value that looks like one; every YAML binary
  tag (`!!binary`), tag with a `%` escape and `%TAG` directive, whatever
  its text decodes to; an escape behind an escaped backslash
  (`\\u0066inalizers`, which the hook reads as finalizers); and every
  `oc delete --raw`;
- any word that names `deletion-approved` in an `oc annotate`, an `oc patch`
  or any `argocd` command is blocked, also in a command that only prints the
  key (`argocd app list --selector deletion-approved=yes`) or in which
  `argocd` is only an argument (`grep -rn argocd docs/deletion-approved.md`),
  and any name that starts with `argocd-`, `argocd_` or `argocd.` counts as
  argocd there. Read the annotation with `oc get` or `oc describe`, or pipe
  `argocd app get <app> -o json` to `jq` or `grep`;
- `argocd app delete-resource` is blocked for every kind, because the hook
  cannot tell a PVC from a pod there; delete a pod with `oc delete pod`;
- the port-forward check knows databases by their ports: a port-forward to
  5432, 3306, 33060, 6379 or 26379, or to a named port that contains
  `postgres`, `mariadb`, `sql`, `redis` or `sentinel` or is `db`, is blocked,
  whatever the service is, while the pod or service name does not count
  (`oc port-forward -n verseghy svc/postgres 19187:metrics` is allowed);
- an option that the hook does not know, right before an `argocd app` or
  `argocd appset` subcommand, may take the next word as its value, so the
  positional word after that one counts as the subcommand too:
  `argocd app --new-option get delete` is blocked for an Application named
  `delete`. An `oc` verb is read the same way: an option before it that the
  hook does not know may take the next word, so
  `oc --new-option get delete pvc` is blocked, although oc refuses it;
- text that `oc exec`, `oc rsh` or `oc debug` reads on stdin counts as a
  script that runs in the cluster, even when the program in the pod is not a
  shell, and `echo` or `printf` output in a process substitution counts as a
  script whenever a shell gets it, also as an argument of a script
  (`bash run.sh <(echo ...)`);
- a word counts as a command in more places than a shell runs it: the word
  after any `-c` option is read as a command line, so
  `grep -c kubectl CLAUDE.md` is blocked (use the Grep tool); an `oc` word
  anywhere in a command counts (`echo oc delete ns web`); a substitution
  after a runner word counts as the command name, also after the runner's
  own options (`sudo -u root $(echo oc) delete ...`); and in the command
  part of `oc exec`, `oc rsh` or `oc debug`, a client's path in a bin
  directory counts (`ls /usr/lib/postgresql/18/bin/psql`);
- a PR body or comment that quotes a whole in-cluster command
  (`gh pr comment <n> --body 'oc exec deploy/redis-backend2 -- redis-cli FLUSHALL'`)
  is blocked, as the command itself is; pass such text with `--body-file`
  (`gh pr create --body-file <file>`, `git commit -F <file>`);
- a Redis client in a pod you start is blocked whatever it runs, so
  `redis-cli ping` or a benchmark there is a task for a human too; in the
  `--overrides` JSON of `oc run`, in the text that `oc run` passes to its
  pod on stdin (whatever program the pod runs) and in an inline manifest, a
  client counts wherever its name stands as a word, so a label, an
  environment value, a comment or a log file name such as `redis-cli.log`
  counts too, while `redis-cli-0` or `my-redis-cli` does not; and an inline
  manifest that only mentions the `deletion-approved` key is blocked as
  well, a `--dry-run=server` one included. Every text on the stdin of
  `oc apply`, `oc create` or `oc replace` counts as a manifest, whatever its
  `-f` says, so an `oc create secret` or `configmap` that reads text naming
  a client or the key on stdin is blocked too;
- the line that receives a heredoc is read with its quotes removed, so a
  commit, PR or issue title that names `oc run`, `oc apply`, `oc create` or
  `oc replace` makes the body after it count as a pod's stdin or as a manifest
  (`gh pr create --title "... oc run ..." --body "$(cat <<'EOF'` with a body
  that names `redis-cli`), and a `<<` after a line that the hook's quoting
  model does not read (one with a backslash, a backtick or `$'...'`, other
  than in the word after a `<<` that the model is sure of, or an unclosed
  `((`, `${` or `$[`) makes the hook read the command a second time with
  the body as commands; pass such a body with `--body-file <file>` or
  `git commit -F <file>`;
- a `<<` whose delimiter line never comes counts as a heredoc that runs to
  the end of the command wherever the quoting model cannot tell it from
  text, so after `oc exec <pod> -- echo $((1<<$n))` the commands on the
  next lines count as the stdin script of that `oc exec`; write such a
  shift in a command of its own or with plain numbers (`$((1<<2))`);
- an option value with blanks of `oc run` or `oc create` can make the hook
  take another word for the pod's name, so
  `oc run --env 'X=a b' redis-cli --image=redis` is blocked;
- where the hook cannot tell which value of a database variable a command
  gets (after a subshell, a pipeline, a background command or a `NAME=value`
  argument), it checks every possible one, the environment's included, so
  `(export PGHOST=db.example.com); psql` and
  `echo PGHOST=db.example.com; psql` are blocked. A value set for one plain
  command counts only for that command: to set it for several, `export` it
  or repeat it before each one;
- every word after `artisan` that is not an option counts as its command name,
  so `php artisan help migrate:fresh` is blocked too, and a sea-orm-cli wipe
  subcommand counts whatever options follow it, so
  `sea-orm-cli migrate fresh --help` is blocked
  (`sea-orm-cli migrate help fresh` is not).

Claude Code reads `.claude/settings.json` from the directory a session starts
in, so start sessions at the repository root. Personal
`.claude/settings.local.json` files stay untracked (`.gitignore`); they may add
rules but cannot remove the committed deny rules, because deny rules are
checked first.

The hook's tests need bash and jq, and no network or cluster access; CI runs
them in the `check` job of `.github/workflows/ci.yaml`. When the oc 4.22
client is on PATH, one case also compares the hook's list of oc options that
take a value with that client's help (offline). Run them before you change
the hook or the settings:

```sh
bash scripts/tests/test-guard-bash.sh
```

A change that alters a rule, a command or the layout updates this file in the
same PR.
