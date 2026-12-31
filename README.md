[![Mehran Johargir · Fintech analytics and payment reliability](https://raw.githubusercontent.com/Mehranjo/mehranjo.github.io/main/banner.svg)](https://mehranjo.github.io/)

## Featured project · Payment Intelligence

Which payments need reconciliation first? I simulated one million attempts across four providers to separate settlement uncertainty, declines and missing traffic. [Explore the dashboard](https://mehranjo.github.io/payment-intelligence/) · [Read the code and analysis](https://github.com/Mehranjo/payment-intelligence)


[Portfolio](https://mehranjo.github.io/) · [Bank reliability demo](https://mehranjo.github.io/bank.html) · [API health demo](https://mehranjo.github.io/api.html)

# Mehran Johargir

**Fintech product management · Payment reliability · Data analytics**

I build tools to help payment teams decide when to investigate an incident, which errors to prioritize, and whether a change is safe to release.

## Can a payment API report zero errors during an outage?

In my [Bank Reliability Monitor](https://github.com/Mehranjo/bank-reliability-monitor) simulation, all 520 recorded payment requests for one provider succeed. But from 09:15 to 09:23, the logs go quiet. An error-rate alert alone would miss those eight minutes.

My first step would be to compare incoming traffic with log ingestion. That helps distinguish a service interruption from a reporting gap before escalating to the provider.

## More projects

| Product question | Project | Tools |
| --- | --- | --- |
| Which failures affect the most requests? | [Payment Error Analytics](https://github.com/Mehranjo/payment-error-analytics) | Python, SQL |
| How sensitive should latency alerts be? | [API Health Dashboard](https://github.com/Mehranjo/api-health-dashboard) | JavaScript, HTML |
| Can a retry create a second payment? | [Payment API Testing Tool](https://github.com/Mehranjo/payment-api-testing-tool) | Python, HTTP |
| How do overlapping exports affect monthly totals? | [Reporting Automation](https://github.com/Mehranjo/fintech-reporting-automation) | Python, CSV |

All five demos run locally with synthetic data. Each repository includes tests and a short guide.
