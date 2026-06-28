# Next steps

Falco covers runtime detection. It's one layer of a defense-in-depth setup. Consider adding:

| Layer | Tool | What it adds |
|---|---|---|
| Image/IaC scanning (pre-deploy) | [Trivy](https://github.com/aquasecurity/trivy) | Catches known CVEs and misconfigurations before anything ships |
| Policy enforcement (admission) | [OPA/Gatekeeper](https://github.com/open-policy-agent/gatekeeper) or [Kyverno](https://github.com/kyverno/kyverno) | Blocks non-compliant resources (e.g. containers running as root) at deploy time |
| CIS benchmark auditing | [kube-bench](https://github.com/aquasecurity/kube-bench) | Verifies cluster components are configured per CIS standards |
| Unified posture/compliance | [Kubescape](https://github.com/kubescape/kubescape) | One tool covering CIS, NSA hardening guidance, and risk scoring |

A reasonable order to adopt them in:
1. **Trivy** in CI — cheapest to add, catches the most common issues before deploy.
2. **Falco** (this repo) — runtime visibility into what's actually happening.
3. **OPA/Gatekeeper or Kyverno** — once you know what "good" looks like, start enforcing it.
4. **kube-bench / Kubescape** — periodic compliance checks, good for audits.

None of these tools replace each other — each one covers a different point in the lifecycle (build → deploy → runtime).
