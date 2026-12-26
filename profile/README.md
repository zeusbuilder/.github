# Zeus

An Ethereum block builder. Send bundles and private transactions, never sent to the public mempool.

### Send bundles

```
https://rpc.zeusbuilder.xyz
```

- `eth_sendBundle` and `eth_cancelBundle`, with optional refunds (`refundPercent`, `refundRecipient`)
- `eth_sendPrivateTransaction`, `eth_sendPrivateRawTransaction` and `eth_cancelPrivateTransaction`
- Sign each request with an `X-Flashbots-Signature` header. Any Ethereum key works; it does not need funds.

Bundles and private transactions are never broadcast to the public mempool. Start with the [quickstart](https://docs.zeusbuilder.xyz/), then the [API reference](https://docs.zeusbuilder.xyz/api) and [bundle rules](https://docs.zeusbuilder.xyz/bundles).

### Identity

Our blocks carry `Zeus` in extraData. The fee recipient and builder BLS key are listed on the [identity page](https://docs.zeusbuilder.xyz/identity), so anyone can check which blocks are ours.

### Contact

- Website: https://zeusbuilder.xyz
- Docs: https://docs.zeusbuilder.xyz
- X: https://x.com/zeusbuilderxyz
- Telegram: https://t.me/zeusbuilder
- Discord: https://zeus.page/discord
- Email: builders@zeusbuilder.xyz
- Security: security@zeusbuilder.xyz
