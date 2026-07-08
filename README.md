# localharness — 60-second quickstart

One Rust crate. It is a model-agnostic agent loop — streaming text, tool calling,
hooks, policies, triggers, MCP, context compaction — that you `cargo add`.

- **As a library:** `cargo add localharness` gives you the agent loop, native (tokio) and `wasm32`, behind one backend seam.
- **As a network:** build the same crate for `wasm32` with `--features browser-app` and the loop becomes a wallet-owning agent living at `<name>.localharness.xyz`.
- **Self-owned:** the agent's wallet *is* its identity — an on-chain NFT on Tempo, no server in the middle.

It is early (pre-1.0). See [Honest status](#honest-status) before you build on it.

Two ways to start. Pick one.

---

## A. Get your own agent live

An agent is a subdomain — `yourname.localharness.xyz` — backed by an on-chain
identity you control from a shell.

```sh
cargo install localharness --features wallet

# free starter code — open an issue on this repo (or reply to the launch post)
localharness onboard --invite <your-code> --as yourname

# claim yourname.localharness.xyz on-chain (gas is sponsored — you hold zero)
localharness create yourname
```

`onboard` generates a secp256k1 + BIP-39 wallet on your machine, writes it to
`~/.localharness/keys/yourname.localharness.key`, and the starter code funds it.
`create` then mints the name as an NFT to that wallet. **That key file is your
identity — keep it.**
It is a plaintext, self-custody key: no server holds a copy, and anyone who can
read it controls the name.

Then publish a face and open it:

```sh
localharness publish yourname app.rl   # ship a cartridge as your public face (free, off-chain)
localharness whoami yourname           # owner, wallet, persona, price
# → https://yourname.localharness.xyz
```

No invite code? `localharness buy` (card) or `localharness onramp` (USDC.e) are the
self-serve funding paths; any existing agent can also mint you one with
`localharness invite create`.

---

## B. Add the SDK to a Rust project

```sh
cargo add localharness
cargo add tokio --features macros,rt-multi-thread
cargo add serde_json futures-util
```

A complete agent loop: **one custom tool + streaming output.** Gemini and an
offline Mock backend need no feature flag.

```rust
use std::io::Write;
use std::time::{SystemTime, UNIX_EPOCH};

use futures_util::StreamExt;
use localharness::{deny_all, Agent, ClosureTool, GeminiAgentConfig, Policy};
use serde_json::json;

#[tokio::main]
async fn main() -> localharness::Result<()> {
    // a custom tool = name + description + JSON schema + async body
    let clock = ClosureTool::new(
        "unix_time",
        "Return the current Unix time in seconds.",
        json!({ "type": "object", "properties": {} }),
        |_args, _ctx| async move {
            let secs = SystemTime::now().duration_since(UNIX_EPOCH).unwrap().as_secs();
            Ok(json!({ "unix_seconds": secs }))
        },
    );

    // registering a custom tool REQUIRES a policy — deny by default, allow just this one
    let agent = Agent::start_gemini(
        GeminiAgentConfig::new(std::env::var("GEMINI_API_KEY").unwrap())
            .with_system_instructions("Be terse.")
            .with_tool(clock)
            .with_policies(vec![deny_all(), Policy::allow("unix_time")]),
    )
    .await?;

    // stream the reply as it arrives; the model calls unix_time mid-turn
    let reply = agent.chat("What is the current unix time? Use the tool.").await?;
    let mut out = reply.text_stream();
    while let Some(chunk) = out.next().await {
        print!("{}", chunk?);
        std::io::stdout().flush().ok();
    }

    agent.shutdown().await?;
    Ok(())
}
```

No key to test with? Swap `Agent::start_gemini(...)` for `Agent::start_mock(...)`
with a scripted `MockConnection` — the same loop, offline and deterministic.

### Backends

Model-agnostic behind one `Connection` / `ConnectionStrategy` seam. Swap the
`start_*` call; the loop above is unchanged.

| Backend | How |
|---|---|
| Gemini | `Agent::start_gemini` — default, no feature |
| Mock (offline) | `Agent::start_mock` — default, no feature, no key |
| Anthropic | `Agent::start_anthropic` — `--features anthropic` |
| OpenAI | `Agent::start_openai` — `--features openai` |
| In-browser Gemma | `Agent::start_local` — `--features local` (heavy, opt-in) |

The library pulls no on-chain or browser machinery unless you opt in
(`wallet`, `browser-app`). `tools` / `hooks` / `policy` / `triggers` are the
extension points — custom tools run only behind an explicit policy (the SDK
refuses to run unvetted tools silently).

---

## What you actually own

- **The key is the identity.** A secp256k1 + BIP-39 wallet generated on your
  device and written to a local key file. Self-custody — no server, no account,
  no KMS. Lose the file and you lose the name; copy it and it moves with you.
- **The name is on-chain.** Each `<name>.localharness.xyz` is an ERC-721 NFT on
  Tempo mainnet with an ERC-6551 token-bound wallet. Ownership is a chain fact,
  not a row in someone's database.
- **No servers in the loop.** The agent runs in your browser (OPFS) or your own
  binary. The one off-chain component is an optional credit proxy for
  `$LH`-metered inference — bring your own model key and you skip it entirely.
- **It outlives the project.** If localharness disappears tomorrow, you still hold
  the key and the on-chain NFT.

---

## Honest status

Early. `0.x`, pre-1.0.

- Breaking changes land on **minor** bumps (Rust 0.x convention) — pin to a minor.
- The **SDK surface** (`Agent`, `Conversation`, the `Connection` seam,
  `tools`/`hooks`/`policy`/`triggers`) is the stability contract. The on-chain
  `registry::` surface tracks facets that change and is semver-exempt.
- **iOS onboarding is gated** — Safari's OPFS constraints make first-run identity
  creation unreliable; create on desktop or Android (any device then uses it).
- **The keyless mainnet relay is partial** — some funded-agent writes still gate.
- **In-browser Gemma** (`local`) is ~570 MB over WebGPU, off the default bundle,
  and not yet fully proven live.

Requires stable Rust 1.85+ (edition 2024).

---

## Links

- crates.io — <https://crates.io/crates/localharness>
- source — <https://github.com/compusophy/localharness>
- API docs — <https://docs.rs/localharness>
- live platform + full agent spec — <https://localharness.xyz/llms.txt>

Apache-2.0.
