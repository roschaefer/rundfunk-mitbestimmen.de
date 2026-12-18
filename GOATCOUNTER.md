# GoatCounter

Pageviews are counted through the shared integration spliced in at
`integrations/goatcounter`; see its `README.md`. Its collection endpoint runs
at `/statistik/count`; `/statistik/count.js` proxies GoatCounter's script.

- The Netlify production environment needs `GOATCOUNTER_SITE=rundfunk-mitbestimmen`
  and `GOATCOUNTER_API_TOKEN` (permission to count pageviews), with
  Functions scope.
- Netlify applies changed variables only with the next deploy.

Run the shared tests from this site's root:

```sh
node --experimental-strip-types integrations/goatcounter/goatcounter.test.ts
```
