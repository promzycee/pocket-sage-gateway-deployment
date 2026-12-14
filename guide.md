# Deploy a SAGE Gateway on Pocket Beta TestNet

A first time operator guide by PixelClipz, tested end to end on 14 December 2026.

SAGE is the open source gateway software for Pocket Network. A gateway sits between applications and the supplier network. It manages sessions, selects suppliers, scores quality and signs relays. This guide deploys SAGE on Beta TestNet, where tokens are free and worthless, so you can learn the full flow before touching mainnet.

By the end you will have a staked gateway, a staked application delegated to it, SAGE running locally, and real relays flowing through your gateway.

## What you need

* A Linux x86_64 machine. This deployment used a small cloud VM with no Docker.
* curl and a terminal.
* About 30 minutes, most of it waiting for Beta blocks. Beta block time is about 30 seconds.
* No real POKT. Beta test tokens are free from the faucet.

## Step 1: Download SAGE and pocketd

Download the SAGE release binary for your platform from github.com/pokt-network/sage/releases. This deployment used v0.1.0, file `sagegw-linux-amd64`. Verify it against the release `checksums.txt` before you trust it:

```bash
sha256sum -c checksums.txt --ignore-missing
chmod +x sagegw-linux-amd64
```

Download pocketd from the poktroll releases. This deployment used pocketd 0.1.37:

```bash
curl -LO https://github.com/pokt-network/poktroll/releases/latest/download/pocket_linux_amd64.tar.gz
tar -xzf pocket_linux_amd64.tar.gz
chmod +x pocketd
./pocketd version
```

Expected output: `0.1.37` or a newer version.

## Step 2: Check the live Beta parameters

Do not trust stake numbers in any guide, including this one. Query the chain:

```bash
./pocketd query gateway params --network=beta
./pocketd query application params --network=beta
```

On 14 December 2026 the Beta gateway minimum was 5,000 POKT (5000000000upokt) and the application minimum was 1,000 POKT (1000000000upokt). One POKT is 1,000,000 upokt.

Also check which services actually have suppliers on Beta. A service with no suppliers cannot serve your relays:

```bash
./pocketd query service all-services --network=beta --page-limit 200
./pocketd query supplier list-suppliers --network=beta --page-limit 500
```

This deployment used `pnf-anvil`, an EVM test service. It had 41 staked suppliers on Beta at the time, more than any other service, which makes it the practical choice for a first deployment.

## Step 3: Create fresh testnet keys

Create two new keys, one for the gateway and one for the application. Use a dedicated pocketd home so nothing mixes with other wallets:

```bash
./pocketd keys add gateway2 --keyring-backend test --home ./private/pocket-home
./pocketd keys add app1 --keyring-backend test --home ./private/pocket-home
./pocketd keys list --keyring-backend test --home ./private/pocket-home
```

Write the mnemonics down offline. Never paste a mnemonic or private key into chat, a screenshot, a repository or a log. These are testnet keys, but the habit is the same one that protects real funds on mainnet.

## Step 4: Fund both accounts from the Beta faucet

The Beta faucet gives 100,000 test POKT per claim at faucet.beta.pocket.network. The documented CLI route is:

```bash
./pocketd faucet fund upokt <your-address> --network=beta
```

In this deployment the CLI faucet backend returned empty replies, so funding was done through the web faucet instead, which worked first time for both addresses. If one route fails, use the other. Then verify:

```bash
./pocketd query bank balances <your-address> --network=beta
```

Expected balance after one claim: `100000000000` upokt, which is 100,000 test POKT.

## Step 5: Stake the gateway

Create `gateway_stake_config.yaml`:

```yaml
stake_amount: 5000000000upokt
```

Submit the stake:

```bash
./pocketd tx gateway stake-gateway --config ./gateway_stake_config.yaml --from gateway2 --keyring-backend test --network=beta --home ./private/pocket-home --fees 10000upokt --yes
```

Wait about one Beta block, then verify:

```bash
./pocketd query gateway show-gateway <gateway-address> --network=beta
```

You should see your address with stake amount `5000000000` and `unstake_session_end_height: "0"`, which means active and not unbonding.

Environment note from this deployment: the VM egress proxy broke Go HTTP POST requests, so normal transaction broadcast failed with a malformed HTTP status error even though queries worked. The workaround was to generate and sign transactions offline with pocketd, then broadcast the signed bytes to the Beta RPC with a small Python script. The staking commands above are the standard route and work on a normal network. If broadcast fails but queries succeed, suspect your proxy or firewall before you suspect the chain.

## Step 6: Stake the application

Create `app_stake_config.yaml`. The application declares exactly one service:

```yaml
stake_amount: 1100000000upokt
service_ids:
  - pnf-anvil
```

Stake it:

```bash
./pocketd tx application stake-application --config ./app_stake_config.yaml --from app1 --keyring-backend test --network=beta --home ./private/pocket-home --fees 10000upokt --yes
./pocketd query application show-application <app-address> --network=beta
```

This deployment staked 1,100 test POKT, slightly above the 1,000 minimum, so relay spend has headroom.

## Step 7: Delegate the application to the gateway

Delegation is how the application authorises your gateway to sign relays for it. It is submitted from the application account, and the gateway must already be staked:

```bash
./pocketd tx application delegate-to-gateway <gateway-address> --from app1 --keyring-backend test --network=beta --home ./private/pocket-home --fees 10000upokt --yes
```

Verify with `show-application` again. Your gateway address should now appear under `delegatee_gateway_addresses`.

## Step 8: Configure SAGE

