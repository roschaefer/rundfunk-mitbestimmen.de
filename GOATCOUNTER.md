# GoatCounter

Pageviews are counted through the shared integration spliced in at
`integrations/goatcounter`; see its `README.md`. This site mounts it at
`/statistik/count.js` and `/statistik/count`.

- The Netlify production environment needs `GOATCOUNTER_SITE=rundfunk-mitbestimmen`
  and `GOATCOUNTER_API_TOKEN` (permission to count pageviews), with
  Functions scope.

Run the shared tests from this site's root with Node 24:

```sh
node --test integrations/goatcounter/goatcounter.test.ts
```
