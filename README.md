# Sveltia CMS Additions on Cloudflare Workers

This repository deploys [Sveltia CMS Additions](https://github.com/sveltia/sveltia-cms-additions) to Cloudflare Workers. It only contains configuration: the code comes from the `@sveltia/cms-additions` npm package.

See the [setup guide](https://github.com/sveltia/sveltia-cms-additions/blob/main/docs/setup.md) for connecting the CMS and the first-run wizard.

## Updating

Dependabot opens a pull request when a new version is released. Merge it, and GitHub Actions deploys the update. You can also change the version of `@sveltia/cms-additions` in `package.json` yourself.

Don’t change `wrangler.jsonc` unless the release notes ask you to. There are two exceptions. One is `name`, before the first deploy, when you deploy more than one copy to the same Cloudflare account: two Workers with the same name are one Worker. The other is the `send_email` binding for [signing in with a link sent by email](https://github.com/sveltia/sveltia-cms-additions/blob/main/docs/setup.md#signing-in-with-a-link-sent-by-email). To serve several sites, you can also use [tenants](https://github.com/sveltia/sveltia-cms-additions/blob/main/docs/setup.md#several-sites-on-one-worker) in a single Worker.

## Deployment

The [Deploy workflow](.github/workflows/deploy.yml) runs `npm run deploy` (`wrangler deploy`) on GitHub Actions on every push to `main`. You can also start it by hand from the Actions tab (Deploy, then Run workflow). Cloudflare Workers Builds is not used.

The workflow reads these settings from the repository (Settings, then Secrets and variables, then Actions):

- Secret `CLOUDFLARE_API_TOKEN`: the Account API Token named "Workers Build" in the CSSA Copenhagen Cloudflare account. The account owns this token, not a person, so the deploy doesn’t depend on anyone’s Cloudflare user.
- Variable `CLOUDFLARE_ACCOUNT_ID`: the ID of the CSSA Copenhagen Cloudflare account. The token can’t list accounts, so Wrangler needs it.
- Secret `SERVERCHAN_SENDKEY` (optional): a Server酱 Max SendKey (`scx-…`). When it’s set, every deploy sends its result there. When it’s not set, the notification is skipped.

The Worker secret `ADMIN_SECRET` is set on the Worker itself in Cloudflare. The workflow doesn’t manage it.

### Maintenance

- You don’t need to change the token when the board changes, because it doesn’t belong to a person.
- If the token is rolled in Cloudflare (Manage Account, then Account API Tokens), update the `CLOUDFLARE_API_TOKEN` secret with the new value. Deploys fail until you do.
- The token has Workers Scripts, Workers Routes and related Workers permissions. If a release needs a new kind of binding, the token may need another permission.
