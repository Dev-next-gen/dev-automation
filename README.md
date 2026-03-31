# dev-automation

> AI-powered developer automation tools. From code review to offensive security automation.

## Tools

### KaliAgentAI-compatible Automation

Automated security testing workflows integrated with AI analysis:

```bash
# Automated recon + vulnerability assessment
./tools/sec-scan.sh --target example.com --depth full --ai-analysis

# AI-assisted code review
./tools/code-review.py --path ./src --model qwen2.5:14b --focus security

# Dependency audit with AI triage
./tools/dep-audit.py --package package.json --severity high
```

### py-supervise Integration

Process supervision with AI anomaly detection:

```python
from dev_automation import Supervisor

supervisor = Supervisor(
    processes=["llm-server", "api-gateway", "worker"],
    ai_monitoring=True,        # LLM-based anomaly detection
    auto_restart=True,
    alert_threshold=0.8,
)
supervisor.start()
```

### Deployment Pipeline

```yaml
# .automation/pipeline.yml
stages:
  - name: ai-code-review
    run: python tools/code-review.py --fail-on HIGH

  - name: security-scan
    run: nuclei -t cves/ -l targets.txt

  - name: deploy
    run: ./scripts/deploy.sh
    condition: all_passed
```

## Directory Structure

```
dev-automation/
├── tools/
│   ├── sec-scan.sh
│   ├── code-review.py
│   ├── dep-audit.py
│   └── deploy-helper.sh
├── workflows/
│   ├── security-audit.yml
│   ├── code-review.yml
│   └── deployment.yml
├── integrations/
│   ├── github-actions/
│   ├── gitlab-ci/
│   └── jenkins/
└── examples/
```

## License

MIT — Léo Camus / [NextGen Labs](https://nextgen-labs.net)
