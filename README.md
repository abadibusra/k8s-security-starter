# k8s-security-starter

A minimal, working starter project for runtime security monitoring on Kubernetes using [Falco](https://falco.org/) — the CNCF-graduated runtime threat detection engine.

This repo gives you:
- A working Falco install via Helm
- Custom detection rules tailored to common attack patterns (shell-in-container, sensitive file reads, privilege escalation, suspicious network activity)
- A test workload you can deploy to safely trigger alerts and confirm everything works
- Notes on wiring alerts to Slack/webhooks via Falcosidekick

## Why Falco

Falco watches kernel-level system calls in real time (via eBPF) and flags suspicious behavior as it happens — things static scanners can't catch because they only see your YAML, not what's actually running. It's a good complement to (not a replacement for) image scanning (Trivy) and admission control (OPA/Gatekeeper, Kyverno).

## Prerequisites

- A Kubernetes cluster (kind, minikube, EKS/GKE/AKS, etc.) you have admin access to
- `kubectl` configured against that cluster
- `helm` v3+
- Linux kernel with eBPF support (default on most modern distros; if running kind/minikube on Linux this works out of the box)

## Quick start

```bash
# 1. Add the Falco Helm repo
helm repo add falcosecurity https://falcosecurity.github.io/charts
helm repo update

# 2. Install Falco with the custom rules from this repo
helm install falco falcosecurity/falco \
  --namespace falco --create-namespace \
  --set driver.kind=ebpf \
  --set-file customRules."custom-rules\.yaml"=falco-rules/custom-rules.yaml

# 3. Watch the logs
kubectl logs -n falco -l app.kubernetes.io/name=falco -f
```

## Triggering a test alert

Deploy the included test pod and shell into it — this should immediately trigger a Falco alert ("Terminal shell in container"):

```bash
kubectl apply -f test-workload/suspicious-pod.yaml
kubectl exec -it test-shell -- /bin/sh
```

Check the Falco logs in another terminal — you should see the alert fire within a second or two.

## What's included

| Path | Purpose |
|---|---|
| `falco-rules/custom-rules.yaml` | Custom detection rules beyond Falco's defaults |
| `test-workload/suspicious-pod.yaml` | A harmless pod for safely testing alerts |
| `docs/alerting.md` | How to forward alerts to Slack/webhooks via Falcosidekick |
| `docs/next-steps.md` | Suggested tools to layer on next (Trivy, OPA/Gatekeeper, Kubescape) |

## Customizing

- Edit `falco-rules/custom-rules.yaml` to add rules specific to your workloads (e.g. flag any process that isn't your app binary running in a given namespace).
- Falco's full default rule set lives in the chart itself; this repo only adds to it, it doesn't replace it.

## License

MIT — use freely, adapt to your environment.