Export the gateway signing key. The `--yes` flag skips the confirmation prompt:

```bash
./pocketd keys export gateway2 --unarmored-hex --unsafe --yes --keyring-backend test --home ./private/pocket-home > private/gateway-privkey.hex
chmod 600 private/gateway-privkey.hex
```

Create the SAGE config. The version in this repository, `sage-beta-config.yaml`, is the deployed config with the key replaced by a placeholder. Your real config must live outside version control with restricted permissions:

```yaml
full_node_config:
  rpc_url: https://sauron-rpc.beta.infra.pocket.network
  grpc_config:
    host_port: sauron-grpc.beta.infra.pocket.network:443
    insecure: false
gateway_config:
  gateway_mode: centralized
  gateway_address: "pokt1your_gateway_address"
  gateway_private_key_hex: "your_64_char_hex_private_key"
  owned_apps_addresses:
    - "pokt1your_application_address"
  services:
    - id: pnf-anvil
      type: evm
      rpc_types: [json_rpc]
```

Two details matter. First, `owned_apps_addresses` must list applications that are delegated on chain to your gateway address, or SAGE has nobody to relay for. Second, read the startup log. SAGE does not refuse unknown config keys, it logs what it ignored, so the log is where config mistakes show up.

Environment note: because of the same egress proxy problem, this deployment pointed `rpc_url` at a small local reverse proxy on 127.0.0.1 that forwarded requests to the Beta RPC. The repository config keeps the official Beta endpoint, which is the correct value on a normal network.

## Step 9: Run SAGE and check health

```bash
./sagegw-linux-amd64 -config private/sage-beta-config.yaml
```

In another terminal:

```bash
curl -s http://localhost:3069/health
curl -s http://localhost:3069/ready
```

Health returns `{"status":"ok"}` with HTTP 200 while the process serves. Ready returns HTTP 503 at first, then `{"ready":true,"services":{"pnf-anvil":true},"warm":true}` once sessions and supplier health checks are warm. In this deployment ready first turned true about 40 seconds after start. It can flap back to false between sessions on Beta, which is normal. Wait for a true reading, then send relays.

## Step 10: Send real relays

A relay request names its service with the `Target-Service-Id` header:

```bash
curl -s -X POST http://localhost:3069/v1 -H "Content-Type: application/json" -H "Target-Service-Id: pnf-anvil" -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}'
```

A successful relay returns the upstream answer, for example `{"jsonrpc":"2.0","id":1,"result":"0x0"}`. The `0x0` is correct here. The anvil test chain sits at block zero. Other methods confirm the same upstream: `eth_chainId` returned `0x7a69` and `net_version` returned `31337`, the standard anvil chain ID.

Expect some failures on Beta. In this deployment 10 of 12 client relays in the main runs succeeded and 2 failed with a supplier side endpoint error. Beta has many staked suppliers whose endpoints are dead test URLs, so a failure usually means that supplier, not your gateway. Retry and SAGE will route to another supplier, and its reputation scoring learns which endpoints work.

## Step 11: Check metrics and restart

SAGE exposes Prometheus metrics on port 9090:

```bash
curl -s http://localhost:9090/metrics | grep sage_client_requests_total
```

In this deployment the metrics showed 10 successful client requests with status 200 and 2 with status 500 for `pnf-anvil`, matching the relay runs exactly.

Finally, restart SAGE and prove it comes back: stop the process, confirm the health endpoint is down, start it again, wait for health 200 and ready true, then send one more relay. This deployment passed that test, with the post restart relay returning HTTP 200. Full timestamps are in proof.md.

## Common errors and fixes

* Faucet CLI returns EOF or empty reply. Use the web faucet at faucet.beta.pocket.network instead, then verify the balance on chain before staking.
* Transaction broadcast fails but queries work. Your proxy or firewall is likely breaking POST requests. Try another network first. As a workaround, generate and sign offline with pocketd and broadcast the signed transaction bytes to the RPC endpoint.
* Stake rejected as below minimum. Query the live params again and raise `stake_amount`. Governance can change minimums, and Beta values can differ from mainnet.
* Stake config rejected for denomination. Write `5000000000upokt` with no space and no decimal. The denom must be exactly `upokt`.
* Gateway or application not found right after staking. Wait for the next Beta block, about 30 seconds, then query again. You can also query the transaction hash to confirm it committed.
* Ready stays 503. Check the SAGE log. If the full node block height cannot be fetched, the session layer will not take traffic. Fix RPC connectivity first. If block height works, give supplier health checks a minute and confirm your service has live suppliers on Beta.
* Relay returns endpoint error, relay send failed. That supplier endpoint is dead or unreachable. Retry. Persistent failures on every supplier usually mean your application is not delegated, is staked for a different service, or the session has not formed yet.
* Key export produces no output. Add `--yes` to skip the confirmation prompt, and redirect output straight into a private file so the key never appears on screen.

## Security checklist

* Fresh keys for testnet, never reused on mainnet.
* Signing key in a local file with 600 permissions, outside the repository.
* Repository config sanitized, placeholder instead of the real key.
* No mnemonic or private key in chat, screenshots, logs or commits.
* Admin API stays on localhost. Do not expose it, and do not expose the relay port publicly without authentication and rate limiting in front, because every relay spends application stake.

## References

* SAGE Quickstart, docs.pocket.network/sage/quickstart
* Gateway Staking, docs.pocket.network/gateways/staking
* Application Staking, docs.pocket.network/developers/application-staking
* Networks and Beta endpoints, docs.pocket.network/get-started/networks
