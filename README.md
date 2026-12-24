# novapost-md

Open client for the Nova Post Moldova courier API. MIT licensed.

Nova Post is the largest express carrier in Ukraine and Moldova. Every Moldovan online shop that ships with it has to write the same integration from scratch, because no public client exists. This repository is that client, extracted from code that runs in production on [winehub.md](https://winehub.md) and [delasat.com](https://delasat.com).

## Scope

- Create, update and cancel shipments (AWB)
- Parcel-locker (postomat) and branch delivery, address lookup
- Tracking and status webhooks
- Label PDFs for thermal and A4 printers
- Cash-on-delivery and declared value
- Sandbox and production environments

## Packages

| Package | Registry | Status |
|---|---|---|
| `novapost-md` | npm | extracting from production, first release January 2027 |
| `novapost-md` | PyPI | extracting from production, first release January 2027 |

## Why

Moldova has about 74,000 SMEs and one of the smallest e-commerce markets in Europe per capita. The gap is not demand, it is the cost of integration. Publishing the courier, payment and compliance rails as free libraries lowers the cost of going online from weeks of custom work to an afternoon. Sister projects: `maib-sdk` (maib payment gateway), `winelabel` (EU 2021/2117 wine e-labels), `mpass-sign` (Moldovan government e-signature).

## Contributing

Issues and pull requests are welcome, in Romanian, Russian or English. A contributor guide follows with the first release.

## License

MIT, see [LICENSE](LICENSE).
