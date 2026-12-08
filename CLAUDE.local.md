# Local Development Configuration

## Environment Variables

```bash
CLAUDE_FLOW_CONFIG=./claude-flow.config.json
CLAUDE_FLOW_LOG_LEVEL=info
CLAUDE_FLOW_MEMORY_BACKEND=hybrid
CLAUDE_FLOW_MEMORY_PATH=./data/memory
CLAUDE_FLOW_DB_PATH=./data/memory  # NEW: v3.10+ custom memory DB path (--path > CLAUDE_FLOW_DB_PATH > default)
CLAUDE_FLOW_MCP_PORT=3000
CLAUDE_FLOW_MCP_TRANSPORT=stdio
```

**Precedence**: CLI `--path` flag → `CLAUDE_FLOW_DB_PATH` env var → default root directory

## Plugin Registry Maintenance (IPFS/Pinata)

Registry CID stored in: `v3/@claude-flow/cli/src/plugins/store/discovery.ts`
Gateway: `https://gateway.pinata.cloud/ipfs/{CID}`

Steps to add a plugin:
1. Fetch current registry: `curl -s "https://gateway.pinata.cloud/ipfs/$(grep LIVE_REGISTRY_CID v3/@claude-flow/cli/src/plugins/store/discovery.ts | cut -d"'" -f2)" > /tmp/registry.json`
2. Add plugin entry to `plugins` array, increment `totalPlugins`, update category counts
3. Upload: `curl -X POST "https://api.pinata.cloud/pinning/pinJSONToIPFS" -H "Authorization: Bearer $PINATA_JWT" -H "Content-Type: application/json" -d @/tmp/registry.json`
4. Update `LIVE_REGISTRY_CID` in discovery.ts and the `demoPluginRegistry` fallback

Security: NEVER hardcode API keys. Source from .env at runtime. NEVER commit .env.

## Witness Manifest Verification (NEW: v3.10+)

Verify that installed dist matches audited footprint:
```bash
# Sign the current dist before merge
npx ruflo@latest sign --message "merge: PR-number — description"

# Verify after installation
npx ruflo@latest verify
# Expected: "Verification passed — dist matches audited footprint"
```

Every merge to main must include a witness manifest entry. Auto-committed by CI on merge.

## Team Gateway Checklist

Before-merge gates per [docs/TEAM-GATEWAY-CHECKLIST.md](https://github.com/ruvnet/ruflo/blob/main/docs/TEAM-GATEWAY-CHECKLIST.md):
- Lint: `npm run lint`
- Type-check: `npx tsc --noEmit`
- Unit tests: `npm test` (1999+ passing)
- Smoke tests: `node scripts/smoke-*.mjs`
- Witness manifest: `npx ruflo@latest verify`
- Semver bump: on API change

Security & coordination rules:
- Shared memory namespace: `collaboration` (design decisions, code paths, reviews)
- Dual-mode handoff: store design before switching platforms
- Gateway logging: use `CLAUDE_FLOW_LOG_LEVEL=debug` only before sharing logs
- Credentials: never write API keys to namespaces, only key names/IDs

## Doctor Health Checks

`npx claude-flow@v3alpha doctor` checks: Node 20+, npm 9+, git, config, daemon, memory DB, API keys, MCP servers, disk space, TypeScript.

## Hooks Quick Reference

```bash
npx claude-flow@v3alpha hooks pre-task --description "[task]"
npx claude-flow@v3alpha hooks post-task --task-id "[id]" --success true
npx claude-flow@v3alpha hooks session-start --session-id "[id]"
npx claude-flow@v3alpha hooks route --task "[task]"
npx claude-flow@v3alpha hooks worker list
```

## Security Fixes (v3.10+)

### Embedding Bounds-Checking (commit 6778628)
Memory decoding now validates:
- Minimum header length (< 16 bytes → null)
- Dimension validation (0 dims rejected, > 8192 capped)
- Buffer size validation (truncated payloads rejected)
- DoS protection: prevents multi-GB Float32Array allocation

### Environment Variable Precedence (ADR-125/130)
CI guard ensures all env vars have documented CLI-flag precedence. Scanned at build-time:
```bash
node scripts/audit-env-var-precedence.mjs
```
All existing audit guards are strict (no continue-on-error).

## Intelligence System (RuVector)

4-step pipeline: RETRIEVE (HNSW) → JUDGE (verdicts) → DISTILL (LoRA) → CONSOLIDATE (EWC++)

Components: SONA (<0.05ms), MoE (8 experts), HNSW (150x-12,500x), Flash Attention (2.49x-7.47x)
