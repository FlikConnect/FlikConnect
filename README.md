# Flik Connect

**[Try Token Replay in your browser →](https://flikconnect.com/token-replay)** Compare AI costs with and without prompt caching.

We run an independent [AntSeed](https://antseed.com/) seller for Venice AI models. Developers can buy inference by the token. Venice DIEM holders can offer spare capacity and receive USDC on Base when paid work settles.

[Models and prices](https://flikconnect.com/buy#models) · [Network activity](https://flikconnect.com/live) · [Holder guide](https://flikconnect.com/docs#holders) · [Verify Flik](https://github.com/FlikConnect/antseed-verification)

## What would your AI workload cost?

[Token Replay](https://github.com/FlikConnect/token-replay) compares providers using three numbers from your usage dashboard. See when prompt caching changes which seller costs less. Try the fictional example locally with Node.js 22.16 or newer. No wallet, API key or prompt logs required.

```sh
git clone https://github.com/FlikConnect/token-replay.git
cd token-replay
node replay.mjs --demo
```

## Find Flik in your local buyer

Already running the [AntSeed buyer](https://flikconnect.com/antseed)? This read-only check lists the Flik text offers your buyer knows about. It requires `jq` and sends no inference request.

```sh
curl -fsS http://127.0.0.1:8377/v1/models |
  jq -r --arg peer '6d8b192e9eebaeb3f226757ad6e5daeb0778341f' '
    .data[].peers[] | select(.peerId == $peer and .type == "text")
    | [.serviceId, .inputUsdPerMillion, .outputUsdPerMillion] | @tsv'
```

The columns show the service ID and the input and output prices in USD per million tokens. An empty result means your local catalog has no matching text offer. Check [current availability](https://flikconnect.com/buy#models) before sending anything.

To use a live offer in an OpenAI-compatible app, set the base URL to `http://127.0.0.1:8377/v1` and copy the **full routing ID** from Buy into the model field. A model name alone can route elsewhere. Pinning selects one seller and disables failover. Review the final quote in AntSeed. Only send content you are comfortable sharing with Flik and Venice.

## Offer spare DIEM

If you have 10 DIEM per day and want to keep 7 for yourself, set a daily cap of 3. You choose your hours and minimum price. Flik operates the seller. Your DIEM stays at Venice.

Use a dedicated inference-only Venice key with USD spending disabled. Review the free-request allowance, fees and payout terms in the [holder guide](https://flikconnect.com/docs#holders). Free requests consume capacity and earn no USDC. Sales depend on demand.

## Check our work

- [Public activity](https://flikconnect.com/live) separates requests from settlements. A priced request alone does not establish payment.
- [Seller identity](https://github.com/FlikConnect/antseed-verification/blob/main/antseed.json) ties this GitHub account to our AntSeed peer.
- [Routing feedback](https://github.com/Antseed/antseed/discussions/2073) is welcome. Share the client version and whether the peer matched. Keep prompts, responses, wallet details and credentials private.
