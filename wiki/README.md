# XRAY/Vault documentation

The [XRAY/Vault wiki](https://wiki.xraynetwork.io/products/xray-vault/) is an independent Rspress site.
Run these commands from the wiki directory.

```sh
npm ci
npm run dev
```

Open the [local wiki](http://localhost:10025/products/xray-vault/). Run `npm run typecheck` and
`npm run build` to verify it. The `wiki-xray-vault-docs` Worker serves the exact and wildcard routes
under `/products/xray-vault`. Run `npm run deploy` to build and publish.
