# Forwarding Falco alerts

By default, Falco just logs alerts to stdout. To actually get notified, pair it with [Falcosidekick](https://github.com/falcosecurity/falcosidekick), which forwards alerts to 80+ destinations (Slack, Teams, email, webhooks, SIEMs, etc.).

## Install Falcosidekick alongside Falco

```bash
helm upgrade falco falcosecurity/falco \
  --namespace falco \
  --set falcosidekick.enabled=true \
  --set falcosidekick.config.slack.webhookurl="https://hooks.slack.com/services/XXX/YYY/ZZZ"
```

## Other common destinations

| Destination | Helm value |
|---|---|
| Slack | `falcosidekick.config.slack.webhookurl` |
| Microsoft Teams | `falcosidekick.config.teams.webhookurl` |
| Generic webhook | `falcosidekick.config.webhook.address` |
| PagerDuty | `falcosidekick.config.pagerduty.routingkey` |

Full list of supported outputs: https://github.com/falcosecurity/falcosidekick#outputs

## Tuning noise

Runtime tools are noisy by default. Once alerts are flowing:
1. Start with `WARNING` and `CRITICAL` priority alerts only — silence `NOTICE` and below until you've tuned things.
2. Exclude your own normal operational behavior (e.g. CI runners that legitimately shell into pods) by adding `and not k8s.ns.name="ci"`-style exceptions to the relevant rules.
3. Revisit rule thresholds after a week of real traffic, not before — false positive rates are highest before you've seen what normal looks like.
