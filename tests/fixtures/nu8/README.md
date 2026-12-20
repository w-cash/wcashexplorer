# Stored Mainnet AuxPoW fixtures

These unchanged public blocks were captured on 20 December 2026 with bounded,
read-only `getblockhash` and `getblock` calls to a configured Wcash Mainnet node.
The frozen genesis and every requested canonical hash were checked before and
after capture. Each JSON records that provenance, the exact serialized block,
its SHA-256, and the header fields consumed by the explorer verifier.

Height 91,921 preserves the final pre-NU8 Mainnet proof. Heights 91,922 and
91,927 exercise actual NU8 parent proofs at their real child heights. No work
was generated or submitted to create these fixtures. Tests verify the stored
proofs with the established verifier; they do not run a solver.

The node observation does not establish source independence or parent-chain
canonicality. Tests stub only the private exact-witness RPC response, assert
its exact hash and proof arguments, and retain `not_configured` parent evidence.
Child header times can predate discovery and are not mining arrival timestamps.

Raw bytes are independently checked against these fixed SHA-256 values:

- `mainnet-91921.json`: raw block SHA-256 `afaf1ed10f31aa02e522c88a1eb889add8284b14e632b31c9b7c01fe91461624`; canonical block `024d6377cbd4ab38105c21eb5ed2211496df2b6e5e72863f21fcf5ecfe0958dc`.
- `mainnet-91922.json`: raw block SHA-256 `60d97f10bd320521326753e138c5c372191f6a033d55cfeb565e3c5532d04d7b`; canonical block `084d8e3d8233aeecfc55a18a6e24ce562c8853b3b39d768c7dc0c1bfde701c48`.
- `mainnet-91927.json`: raw block SHA-256 `b8ebc6895385eecbe0b3018e91c35c4430618852b28df52ba1b82b714d9b6786`; canonical block `a0cc25abea862ea57e0fe4ab3723e6ac2f287973a2e460a8a10ab4bc4d3cf842`.
