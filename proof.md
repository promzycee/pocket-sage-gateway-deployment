# Proof: SAGE Gateway Deployment on Beta TestNet

Deployment date: 14 December 2026. All times UTC. Network: Pocket Beta TestNet, chain ID `pocket-lego-testnet`. Service: `pnf-anvil`. Software: SAGE v0.1.0 release binary, checksum verified against the release checksums file. pocketd 0.1.37.

Preapproval: Bruce Yin approved Beta TestNet scope on 14 December 2026, condition at least one successful real relay in the final submission. This proof records 11 successful relays.

## On chain state

Gateway:

* Address: `pokt1avyjwcu5m59ww0l4qhw9xwyvwyg87ds30lnfgq`
* Stake: 5000000000upokt, which is 5,000 test POKT, the live Beta gateway minimum at deployment time
* `unstake_session_end_height: "0"`, active and not unbonding
* Balance after staking and fees: 94999990000upokt
* Stake transaction: `E68E8D7038AD388EDDDD177668B7682794888720BBC5CC3F4BFE5932634D47E7`, height 905802, code 0
* Faucet funding transaction: `E1C30C8FE592A4AD402439DC27D6F7639E6396533652EC479209F0F576D6BD3F`, height 905800, 100,000 test POKT

Application:

* Address: `pokt18cr6u6aw5cyce6fhkvlmpsqmsrl5rk9mt0hxrh`
* Stake: 1100000000upokt, which is 1,100 test POKT, above the 1,000 test POKT Beta application minimum
* Service: `pnf-anvil`, which had 41 staked suppliers on Beta at deployment time
* Delegatee gateways include `pokt1avyjwcu5m59ww0l4qhw9xwyvwyg87ds30lnfgq`, the gateway above
* Balance after staking and fees: 98899970000upokt
* Stake transaction: `3D1C7EFA8434E718ACEB1327460D95227C6ED336C3F7EA3980E7BF1E2F0F4AE9`, height 905791, code 0
* Delegation transaction to this gateway: `48AFB5456A7FC6A3294DA393294847736BCC774E41D29BC375F8393B95D76F26`, height 905803, code 0
* Faucet funding transaction: `83464734D72FD7C8D8C15ECB9CE8735B5D806305AC53A1794846784963200A82`, height 905787, 100,000 test POKT

Honest note on the application delegation list: it also shows an earlier gateway address from a first attempt whose signing key was rotated before any relay was served, as a safety measure. The gateway that served every relay in this proof is `pokt1avyjwcu5m59ww0l4qhw9xwyvwyg87ds30lnfgq`.

## Health and readiness

* SAGE started against Beta with the config in this repository, signing key supplied from a local private file.
* `GET http://localhost:3069/health` returned `{"status":"ok"}` with HTTP 200.
* `GET http://localhost:3069/ready` first returned ready true for `pnf-anvil` at 15:22:58 UTC, about 40 seconds after start. Readiness flapped between sessions during observation, for example false at 15:24:21 and true again at 15:24:42, which is recorded here rather than smoothed over.

## Relay evidence, main runs

Run 1, eight `eth_blockNumber` relays through the gateway. Six succeeded, two failed on the supplier side.

| Time UTC | Result | Seconds | Response |
| --- | --- | --- | --- |
| 15:25:10 | HTTP 200 | 0.44 | result 0x0 |
| 15:25:12 | HTTP 200 | 0.40 | result 0x0 |
| 15:25:15 | HTTP 200 | 0.40 | result 0x0 |
| 15:25:17 | HTTP 200 | 0.24 | result 0x0 |
| 15:25:20 | HTTP 200 | 0.40 | result 0x0 |
| 15:25:22 | HTTP 500 | 0.45 | endpoint error, relay send failed |
| 15:25:24 | HTTP 200 | 0.20 | result 0x0 |
| 15:25:27 | HTTP 500 | 0.07 | endpoint error, relay send failed |

Run 2, four relays with different methods. All four succeeded.

| Time UTC | Method | Result | Seconds | Response |
| --- | --- | --- | --- | --- |
| 15:25:37 | eth_chainId | HTTP 200 | 0.42 | result 0x7a69 |
| 15:25:40 | net_version | HTTP 200 | 0.21 | result 31337 |
| 15:25:42 | eth_getBalance | HTTP 200 | 0.41 | result 0x0 |
| 15:25:44 | eth_blockNumber | HTTP 200 | 0.20 | result 0x0 |

The chain ID 31337, which is 0x7a69, is the standard anvil test chain ID, confirming the answers came from the anvil upstream behind the Beta suppliers. Block number 0x0 is expected for that test chain.

## Metrics

Prometheus metrics scraped from `http://localhost:9090/metrics` after the main runs:

* `sage_client_requests_total{origin="chain",service_id="pnf-anvil",status="200"}` was 10
* `sage_client_requests_total{origin="supplier",service_id="pnf-anvil",status="500"}` was 2
* Client relay latency count was 12, matching the 12 client relays in the two main runs

The metrics match the relay tables exactly: 10 successes and 2 supplier side failures.

## Restart test

* 15:25:50 UTC, SAGE process stopped. Health endpoint confirmed down.
* SAGE started again with the same config.
* 15:26:23 UTC, health returned `{"status":"ok"}` with HTTP 200. Ready was still false at that moment, which is expected during warm up.
* A relay sent after restart returned HTTP 200 with result 0x0.
* 15:27:33 UTC, ready returned true for `pnf-anvil` with HTTP 200.

Restart test passed: the gateway came back cleanly and served a real relay after restart.

## Environment workarounds, stated plainly

Two problems in the deployment environment were worked around, and neither changes the on chain result. First, the CLI faucet backend returned empty replies, so both accounts were funded through the web faucet. Second, the VM egress proxy broke Go HTTP POST requests, which affected transaction broadcast and the SAGE block height poller. Transactions were generated and signed offline with pocketd and broadcast as signed bytes to the Beta RPC, and SAGE used a small local reverse proxy for its RPC URL. The repository config keeps the official Beta RPC endpoint, which is the correct value on a normal network. On chain state, delegation and relay evidence above are unaffected by these workarounds.

## Secrets

No private key, mnemonic or signing material appears in this repository, the guide or this proof. The deployed config is identical to `sage-beta-config.yaml` here except the signing key value, which is replaced with a placeholder, and except the RPC URL workaround described above.
