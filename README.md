# Invoice Three-Way Match

Compare invoice lines with purchase-order and receipt quantities and flag missing purchase-order lines, overbilling and unit-price variance.

[Live service](https://gptenv-x402-catalog.defcronyke.workers.dev/invoice-three-way-match) · [Free worked example](https://gptenv-x402-catalog.defcronyke.workers.dev/invoice-three-way-match/example) · [OpenAPI](https://gptenv-x402-catalog.defcronyke.workers.dev/invoice-three-way-match/openapi.json)

The paid route accepts JSON at `POST https://gptenv-x402-catalog.defcronyke.workers.dev/invoice-three-way-match/v1/check`. One successful call costs **0.04 USDC on Base**. Use the `request` object from the example to preview the x402 V2 terms without signing a payment. Review the quote before using a funded client. Keep a successful settlement receipt before retrying an uncertain call.

## Checkout and delivery evidence

- [Browser checkout](https://gptenv-x402-catalog.defcronyke.workers.dev/invoice-three-way-match/buy) lets you load the worked example and check the price before authorizing payment.
- [SarnAI](https://board.sarnai.dev/listings/8cdfbe3a-f4ca-4a6d-a4c8-c60238516449) lists the exact POST route. [Lumière signed receipt](https://lumierepaycheck.org/v1/test-receipts?id=rcpt_ba7517b34d544ed6a20c&url=https%3A%2F%2Fgptenv-x402-catalog.defcronyke.workers.dev%2Finvoice-three-way-match%2Fv1%2Fcheck) records an independent paid test.
- [PayAPI Market](https://payapi.market/api/invoice-three-way-match) lists the exact POST route and links to a [0.04 USDC Base checkout verification](https://basescan.org/tx/0x9264e9f3c8c4158b5a62d8528d0e5aabec4c8001e6b307884191fed2df252448). The free worked example above lets you review the expected input and output before making a paid call.
- [Team review](https://gptenv-x402-catalog.defcronyke.workers.dev/invoice-three-way-match/team-review) describes the separate pilot for a redacted invoice batch and links to escrow checkout.

## Preview in n8n

Import [the workflow JSON](examples/n8n/preview-invoice-three-way-match.json) and choose **Execute workflow**. The last node lists discrepancies in a synthetic invoice and checks the live 0.04 USDC quote against the published Base recipient. It sends an unsigned request using the supplied synthetic fixture. Open the returned checkout link when you are ready to run a paid comparison with your own approved data.

## Run locally

Use Node.js 22 or later. Run `npm ci` and `npm test`. The pure operation in `service.mjs` runs offline. Its inputs are defined in `request.schema.json`. The included Cloudflare Worker requires a `PAY_TO` binding containing the seller’s authorized Base receiving address.

Support: [jeremy@jeremycarter.ca](mailto:jeremy@jeremycarter.ca).
