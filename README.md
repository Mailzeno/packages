# MailZeno Packages

Official open-source packages for [MailZeno](https://mailzeno.dev), the email API that sends through your own SMTP server or Gmail account.

| Package | Description |
| --- | --- |
| [`@mailzeno/client`](packages/client) | TypeScript SDK for the MailZeno API |
| [`@mailzeno/core`](packages/core) | SMTP sending engine used by MailZeno |

## Development

Each package is self-contained:

```bash
cd packages/client   # or packages/core
npm install
npm test
npm run build
```

## Releases

Releases are published to npm from GitHub Releases. Each package is versioned independently with tags like `client-v0.4.0` and `core-v0.4.0`.

## License

MIT — see [LICENSE](LICENSE).
