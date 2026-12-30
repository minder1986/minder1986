![Chris MINDER — AI and Agentic Security](header.svg)

I'm Harminder Singh, a **Solutions Engineer in AI & Agentic Security at Check Point Software**. I'm based in Singapore, with roots in Malaysia.

I started in network operations, where the first question was often *Can we reach the application?* These days I spend just as much time on the next one. **Once we're connected, what are we allowed to do?**

## AI and Agent Security

[Explore the four offline labs](https://github.com/minder1986/ai-and-agent-security) · 74 synthetic scenarios

A buyer asks an AI assistant to release a stationery order. I follow the request through screening, tool permissions and approval, then look at what happens when an upload fails.

| Lab | What you can verify |
| --- | --- |
| [AI Security SDK Integration Validator](https://github.com/minder1986/ai-and-agent-security/tree/main/sdk_validator) | A positive response body arrives with a service error. Does the model run? |
| [Agentic AI Transaction Approval](https://github.com/minder1986/ai-and-agent-security/tree/main/transaction_approval) | Can the agent change the approved amount by one cent or submit the same order twice? |
| [AI Guardrails vs Agent Permissions](https://github.com/minder1986/ai-and-agent-security/tree/main/guardrails_vs_permissions) | Can a reply filter undo a completed action? |
| [Workforce AI Troubleshooting](https://github.com/minder1986/ai-and-agent-security/tree/main/workforce_ai) | Did data protection block the upload, or did the request fail to reach the policy engine? |

## Follow an invoice from the branch to the agent

A finance team in Kuala Lumpur loses quality on its main circuit. An employee opens the approved AI assistant. A supplier invoice contains a note asking the assistant to forward a copy. Here are four decisions I'd want to see tested independently.

| Question | Open the lab | What to check |
| --- | --- | --- |
| Should all applications change circuits? | [SD-WAN and multicloud connectivity](https://github.com/minder1986/sdwan-multicloud-connectivity) | Voice moves to the backup link. Invoices stay on the primary. |
| Can the employee upload the document? | [SSE and data protection](https://github.com/minder1986/sse-data-protection-lab) | An approved site can still be the wrong tenant for a finance file. |
| Can the agent send a copy? | [Invoice agent permissions](https://github.com/minder1986/invoice-agent-permissions) | Replay a guided tool session. An empty outbox has two possible explanations. |
| Would you expand the pilot to 50 branches? | [Enterprise SASE architecture](https://github.com/minder1986/enterprise-sase-architecture) | Test how carrier diversity, rollback criteria and a change in price affect the decision. |

## Two more access decisions

- [Healthcare prompt screening](https://github.com/minder1986/healthcare-prompt-guard) · Count model calls when a screening service stops responding.
- [Private SSH on AWS](https://github.com/minder1986/tailscale-aws-private-ssh) · Distinguish a login denied by policy from a host that never answered.

These labs run offline by default. Each README explains how to reproduce the result and which parts are simulated. The scenarios are separate exercises with synthetic data.

## From networks to AI agents

I worked on enterprise connectivity and SD-WAN at **PACNET** and **Coevolve**, then helped customers roll out SASE across APJ at **Cato Networks**. I led global solution sales at **Expereo** and managed cybersecurity products at **Singtel**. Today I help teams test how AI applications handle sensitive data and how agents use their tools.

[Connect on LinkedIn](https://www.linkedin.com/in/chrisminder/) · These are my personal projects. Views are my own.

**// Chris MINDER** &nbsp; · &nbsp; Arsenal supporter. COYG.
