# Agent Workflows

This portfolio demonstrates how structured context, automated research, and human review can support PMM work.

## Competitor intelligence workflow

### Live today

1. Google News RSS feeds provide competitor-related news for discovery.
2. A scheduled GitHub Actions workflow collects feed items and updates the repository’s news data.
3. The GitHub Pages site displays that data in an interactive tracker.
4. A person reviews the signals before treating them as validated competitive intelligence.

**Sources:** [Workflow file](https://github.com/fahadahmedshah96-sudo/turbohire-gtm-portfolio/tree/main/.github/workflows) · [News data](https://github.com/fahadahmedshah96-sudo/turbohire-gtm-portfolio/tree/main/data)

### Agent layer to build

A PMM research agent can use the Context Library to:

- Identify signals such as acquisitions, funding, partnerships, product launches, customer announcements, and market expansion.
- Summarize what the source says and link to it.
- Explain why the signal may matter to TurboHire, separating evidence from interpretation.
- Flag uncertain or outdated information for human review.

The agent analysis is a planned layer. The current workflow collects and displays news; it does not automatically produce validated AI analysis.

## Human review

A human should confirm the source, date, competitor, event type, and relevance before using a finding in messaging, sales enablement, or strategy.

## Shared context

Agents should refer to the [Context Library](https://github.com/fahadahmedshah96-sudo/turbohire-gtm-portfolio/tree/main/context) for positioning, product boundaries, audience guidance, voice rules, and claim verification.