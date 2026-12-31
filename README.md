# TheNumberLanding

Landing page for OnlyNumbers

## Development

- **React** <br>
- **TypeScript** <br>
- **Tailwind** <br>
- **Vite** <br>

## Put it live

The site is served by Cloudflare at [onlynumbers.mikeparker.co.nz](https://onlynumbers.mikeparker.co.nz) and
its `www`. Merging doesn't publish anything. To publish what is on `main`:

1. Open **Actions**, choose **Deploy**, then **Run workflow**.
2. It lints, builds, publishes, then checks each page is serving the new build.

To go back to the version before, on a computer signed in to Cloudflare:

```sh
npx wrangler rollback
```

The action needs two repository secrets: `CLOUDFLARE_ACCOUNT_ID`, and `CLOUDFLARE_API_TOKEN`, a key with the
**Editor** role on the `mikeparker-onlynumbers` Worker and nothing else.
