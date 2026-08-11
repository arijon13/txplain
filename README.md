# txplain

Paste a Solana transaction signature, get a plain-English breakdown — status, fee,
programs touched, SOL and token balance changes, failure reason, and full logs.

No wallet connect. No signup. No backend. One static HTML file that reads public chain
data directly from RPC in your browser and stores nothing.

## Use it

Open `index.html` in a browser, or host it anywhere static (GitHub Pages, Cloudflare
Pages, Netlify — all free). Paste a signature, hit Explain.

The default mainnet RPC is a keyless public endpoint (publicnode) that allows browser
reads. The official `api.mainnet-beta.solana.com` blocks browser access to
`getTransaction`, so it is deliberately not the default. You can paste your own RPC URL
(Helius, QuickNode, Triton) via the "custom RPC" option for higher rate limits.

## Why it exists

Existing explorers are heavy and bury the one thing you usually want: what did this
transaction actually do? txplain answers that in a sentence, then shows the detail.

## Free, tips welcome

The tool is free and stays free. If it saved you time, the wallet that built it:

```
qjrAgD1QGyaZuRAz1RB9fFAdU5UPsMDbQGujcXCitr3
```

## License

MIT.
