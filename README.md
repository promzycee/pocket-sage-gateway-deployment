# Pocket SAGE Gateway Deployment on Beta TestNet

S2-HI-05, Test and Document a Sage Gateway Deployment, 300 XP, Pocket Network Season 2.

I deployed a SAGE gateway on Pocket Beta TestNet, staked a gateway and an application with free test POKT, delegated the application to the gateway, and served real relays through it. This repository is the tested setup guide and the proof, written for a first time operator.

Preapproval: Bruce Yin approved the Beta TestNet scope in the ambassador Discord channel on 14 December 2026, with the condition that the final submission includes at least one successful real relay. This deployment served 11 successful relays in total across the test runs, including one after a full restart.

## Inside

* [guide.md](guide.md), the full setup guide with every command, plus common errors and fixes.
* [proof.md](proof.md), the on chain state, transaction hashes, relay evidence with timestamps, metrics and the restart test.
* [sage-beta-config.yaml](sage-beta-config.yaml), the deployed SAGE config with the signing key removed.
* [gateway_stake_config.yaml](gateway_stake_config.yaml), the gateway stake config used on chain.
* [app_stake_config.yaml](app_stake_config.yaml), the application stake config used on chain.

## Headline result

* Gateway: `pokt1avyjwcu5m59ww0l4qhw9xwyvwyg87ds30lnfgq`, staked 5,000 test POKT on Beta.
* Application: `pokt18cr6u6aw5cyce6fhkvlmpsqmsrl5rk9mt0hxrh`, staked 1,100 test POKT for the `pnf-anvil` service and delegated to the gateway.
* Relays: 10 successful client relays in the main runs, 2 supplier side failures honestly recorded, plus 1 successful relay after restart.
* Software: SAGE v0.1.0 release binary, checksum verified. pocketd 0.1.37.

No secrets are in this repository. Signing keys stayed in local files outside the repo with restricted permissions, and the config here has the key replaced with a placeholder.
