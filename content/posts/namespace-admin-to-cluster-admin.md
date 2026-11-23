+++
title = "Your Namespace Admin Is Someone Else's Cluster Admin"
description = "A namespace admin created a Flux Kustomization, Flux's cluster-admin controller wrote a cluster-scoped object for it, and the audit log blamed the controller."
summary = "One tenant, admin in one namespace, two custom resources. Flux's cluster-admin controller created a Namespace for it, and the audit log names the controller. What the log shows, and what the fixes actually change."
date = 2026-11-23T00:30:00+08:00
draft = false
categories = ["Kubernetes Security"]
series = ["Kubernetes Multi-Tenancy"]
tags = ["kubernetes", "rbac", "multi-tenancy", "flux", "cert-manager", "audit-log"]
+++

> **Scope note:** everything here comes from two single-node [kind](https://kind.sigs.k8s.io/) clusters on my laptop (kind v0.33.0, Kubernetes v1.37.0), both with API audit logging on, and a made-up tenant called `tenant-a`. No production cluster, no employer, no third party. There is no privilege-escalation payload in this post: the furthest it goes is showing that a tenant can make a `cluster-admin` controller do a cluster-scoped write, and I stop there. AI helped me write it.

*Where that permission came from (which Helm charts widen namespace `admin`, by how much, and how to audit your own cluster) is the subject of a follow-up post.*

I started with a simple question: if a tenant token leaks, how far can it go? I expected the answer to be in RBAC, one namespace and no further. It turned out to depend on what else is installed on the cluster, and RBAC doesn't show you that.

When we give a team `admin` in their namespace, we usually think "they can do anything, but only in there". In this blog I want to show how that stops being true once a controller like Flux is installed, what the audit log shows when it happens, and what the fixes change.

**TL;DR**

- A tenant with `admin` in one namespace, and nothing else, got a `Namespace` created by writing two Flux objects into its own namespace.
- Flux's chart, and Flux's official `install.yaml`, label their roles so every namespace `admin` can create `Kustomization`s. The controller that applies them is bound to `cluster-admin`.
- The audit log blames the controller. And the write is a `patch`, so a rule watching `create` misses it.
- Flux's `--default-service-account` stops the write, but the log's `user` field still names the controller. The tenant only shows up as `impersonatedUser`.
- Deleting the custom resource doesn't always undo what the controller wrote. cert-manager left its Secret behind. With Flux, the tenant's own `prune` setting decides.

# The Run

The tenant has `admin` in one namespace and nothing else. It can't create the thing it is about to end up with:

```text
$ kubectl auth can-i create namespaces --as=system:serviceaccount:tenant-a:tenant
Warning: resource 'namespaces' is not namespace scoped
no
```

So it asks a controller to do it instead. Two namespaced objects, and Flux's chart already gave it permission to create both:

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata: {name: lab-repo, namespace: tenant-a}
spec:
  interval: 1m
  url: ssh://git@git-server.flux-system.svc:2222/srv/git/repo
  ref: {branch: main}
  secretRef: {name: lab-repo-key}
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata: {name: tenant-app, namespace: tenant-a}
spec:
  interval: 1m
  sourceRef: {kind: GitRepository, name: lab-repo}
  path: ./
  prune: true
```

The repository is a toy git server in the lab (Flux's CRD only accepts `http`, `https` and `ssh`, hence the `ssh://` URL), and it holds one file: a `Namespace`. It sits in `flux-system` only because that was convenient. A real tenant doesn't need anything inside the cluster: any repository the source-controller can reach works the same way. The reconcile itself takes seconds. The five-minute gap in the log below is me fixing that server's key.

```text
$ kubectl get ns claimed-by-tenant --show-labels
NAME                STATUS   AGE   LABELS
claimed-by-tenant   Active   35s   created-by=flux-kustomize-controller,...
                                   kustomize.toolkit.fluxcd.io/name=tenant-app,...
```

Three audit lines tell the story. The first two name the tenant, and both are legal writes to objects it is allowed to create. The line that actually made the Namespace names the controller:

```text
12:17:14  system:serviceaccount:tenant-a:tenant                    create  kustomizations   tenant-app
12:17:14  system:serviceaccount:tenant-a:tenant                    create  gitrepositories  lab-repo
12:22:30  system:serviceaccount:flux-system:kustomize-controller   patch   namespaces       claimed-by-tenant
```

And what can that controller do?

```text
$ kubectl auth can-i '*' '*' --as=system:serviceaccount:flux-system:kustomize-controller
yes
```

Everything.

I stop here on purpose. In a real engagement the next step would be a `ClusterRoleBinding` to `cluster-admin`, and publishing that turns a research post into a working recipe. What's above is already enough to make the point: an identity limited to one namespace caused a cluster-scoped write, done by an identity that can do anything, in one hop, and the log puts the controller's name on it.

# Why This Works

The tenant never installed anything and never touched RBAC. Two things line up.

**Namespace `admin` grew.** The built-in `admin` ClusterRole has no rules of its own. In simple words, it's a label selector: kube-controller-manager merges the rules of any ClusterRole labelled `rbac.authorization.k8s.io/aggregate-to-admin: "true"` into `admin`, for as long as the label is there. `fluxcd-community/flux2` 2.19.1 ships `flux-edit` and `flux-view` with that label, so every namespace admin gets them for free:

```text
$ kubectl auth can-i create kustomizations.kustomize.toolkit.fluxcd.io --as=system:serviceaccount:tenant-a:tenant -n tenant-a
yes
```

My first guess was that this was a quirk of the community chart. It isn't. The official `install.yaml` (the manifest `flux install` and `flux bootstrap` apply) ships the same two roles with the same labels:

```bash
curl -sL https://github.com/fluxcd/flux2/releases/download/v2.9.5/install.yaml \
  | grep -n 'aggregate-to-admin\|name: flux-edit\|name: flux-view'
```

```text
6916:    rbac.authorization.k8s.io/aggregate-to-admin: "true"
6918:  name: flux-edit
6942:    rbac.authorization.k8s.io/aggregate-to-admin: "true"
6945:  name: flux-view
```

**The controller is cluster-admin.** The binding is right there, by name, in the manifest you applied:

```bash
kubectl get clusterrolebinding cluster-reconciler -o json \
  | jq '{roleRef: {kind: .roleRef.kind, name: .roleRef.name},
         subjects: [.subjects[] | "\(.namespace)/\(.name)"]}'
```

```json
{
  "roleRef": { "kind": "ClusterRole", "name": "cluster-admin" },
  "subjects": [
    "flux-system/kustomize-controller",
    "flux-system/helm-controller"
  ]
}
```

Flux says so itself, in the [multi-tenancy docs](https://fluxcd.io/flux/installation/configuration/multitenancy/):

> …the service account under which the controllers run, which has the `cluster-admin` role bound to it. This is convenient for a deployment in which all users are trusted.

A `Kustomization` with no `spec.serviceAccountName` reconciles as that ServiceAccount. So creating one isn't really "deploying an app". You are telling a cluster-admin what to apply. And it keeps going: the object is reconciled continuously, so whatever it applied comes back if someone deletes it.

# Other Controllers, Same Shape

Flux is the extreme case, but it's not the only one. My other audit-logged cluster ran cert-manager and external-secrets alongside Flux, and their charts give namespace `admin` their CRDs the same way. So I asked the same question for each: what can the controller on the other end do? Read the last column as an **upper bound**, not what the tenant can actually reach:

| The tenant can create | The controller | Its rights (upper bound) |
|---|---|---|
| `certificates`, `certificaterequests` | `cert-manager/cert-manager` | get and **create Secrets cluster-wide**, read CSRs, manage Certificates |
| `externalsecrets`, `secretstores` | `external-secrets/eso-external-secrets` | get and **create Secrets cluster-wide**, update namespaces, create `serviceaccounts/token` |
| `kustomizations`, `helmreleases` | `flux-system/kustomize-controller`, `helm-controller` | **cluster-admin**, via the `cluster-reconciler` binding |

cert-manager only writes Secrets into the `Certificate`'s own namespace, and external-secrets only into the `ExternalSecret`'s, so neither one gets the tenant into somebody else's namespace. What crosses the boundary is the **cluster-scoped input**: the signing key behind the `ClusterIssuer`, and the provider credentials behind the `ClusterSecretStore`. Flux is the only row where the controller's rights *are* the tenant's reach.

So on a cluster set up like that, with a CA-backed `ClusterIssuer` and a cloud-backed `ClusterSecretStore` (my lab had neither: a self-signed issuer and no cloud account), one leaked tenant token can get you three things: the cluster's CA signing certificates the tenant asks for, the secret store's cloud identity reading secrets for the tenant, and a full cluster takeover. Only the last one is what I ran.

# What The Log Says

The Run already showed the pattern: the tenant's name on the trigger, the controller's name on the effect. To see the whole picture, request bodies included, I ran a harmless version against cert-manager.

By default, cert-manager auto-approves `CertificateRequest`s that reference its own issuers. So the tenant asks a **cluster-scoped** issuer for a certificate for a name inside its own namespace. I created a token for the tenant ServiceAccount and used it directly, the way a leaked token would be used. No `--as` from an admin, so the log shows the real identity:

```bash
kubectl create token tenant -n tenant-a --duration=1h   # → a bearer token; I built a kubeconfig around it
kubectl --kubeconfig tenant.kubeconfig apply -f certificate.yaml
```

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata: {name: leak-demo, namespace: tenant-a}
spec:
  secretName: leak-demo
  dnsNames: ["app.tenant-a.svc.cluster.local"]
  issuerRef: {name: lab-selfsigned, kind: ClusterIssuer}
```

Mine is a self-signed issuer only because I didn't want to set up a CA in a blog lab. The realistic case is a CA-backed `ClusterIssuer`, where the same object gets a certificate that the rest of your infrastructure trusts, for an internal name.

The audit log a second later, one line per API write, with the controller's retry loops trimmed:

```text
07:42:55  system:serviceaccount:tenant-a:tenant            create  certificates        leak-demo
07:42:56  system:serviceaccount:cert-manager:cert-manager  create  certificaterequests leak-demo-1
07:42:56  system:serviceaccount:cert-manager:cert-manager  patch   secrets             leak-demo
07:42:56  system:serviceaccount:cert-manager:cert-manager  delete  secrets             leak-demo-p4zjd
```

The tenant's name shows up once. Everything after that is the controller. It's the same pattern as the Flux run, and the same for every controller in the table above.

![Sequence diagram: the tenant creates a Certificate and one audit line names the tenant; cert-manager then creates a CertificateRequest and patches a Secret, and every one of those lines names the controller.](/images/your-namespace-admin-is-someone-elses-cluster-admin/breach-sequence.svg)

There are four traps in that excerpt, and every one of them cost me time:

**The `delete` has no matching `create`.** cert-manager creates that temporary Secret with `generateName`, and an object created that way logs an **empty** `objectRef.name`. The name only appears in `responseObject`, at a level you should not be running for Secrets. So don't filter out empty names, and count creates by user and resource.

**The Secret is written with `patch`.** That's server-side apply. A rule watching `create secrets` misses it. The Flux run is the same: the Namespace was a `patch` too, so a rule on `create namespaces` would have missed it.

**`auditID` won't join them.** Every request gets its own, so you can't use it to connect the create and the later delete.

**The body only arrives at the last stage.** This is the one that bit me:

```text
stage RequestReceived   → requestObject: absent
stage ResponseComplete  → requestObject: present, dnsNames: [app.tenant-a.svc.cluster.local]
```

I had left `ResponseComplete` out of my audit policy by mistake, and only found out when the bodies came back empty. You still see that the tenant created something, but not what they created. If you want to drop a stage to save space, drop `RequestReceived` like the Kubernetes docs example does. That one is safe.

# Fixes

**Cheapest: stop the grant.** Both charts let you turn their aggregation off, and I rendered each one to check that the roles really leave `admin`:

| Chart | Flag | Roles still reaching `admin` |
|---|---|---|
| `flux2` 2.19.1 | `rbac.createAggregation=false` | 0 |
| `cert-manager` v1.21.3 | `global.rbac.aggregateClusterRoles=false` | 0 |

That only helps if your tenants aren't supposed to create these objects themselves. If they are, you need the controller-side fixes below. Other charts are messier (on external-secrets the obvious flag does nothing), and the follow-up post has the full table.

**Flux: `--default-service-account`.** Flux documents its own mitigations: `--default-service-account=<name>` on `kustomize-controller`, so a `Kustomization` without `spec.serviceAccountName` runs as that SA instead of the controller's; `--no-cross-namespace-refs=true`, so a `Kustomization` can't pull sources from other namespaces; and the [multitenancy lockdown](https://fluxcd.io/flux/installation/configuration/multitenancy/#lock-down-flux) manifests. I tested the first one. Delete the Namespace, add `--default-service-account=tenant`, and let the same `Kustomization` reconcile again:

```bash
# the chart's multitenancy.enabled=true sets this too (via multitenancy.defaultServiceAccount), but it
# applies the whole lockdown. To test one flag on its own, I appended it to the controller's args
kubectl -n flux-system patch deploy kustomize-controller --type json -p '[
  {"op": "add", "path": "/spec/template/spec/containers/0/args/-",
   "value": "--default-service-account=tenant"}]'
```

```text
$ kubectl get ns claimed-by-tenant
Error from server (NotFound): namespaces "claimed-by-tenant" not found

$ kubectl -n tenant-a get kustomization tenant-app -o jsonpath='{.status.conditions[0].message}'
Namespace/claimed-by-tenant dry-run failed (Forbidden): namespaces "claimed-by-tenant" is
forbidden: User "system:serviceaccount:tenant-a:tenant" cannot patch resource "namespaces"
```

The error now names the tenant, because the controller is impersonating it. The audit log shows both identities:

```bash
jq -r 'select(.objectRef.resource=="namespaces") | select(.verb=="patch")
       | [.requestReceivedTimestamp[11:19], .user.username,
          (.impersonatedUser.username // "(none)"), .responseStatus.code] | @tsv' audit.log
```

```text
12:23:45	system:serviceaccount:flux-system:kustomize-controller	system:serviceaccount:tenant-a:tenant	403
```

So the tenant is in the log now, as `impersonatedUser`. But `user.username` still says the controller, so a rule keyed on `user` won't see the tenant. Know this before you deploy the fix and expect your alerts to start showing the tenant's name. In short, `--default-service-account` fixes **authorisation** fully, and **attribution** only halfway: the tenant's name is there, but in a field your rules have to look at on purpose.

**cert-manager: `disableAutoApproval`.** Turn the built-in approver off and keep everything else the same:

```bash
helm upgrade cert-manager jetstack/cert-manager -n cert-manager \
  --reuse-values --set disableAutoApproval=true
```

```text
$ kubectl -n tenant-a get certificate
NAME        READY   SECRET      AGE
leak-demo   False   leak-demo   28s

$ kubectl -n tenant-a get certificaterequest
NAME          APPROVED   DENIED   READY   ISSUER           REQUESTER                                         AGE
leak-demo-1                               lab-selfsigned   system:serviceaccount:cert-manager:cert-manager   28s

$ kubectl -n tenant-a get secret leak-demo
Error from server (NotFound): secrets "leak-demo" not found
```

The request gets created and just sits there unapproved. The `leak-demo` Secret is never written, and the audit log shows the controller creating the request and then stopping. **The cost:** with the built-in approver off, nothing gets approved until something else approves it. On a cluster with no approver-policy, `disableAutoApproval=true` stops all issuance, renewals included, and your certificates will expire. Pair it with an approver. Don't flip it on its own.

**Cleanup: delete the CR first.** With the `Certificate` still there, I deleted its Secret and the controller put it back within twenty seconds. Deleting the CR stopped that, but it did **not** delete the Secret the controller had already written, because cert-manager only sets an owner reference when `--enable-certificate-owner-ref` is on. So delete the CR first, then clean up by hand. With Flux it's not even your call: `spec.prune` decides, and the tenant is the one who writes it.

# But It's Documented

Someone senior will probably say: the vendor documented it, the platform team chose to install it, so it's a design decision. Fair. I still think it belongs in a review, for three reasons.

Whoever made the decision didn't have this picture. Nothing the Helm install prints says "this adds a path from every namespace `admin` to a cluster-admin ServiceAccount", and the person approving the install isn't reading the chart's ClusterRole labels.

The usual question doesn't find it. Ask "who has cluster-admin?" and you get a short, reassuring list, and the tenant isn't on it.

The workload controls don't cover it. Pod Security Admission and NetworkPolicy are about pods. They don't look at the *object* that tells a controller what to do.

So no, Flux and cert-manager are not wrong. But the only thing stopping this is one sentence in the docs, and docs don't block anything.

# Close

Look at the two logs again. In the Flux run, the tenant's name is on two lines, both legal writes to objects it was allowed to create, and the controller's name is on the line that made a Namespace. In the cert-manager run, the tenant shows up once and the controller three times. Nothing in the `user` field links them. You have to make that link yourself, by kind, by time, and by what's in the body.

What I'd tell myself at the start:

1. Ask what the controller does, and as whom. The verb alone never tells you the whole story.
2. A fix can change who is allowed without changing who gets blamed. `--default-service-account` stopped the write, but the log's `user` field still named the controller.
3. Deleting the object only starts the cleanup.

The question this post skips (where the tenant's permission to create a `Kustomization` came from, and which other charts hand out the same kind of path) is the next post in this series.
