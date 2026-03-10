# mcp-execution

Execution MCP server for the Doki Stack platform. The "hands" of the AI — runs Terraform and Ansible with state management, Vault integration, and mandatory plan-apply separation.

## Purpose

The Execution MCP is responsible for actually running infrastructure changes. It enforces a strict plan-apply separation: `terraform plan` is always a separate step from `terraform apply`. State is snapshotted before every apply. Cloud credentials are fetched from Vault at runtime and never appear in logs or LLM prompts.

## Technology Stack

| Component | Technology |
|-----------|-----------|
| Language | Rust (2021 edition) |
| Web Framework | axum 0.7 |
| Async Runtime | tokio |
| Process Management | tokio::process |
| Database | sqlx (PostgreSQL — state locking via advisory locks) |
| Object Storage | aws-sdk-s3 (MinIO — state snapshots) |
| Secrets | reqwest (Vault HTTP API) |
| Shared Crate | doki-shared (shared-rust) |

## MCP Tools

| Tool | Description |
|------|-------------|
| `terraform-plan` | Run `terraform plan` and return the plan output |
| `terraform-apply` | Run `terraform apply` on an approved plan |
| `ansible-run` | Execute an Ansible playbook |
| `get-state` | Retrieve current Terraform state metadata |

## Key Behaviors

- **Plan-apply separation**: `terraform plan` and `terraform apply` are independent operations
- **State snapshots**: MinIO versioned bucket stores state before every apply
- **Vault integration**: Cloud credentials fetched at runtime, injected as environment variables
- **Advisory locks**: PostgreSQL advisory locks prevent concurrent state modifications
- **Secret redaction**: Regex-based redaction removes secrets from all stdout/stderr output
- **Audit logging**: Every operation logged with org_id, user_id, action, timestamp

## Implementation Phase

**Phase 1** (Weeks 9-12) — Built after shared-rust and db-schemas are stable.

## License

Apache License 2.0 — see [LICENSE](LICENSE)
