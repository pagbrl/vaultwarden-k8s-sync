# AGENTS.md — deployment context

The `README.md` documents this tool. This file records how it is deployed and
operated in practice.

## Role

Secrets never live in git. They live in **Vaultwarden** and this CronJob
reconciles them into Kubernetes:

- Reads the secure-note items of the collections named in `SYNC_MAPPINGS`
  (`perItem`: one item, typically `<svc>-env`, per service).
- Writes one **Secret** per item into the namespace the mapping names.
- Workloads consume it via `envFrom: secretRef: <svc>-env`.
- Pair it with a reloader (e.g. **Stakater Reloader** with `autoReloadAll:
  true`) so a Vaultwarden edit restarts the workloads that read the Secret.
- Runs on a **15-minute schedule**; `kubectl create job --from=cronjob/…`
  triggers it immediately.

## Deployment

`deploy/` is a **neutral base**: placeholder `VAULTWARDEN_SERVER`, empty
`SYNC_MAPPINGS`, no RBAC. Every cluster deploys it from its own gitops
repository as a Kustomize remote base, pinned to a commit, with an overlay
that sets the server, the mappings and one Role + RoleBinding per target
namespace (`deploy/rbac.example.yaml`). No consumer's configuration lives in
this repository.

Bootstrap credentials (`BW_PASSWORD`, `BW_CLIENTID`, `BW_CLIENTSECRET`) come from
an **out-of-band** `vaultwarden-bootstrap` Secret (see
`deploy/bootstrap-secret.example.yaml`) — applied by hand, never in git.

## The bw-state PVC (don't drop it)

`deploy/pvc.yaml` persists the `bw` CLI state (HOME `/home/app`) across CronJob
runs. Without it, every run started unauthenticated, ran `bw login --apikey` with
a fresh **device identifier**, and Vaultwarden emailed a "New Device Logged In"
notification each time. With the PVC the syncer logs in once; later runs see `bw
status` already authenticated and only unlock — no new device, no email.

## Editing secrets

Edit the secure note in Vaultwarden (UI or `bw`), then let the CronJob sync.
The Secret name and the `KEY=VALUE` note format are the contract with the
Deployments that read them. Hostnames in values are **k8s Service DNS**
(hyphens, e.g. `backend-redis`).
