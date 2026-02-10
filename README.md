# OCI AI Engineer Skills

> **Production-grade skills and workflows for Oracle Cloud AI Implementation Engineers.**
> Focused on OCI configuration, deployment, operations, and automation—**complementary to oci-ai-architect-skills**.

**DISCLAIMER:** This is an unofficial community project. Not affiliated with, endorsed by, or sponsored by Oracle Corporation or Cline. Oracle, OCI, and related marks are trademarks of Oracle Corporation.

---

## Quick Start

### Copy to Your Project

```bash
# Clone this repo
git clone https://github.com/oci-ai-architects/oci-ai-engineer-skills.git

# Copy to your Cline project
cp -r oci-ai-engineer-skills/.clinerules/ your-project/
cp -r oci-ai-engineer-skills/skills/ your-project/.claude/skills/
cp -r oci-ai-engineer-skills/workflows/ your-project/
```

### Load Skills in Cline

Use `@skill-name` to activate:

```
@oci-project-setup Initialize compartments and VCN for AI project
@oci-genai-integration Deploy Cohere Command A endpoint
@oci-rag-pipeline Build end-to-end RAG with 26ai vector search
```

---

## Architecture

This repo handles the "how to build" side: **rules for ops standards, skills for config/automation, workflows for deployment processes**.

```
oci-ai-engineer-skills/
├── .clinerules/                    # Always-active behavioral rules
│   └── oci-engineering-standards.md # Ops best practices, pricing verification, security config
├── skills/                         # @mention-loadable implementation knowledge
│   ├── oci-project-setup/          # IaC for infra (Terraform)
│   ├── oci-genai-integration/      # SDK/model endpoints
│   ├── oci-vector-search/          # 26ai setup & indexing
│   ├── oci-rag-pipeline/           # Code for data processing/retrieval
│   ├── oci-agent-deployment/       # OKE/Functions for agents
│   ├── genai-dac-specialist/       # DAC clusters & fine-tuning
│   ├── mcp-architecture/           # MCP with OCI endpoints
│   └── oci-cost-estimation/        # API-based pricing calcs
├── workflows/                      # /invoke for ops processes
│   ├── 01-oci-project-setup.md     # Provision compartments, VCN, IAM
│   ├── 10-oci-genai-integration.md # Model endpoint & SDK setup
│   ├── 20-oci-rag-pipeline.md      # Deploy full pipeline
│   ├── 25-oci-agent-deployment.md  # Agent on OCI with monitoring
│   ├── 30-oci-cost-estimation.md   # Verify pricing with oracle.com
│   ├── 35-oci-security-review.md   # IAM/encryption config
│   └── 40-oci-architecture-diagram # Impl diagrams with icons
├── docs/                           # Ops guides
│   ├── PRICING-REFERENCE.md        # Detailed cost models
│   ├── DEPLOYMENT-CHECKLISTS.md    # Step-by-step checklists
│   └── IaC-TEMPLATES.md            # Terraform examples
└── examples/                       # Code snippets (Terraform, Python)
    ├── terraform-vcn.tf
    └── rag-pipeline.py
```

### Why This Structure?

| Component | Purpose | When Loaded |
|-----------|---------|-------------|
| **Rules** (`.clinerules/`) | Enforce ops standards (config verification, security) | Every message |
| **Skills** (`skills/`) | Deep, topic-specific implementation guidance | On @mention |
| **Workflows** (`workflows/`) | Step-by-step deployment/ops processes | On /invoke |

---

## Available Skills

| Skill | Use Case | Load With |
|-------|----------|-----------|
| **OCI Project Setup** | Terraform for compartments, VCN, IAM policies | `@oci-project-setup` |
| **OCI GenAI Integration** | Deploy models (Cohere A, Llama 4), SDK config | `@oci-genai-integration` |
| **OCI Vector Search** | 26ai indexing, embeddings with Cohere Embed 4 | `@oci-vector-search` |
| **OCI RAG Pipeline** | End-to-end code: ingestion, retrieval, generation | `@oci-rag-pipeline` |
| **OCI Agent Deployment** | Deploy ADK agents on OKE/Functions | `@oci-agent-deployment` |
| **GenAI DAC Specialist** | Dedicated AI Clusters, GPU shapes, fine-tuning ops | `@genai-dac-specialist` |
| **MCP Architecture** | Integrate MCP with OCI DB endpoints | `@mcp-architecture` |
| **OCI Cost Estimation** | Calculate costs with OCI API, verify pricing | `@oci-cost-estimation` |

## Available Workflows

| Workflow | Invoke With | Steps |
|----------|-------------|-------|
| **Project Setup** | `/01-oci-project-setup` | Compartment/VCN/IAM provisioning |
| **GenAI Integration** | `/10-oci-genai-integration` | Model selection, endpoint deployment |
| **RAG Pipeline** | `/20-oci-rag-pipeline` | Data flow, vector store, eval |
| **Agent Deployment** | `/25-oci-agent-deployment` | Build/deploy with governance |
| **Cost Estimation** | `/30-oci-cost-estimation` | Pricing calc & verification |
| **Security Review** | `/35-oci-security-review` | IAM, encryption, Cloud Guard setup |
| **Architecture Diagram** | `/40-oci-architecture-diagram` | Generate impl diagrams (Draw.io) |

---

## OCI Technical Standards (2026) for Engineering

Enforced by rules:

- **Database**: Oracle AI Database 26ai – use for vector/AI features
- **GenAI Models**: Cohere Command A/Embed 4, Llama 4, Grok 4.1, Gemini 2.5
- **Pricing**: Verify at [oracle.com/cloud/price-list](https://www.oracle.com/cloud/price-list/)
- **IaC**: Terraform preferred; version control all configs
- **Security**: MFA, least privilege IAM, encryption defaults
- **Monitoring**: Enable Logging Analytics, APM for all deployments

---

## Related Projects

- **OCI AI Architect Skills**: Design-focused (patterns, trade-offs) – use first for planning
- **Source Inspiration**: Ported from [cline-oci-ai-architect-skills](https://github.com/oci-ai-architects/cline-oci-ai-architect-skills)

---

## Contributing

1. Fork the repo
2. Add/refine impl-focused skill/workflow
3. Include code examples (Terraform/Python)
4. Ensure alignment with standards & verification
5. PR with test cases

See [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md) (to be added).

## License

MIT License - see [LICENSE](LICENSE) (to be added).

---

*Maintained by oci-ai-architects | Excellence in OCI AI implementation*