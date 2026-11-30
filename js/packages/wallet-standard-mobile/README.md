# `@solana-mobile/wallet-standard-mobile`

This is a plugin that registers a [`@wallet-standard/wallet-standard`](https://github.com/wallet-standard/wallet-standard) for mobile wallets. It enables web apps to use a native wallet app on a mobile device to sign messages and transactions, and to send transactions if the wallet offers support for sending transactions.

For local wallets, `registerMwa({ ..., requestTimeoutMs: 180_000 })` allows three minutes for each wallet reply. The default is two minutes; use `0` to disable this deadline. It starts when a wallet method is called, not while the browser is asking for permission or establishing the connection. Remote sessions are unchanged.

If a reply times out, the local session closes. A timeout does not mean a transaction failed: it may already have been submitted. Check the outcome before offering to send again. The adapter does not retry it.
