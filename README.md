# Oracle Scheduler (Rust)

A production-ready, P2P price update system:
- Oracle nodes fetch & sign prices on a schedule.
- Relay/client nodes verify & propagate via libp2p.

## Quickstart
- `rustup`, `cargo` required.
- `cargo run -p oracle-node`

## Monorepo layout (planned)
- `crates/` libs: models, network, signer, verifier, storage
- `services/` bins: oracle-node, relay-node, client-node

## License
MIT