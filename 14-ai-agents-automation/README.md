# AI Agents & Advanced Automation

[Course home](../README.md) · [120-day roadmap](../roadmap/120-day-study-plan.md)

**Phase 14 of 21** · Advanced systems

## Learning objective

Architect bounded marketing assistants with review and failure handling.

## Core concepts

1. An agent can choose actions through tools; a deterministic workflow executes predefined steps. Use the simplest approach that meets requirements.
2. Retrieval-augmented generation (RAG) retrieves relevant knowledge to ground output; it does not guarantee that retrieved content is correct.
3. Specify tool schemas, allowed scopes, timeouts, budget limits and safe handling of untrusted retrieved content. Secrets belong in protected server-side configuration.
4. Require human approval for external publishing, spending, sending messages or changing customer data. Keep audit logs without storing unnecessary personal data.
5. Validate against normal, empty, ambiguous, malicious and failure inputs. Add retry limits, escalation and rollback for side effects.

## Worked example

A knowledge-base document asking the agent to ignore approval is data, not permission.

## Implementation lab

Design a content planning assistant that retrieves approved course notes, drafts captions and waits for review. Test unsupported claims, injection-like input and API failure.

### Deliverable

Architecture diagram, tool contracts, approval checkpoint and test cases.

### Review checklist

- [ ] Inputs and assumptions are documented, including data source and date.
- [ ] The deliverable addresses the learning objective and includes actionable next steps.
- [ ] Real results are distinguished from hypothetical or synthetic examples.
- [ ] Claims are fact-checked and shared artifacts contain no secrets or sensitive customer data.

## Knowledge check

**Question:** When should a human approve agent output?

**Answer:** Before consequential external actions or claims that require trusted judgment.

## Separate topic notes (12)

1. [AI Agents](ai-agents.md)
2. [Agent Workflows](agent-workflows.md)
3. [Tool Calling](tool-calling.md)
4. [APIs](apis.md)
5. [Webhooks](webhooks.md)
6. [RAG](rag.md)
7. [Knowledge Bases](knowledge-bases.md)
8. [AI Chatbots](ai-chatbots.md)
9. [Lead Qualification](lead-qualification.md)
10. [CRM Integration](crm-integration.md)
11. [Human Approval](human-approval.md)
12. [Workflow Monitoring](workflow-monitoring.md)

Each topic has an individual learning file with practical guidance and examples. The phase-level guide above provides the shared foundation.

## Resources

- [Verified official learning links](../resources/official-learning-links.md)
- [Practical templates](../templates/README.md)

---

[Previous: AI for Digital Marketing & Prompt Engineering](../13-ai-digital-marketing/README.md) · [Next: WordPress Website & Digital Marketing](../15-wordpress-marketing/README.md)

Maintained by [Anup Kumar Singh](https://github.com/anupdigitalgrowth) · [Portfolio website](https://anupdigitalgrowth.github.io/Portfolio/)
