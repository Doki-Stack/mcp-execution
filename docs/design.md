# mcp-execution — High-Level Design

## Overview

The Execution MCP is a Rust service that runs Terraform and Ansible. It is the only service in the platform that has the ability to modify cloud infrastructure. Security is paramount — credentials never leave Vault except as runtime environment variables, all output is redacted, and every operation is audited.

## Architecture

```
mcp-execution/
├── src/
│   ├── main.rs
│   ├── routes/
│   │   ├── mod.rs
│   │   ├── plan.rs            # terraform plan
│   │   ├── apply.rs           # terraform apply
│   │   ├── ansible.rs         # ansible-playbook
│   │   └── state.rs           # get-state
│   ├── services/
│   │   ├── mod.rs
│   │   ├── terraform.rs       # Process spawning, output parsing
│   │   ├── ansible.rs         # Playbook execution
│   │   ├── vault.rs           # Credential fetching from Vault
│   │   ├── state.rs           # State snapshot management
│   │   └── redactor.rs        # Secret redaction from output
│   ├── models/
│   │   └── execution.rs
│   └── config.rs
├── Cargo.toml
├── Cargo.lock
├── Dockerfile
└── openapi.yaml
```

## Execution Flow (terraform plan)

```
Agent request → terraform-plan tool
  → Acquire advisory lock (PostgreSQL)
  → Fetch credentials from Vault
  → Write Terraform files to temp directory
  → Spawn `terraform init` (tokio::process)
  → Spawn `terraform plan -out=plan.tfplan`
  → Capture stdout/stderr, redact secrets
  → Store plan artifact in MinIO
  → Release advisory lock
  → Return plan output to agent
```

## Security Model

| Layer | Protection |
|-------|-----------|
| Credentials | Vault only — never in env vars, config files, logs, or LLM prompts |
| Output | Regex redaction of AWS keys, tokens, passwords, connection strings |
| State | Snapshots in MinIO before every apply; advisory locks prevent races |
| Audit | Every plan/apply logged with org_id, user_id, timestamp, outcome |

## Dependencies

| Dependency | Type |
|-----------|------|
| `shared-rust` | Rust crate |
| `db-schemas` | SQL migrations |
| Vault | Credential storage (runtime) |
| MinIO | State snapshots (runtime) |
| PostgreSQL | State locking, audit logs (runtime) |
