# Scaffold: Blender repo consolidation

**Status:** scaffold, not implemented. Written for a later agent session.
**Scope:** four repos currently share responsibility for "Claude drives Blender."
This decides which one owns what, and what gets archived.

## Inventory

| Repo | Visibility | Last push | Contents | Role today |
|---|---|---|---|---|
| `blender-mcp-mac-setup` | public | 2026-04-19 | `README.md`, `bootstrap_blender_mcp.py`, CI workflow | Host setup guide. Downloads upstream `addon.py` at a pinned SHA (`7636d13b`), installs it, enables it, starts the server on :9876 |
| `mcp-apple-blender` | public | 2026-03-02 | Vendored `addon.py` (1854 lines), `src/blender_mcp/server.py` (945 lines), `apple-notes/server.py` (509 lines), assets | Packaged fork of upstream BlenderMCP, plus an unrelated Apple Notes MCP server |
| `voice-to-blender` (this repo) | private | 2026-09-05 | `README.md`, vendored `addon.py` (2636 lines). One commit. | Declared scope: voice frontend, workflow runner, eval harness. Status line still reads "Planning" |
| `pizza-oven-cad` | private | 2026-09-05 | `.mcp.json`, `generate.py`, `agent.py`, Makefile | Consumer. Works. Not part of the consolidation, but constrains it |

`dreamvan/shared/tools/cad/` is a second consumer, driving Blender headless via
`subprocess` with no MCP involved at all.

## The actual problem

Three repos, three different and incompatible answers to "where does `addon.py` come
from."

1. `blender-mcp-mac-setup` curls it from upstream at a pinned commit SHA. Never
   vendored, always reproducible, easy to bump.
2. `mcp-apple-blender` vendors a copy, 1854 lines, from around March.
3. `voice-to-blender` vendors a different copy, 2636 lines, from September.

The two vendored copies have genuinely diverged, not just drifted in whitespace. The
September copy in this repo carries two fixes the March copy does not:

- A Poly Haven `User-Agent` request header, which that API now requires.
- `RODIN_FREE_TRIAL_KEY` read from the `BLENDER_MCP_RODIN_KEY` environment variable
  instead of being hardcoded.

So the newest, most correct addon lives in the private repo with one commit and a
README that says "Planning," while the public repos ship older code.

### Security item, worth handling first

`mcp-apple-blender` is **public** and `addon.py:29` still hardcodes
`RODIN_FREE_TRIAL_KEY` as a literal string. It is referenced again at lines 1122 and
1725.

Mitigating context: it is upstream BlenderMCP's shared free-trial key, not a personal
credential, and it is public upstream too. It is still a live API key sitting in a
repo under your name, and the fix already exists in this repo's copy (commit
`29d4917`, "Remove hardcoded upstream Rodin trial key; read from env").

Handle it as part of step 1 below, not as a separate emergency. If the repo gets
archived, the key stays visible in history either way, so archiving is not a fix.
Purging history is optional and probably not worth it for an upstream-public key,
but make that call deliberately rather than by omission.

Also present in `mcp-apple-blender`: a committed `.DS_Store`.

## Proposed end state

```
blender-mcp-mac-setup     canonical. Host setup + addon provenance. Public.
                          The one place that answers "how do I get Blender talking
                          to Claude on this Mac."

voice-to-blender          workflow layer. Voice frontend, runner, eval harness,
                          test scenes. Depends on the setup repo. Vendors nothing.

mcp-apple-blender         archived, after extracting anything worth keeping.

apple-notes-mcp           optional new repo, if the Apple Notes server is worth
                          keeping. It has nothing to do with Blender and is the
                          clearest case of two unrelated things sharing a repo
                          because they were built the same week.
```

Rationale for `blender-mcp-mac-setup` as the survivor: it is the only one with CI, the
only one that pins its upstream dependency by SHA instead of copying it, and the only
one whose README has been through a real editing pass. It is already shaped like a
thing other repos depend on.

## Migration steps

Ordered. Each is independently landable and leaves every consumer working.

**Step 1: settle addon provenance.**
Decide between two models and apply it everywhere:
- *(a) Pinned upstream, no vendoring.* Bump `ADDON_SHA` in `blender-mcp-mac-setup` to
  a current upstream commit. Delete both vendored copies. Simplest, but you lose the
  two local fixes unless upstream has them.
- *(b) Maintained fork.* One vendored copy, in `blender-mcp-mac-setup`, seeded from
  this repo's 2636-line version because it is newest and carries the fixes. Document
  the delta from upstream in a `FORK_NOTES.md` so the next bump is not archaeology.

Check upstream first: if `ahujasid/blender-mcp` already has the User-Agent header and
env-var key, choose (a) and this whole step collapses to a SHA bump. If it does not,
choose (b), and consider sending the fixes upstream so you can go back to (a) later.

*Done when:* exactly one `addon.py` exists across all repos, and the Rodin key is not
a literal in any of them.

**Step 2: split or drop Apple Notes.**
`apple-notes/server.py` is 509 lines and shares nothing with the Blender half except a
`pyproject.toml` neighbor. Either move it to its own repo or delete it if unused.
Decide by whether it is actually wired into a Claude Desktop config today.

**Step 3: archive `mcp-apple-blender`.**
Once steps 1 and 2 are done, nothing depends on it. Note in its README where the
contents went, then archive on GitHub (read-only, keeps links alive) rather than
deleting. Check first whether the assets (`assets/hammer-icon.png`,
`assets/addon-instructions.png`) are referenced from anywhere still live.

**Step 4: give this repo a real scope.**
The README says "Status: Planning. Run `/ultraplan` from this directory to start." and
that is still true, but the plan should now start from a stronger position, because
two working Blender pipelines already exist to learn from:
- `pizza-oven-cad`: parametric `bpy` in a Makefile, headless, `agent.py` spec gate.
- `dreamvan/shared/tools/cad`: STL to Cycles render, three-point rig, ortho views.

Neither uses MCP for its main path. Both shell out to Blender directly. That is worth
sitting with before building a voice frontend on top of MCP: the MCP server is good
for *interactive* iteration in a live viewport, and scripts are better for
*reproducible* output. Voice probably wants the first, but the eval harness in this
repo's declared scope wants the second.

Also fix the README's sibling path assumption (`../blender-mcp-mac-setup`), which
only resolves if both repos are cloned next to each other.

**Step 5: point the consumers at the canonical setup.**
`pizza-oven-cad/.mcp.json` runs `uvx blender-mcp`, which pulls the **upstream PyPI
package**, not your fork. Worth noticing: your own project does not use your own
fork. If step 1 lands on (a), that is already correct and nothing changes. If it
lands on (b), `.mcp.json` needs to point at the fork, or the fork needs publishing.

## What not to do

- Do not merge `dreamvan/shared/tools/cad` or `pizza-oven-cad` into any of this. They
  are consumers with their own domains, and they work. The point of consolidation is
  to give them one stable thing to depend on, not to absorb them.
- Do not build a fourth Blender repo. If a new capability is needed, it goes in the
  workflow repo or the setup repo.
- Do not vendor `addon.py` a third time.

## Acceptance criteria

- One `addon.py` across all repos, provenance documented, no hardcoded credential.
- `mcp-apple-blender` archived with a pointer to its successors.
- A fresh Mac can go from nothing to a working Claude-plus-Blender setup by following
  exactly one README.
- `pizza-oven-cad` still builds with `make`, and `dv-cad render` still works, with no
  changes to either.
