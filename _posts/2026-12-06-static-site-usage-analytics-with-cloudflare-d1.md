---
title: "Web traffic analytics for a static site: Cloudflare D1 plus Google Analytics"
date: 2026-12-06
categories: [Production]
tags: [cloudflare, workers, d1, analytics, google-analytics, GA4, google-tag-manager]
description: "Count page opens and feature adoption with a private Cloudflare D1 report, add Google Analytics for public traffic, and fix the Wrangler 403 permission error during deployment."
---

After getting a site online, I opened its DNS dashboard and saw a spike. The chart told me how often someone had asked where to find the domain. What I wanted to know was whether anyone had opened the tool and used it to produce something.

I wanted two answers: a private product report and a public traffic report. A private Cloudflare D1 report records page opens and the features each export uses, and I read it with SQL. Google Analytics covers visits and traffic sources. This post walks through the same pieces so you can reuse them on your own site.

I’ll use a small report exporter at `example.com` throughout. Its users can include a chart, a table, or both. You can follow along using the static site from my previous deployment walkthrough or any existing site served by Workers Static Assets. The commands below publish directly from a local checkout.

## The high-level picture

The browser already knows which options the user chose. At export time it sends three yes/no values to a Worker. The Worker assigns the reporting date, writes one row to D1, and returns an empty success response. I read the totals in the D1 console using my Cloudflare login. The site exposes one write endpoint and keeps reporting inside the account.

![A browser sends a small event to a Worker, D1 stores it, and the site owner reads the daily report.]({{ '/assets/img/worker-analytics/event-flow.svg' | relative_url }})

## 1. Decide what one row means

| Indicator | When it increases |
| --- | --- |
| Page views | The online application finishes initializing, including after a refresh. |
| Daily unique IPs | A page open comes from an IP address that has not yet contributed a visit that Pacific calendar day. |
| Document exports | The user initiates an export with their own document. |
| Chart or table exports | The corresponding feature is present in an exported user document. One export can count in both columns. |
| Demo exports | The user exports the built-in example. |

I count the export button because a preview can render many times while someone edits. The click tells me that the browser initiated a download. It cannot tell me whether the user saved the file or opened it later. Similarly, colleagues on one office network can share a public IP, and one person can use multiple networks. Keep the label “daily unique IPs” on the report.

## 2. Create D1 and connect the existing Worker

From the directory containing the site's `wrangler.jsonc`, run:

```bash
npx wrangler whoami
npx wrangler d1 create site-analytics
```

Check the account before creating the database. If Wrangler offers to add the binding, choose **Yes**, name it **ANALYTICS**, and choose **No** when asked whether local development should use the remote resource. Copy the returned database ID if you configure the binding manually.

Here is the example project's completed configuration. Keep your existing Worker name, compatibility date, asset directory, custom domains and any other settings. Add the entry point, event route and binding once.

```json
{
  "name": "my-static-site",
  "compatibility_date": "2026-12-05",
  "main": "./worker/index.mjs",
  "assets": {
    "directory": "./dist",
    "run_worker_first": ["/api/*"]
  },
  "d1_databases": [{
    "binding": "ANALYTICS",
    "database_name": "site-analytics",
    "database_id": "YOUR-DATABASE-ID"
  }]
}
```

**Checkpoint.** The binding name must match the JavaScript property exactly. A hyphenated database name is fine for CLI commands. The Worker in this example uses `env.ANALYTICS`. [Cloudflare D1 walkthrough](https://developers.cloudflare.com/d1/get-started/)

## 3. Define the event table and daily report

Save this as `analytics.sql` alongside the Wrangler configuration:

```sql
CREATE TABLE IF NOT EXISTS events (
  id INTEGER PRIMARY KEY,
  day TEXT NOT NULL,
  event TEXT NOT NULL CHECK (event IN ('visit', 'export')),
  daily_ip TEXT,
  is_demo INTEGER NOT NULL DEFAULT 0,
  chart INTEGER NOT NULL DEFAULT 0,
  table_module INTEGER NOT NULL DEFAULT 0
);

CREATE INDEX IF NOT EXISTS events_day ON events(day);

CREATE VIEW IF NOT EXISTS daily_report AS
SELECT
  day,
  SUM(event = 'visit') AS page_views,
  COUNT(DISTINCT CASE WHEN event = 'visit' THEN daily_ip END) AS unique_ips,
  SUM(event = 'export' AND is_demo = 0) AS document_exports,
  SUM(event = 'export' AND is_demo = 0 AND chart = 1) AS chart_exports,
  SUM(event = 'export' AND is_demo = 0 AND table_module = 1) AS table_module_exports,
  SUM(event = 'export' AND is_demo = 1) AS demo_exports
FROM events
GROUP BY day;
```

The view calculates totals when I query it. An export includes a pair of independent feature flags. A visit can carry a daily IP identifier. Keeping that identifier off export rows is enough for the metric I chose. This version retains event rows until the owner removes them, so choose a retention period before adopting it for a larger site.

## 4. Handle a browser event

Create the `worker` directory and save the following as `worker/index.mjs`:

```js
const encoder = new TextEncoder();
const calendar = new Intl.DateTimeFormat("en-CA", {
  timeZone: "America/Los_Angeles", year: "numeric", month: "2-digit", day: "2-digit"
});

async function dailyIpKey(secret, day, ip) {
  const key = await crypto.subtle.importKey("raw", encoder.encode(secret),
    {name: "HMAC", hash: "SHA-256"}, false, ["sign"]);
  const digest = await crypto.subtle.sign("HMAC", key, encoder.encode(day + "|" + ip));
  return Array.from(new Uint8Array(digest), byte => byte.toString(16).padStart(2, "0")).join("");
}

export default {
  async fetch(request, env) {
    const url = new URL(request.url);
    if (url.pathname !== "/api/events") return new Response(null, {status: 404});
    if (request.method !== "POST") return new Response(null, {status: 405, headers: {Allow: "POST"}});
    if (request.headers.get("Origin") !== url.origin) return new Response(null, {status: 403});
    if (request.headers.get("Content-Type") !== "application/json") return new Response(null, {status: 415});
    const length = request.headers.get("Content-Length");
    if (!length || Number(length) > 512) return new Response(null, {status: 413});
    const data = await request.json().catch(() => null);
    if (!data || !["visit", "export"].includes(data.event)) return new Response(null, {status: 400});
    const visit = data.event === "visit";
    if (!visit && !["demo", "chart", "table_module"].every(field => typeof data[field] === "boolean")) {
      return new Response(null, {status: 400});
    }
    const parts = Object.fromEntries(calendar.formatToParts(new Date()).map(p => [p.type, p.value]));
    const day = [parts.year, parts.month, parts.day].join("-");
    const ip = request.headers.get("CF-Connecting-IP");
    const token = visit && ip ? await dailyIpKey(env.ANALYTICS_SECRET, day, ip) : null;
    await env.ANALYTICS.prepare(
      "INSERT INTO events (day,event,daily_ip,is_demo,chart,table_module) VALUES (?,?,?,?,?,?)"
    ).bind(day, data.event, token, Number(!visit && data.demo), Number(!visit && data.chart),
      Number(!visit && data.table_module)).run();
    return new Response(null, {status: 204});
  }
};
```

The Worker reads the client IP from the header Cloudflare supplies and combines it with the Pacific reporting date using a secret HMAC key. The database receives the derived identifier. The same address yields a different identifier on a different day. Keep the secret in the Worker environment. Rotating it partway through a reporting day can count a returning address twice.

The endpoint expects a small browser POST with a known content length. The origin check helps filter accidental cross-site submissions. A public client can still fabricate events, and script blockers can suppress real events. I use these numbers to understand adoption, not to calculate customer invoices. [Cloudflare request headers](https://developers.cloudflare.com/fundamentals/reference/http-headers/)

## 5. Record the actions in the browser

For a runnable example, put the following in the source HTML that your build copies into `dist`. In an existing application, call the same helper at initialization and immediately after the real download starts. Keep it outside any files users download.

```html
<label><input type="checkbox" id="chart"> Include chart</label>
<label><input type="checkbox" id="table"> Include table</label>
<label><input type="checkbox" id="demo" checked> Example document</label>
<button id="export">Export report</button>
<script>
  function record(event) {
    if (!["https:", "http:"].includes(location.protocol)) return;
    fetch("/api/events", {
      method: "POST",
      headers: {"Content-Type": "application/json"},
      body: JSON.stringify(event),
      keepalive: true
    }).catch(() => {});
  }
  const checked = id => document.getElementById(id).checked;
  document.getElementById("export").onclick = () => {
    const chart = checked("chart"), table = checked("table");
    const html = "<h1>Weekly report</h1>"
      + (chart ? '<svg width="80" height="40"><rect width="60" height="40" fill="teal"/></svg>' : "")
      + (table ? "<table><tr><th>Orders</th><td>60</td></tr></table>" : "");
    const link = document.createElement("a");
    link.href = URL.createObjectURL(new Blob([html], {type: "text/html"}));
    link.download = "weekly-report.html";
    link.click();
    setTimeout(() => URL.revokeObjectURL(link.href), 30000);
    record({event: "export", demo: checked("demo"), chart, table_module: table});
  };
  record({event: "visit"});
</script>
```

The example uses a checkbox to make both reporting paths easy to test. In the real application I derive the demo flag from the loaded document. I also added a short notice beside the tool explaining the visit and feature counters. The event body contains neither filenames nor document content.

## 6. Test a complete day in miniature

Create a local development secret by adding `ANALYTICS_SECRET=<random value>` to `.dev.vars`. Generate a value with `openssl rand -hex 32` and keep `.dev.vars` out of source control. With a supported local Workers runtime, run:

```bash
npx wrangler d1 execute site-analytics --local --file=analytics.sql
npm run build
npx wrangler dev
```

Open the local URL once and refresh once. Export the example. Then clear the example checkbox, select both features, and export again. From a second terminal run:

```bash
npx wrangler d1 execute site-analytics --local --command "SELECT * FROM daily_report ORDER BY day DESC LIMIT 7"
```

On an empty database the expected totals are **two page views, one demo export, one document export, one chart export and one table export**. The unique-IP count also depends on whether the local runtime provides a visitor IP. In the browser’s Network panel, each accepted event returns **204**.

My older Mac could build the site, but its OS version could not start the local Workers runtime. I checked the SQL using temporary SQLite data, ran the application’s build and browser tests, and used a real browser against the deployed site for the final integration check. If you hit the same issue, a supported Mac or Linux development environment can run the local walkthrough.

## 7. Publish from the terminal

For a new analytics setup on an existing Worker, run the following after reviewing the target account. Apply the schema before sending production traffic to the new handler.

```bash
npx wrangler d1 execute site-analytics --remote --file=analytics.sql
openssl rand -hex 32 | npx wrangler secret put ANALYTICS_SECRET
npm run build && npx wrangler deploy
```

The middle command creates a production secret without printing its value. Run it once during setup. On subsequent releases, keep the existing secret and use your usual build and deploy command. Check the deployment output for the D1 binding and the new Worker version. [Workers secrets documentation](https://developers.cloudflare.com/workers/configuration/secrets/)

## 8. Read the first live row

Open the production site in a browser and export its sample once. In your Cloudflare account, open **D1 → site-analytics → Console** and run:

```sql
SELECT * FROM daily_report ORDER BY day DESC LIMIT 30;
```

The same query works from the terminal using `wrangler d1 execute` with `--remote`. My first production check yielded the following counters:

| Page views | Unique IPs | Document exports | Demo exports |
| ---: | ---: | ---: | ---: |
| 1 | 1 | 0 | 1 |

That row was my own test. Knowing exactly who generated the first two events let me verify the reporting logic before interpreting any traffic as interest from users.

You can wrap the same queries in a password-protected `/admin` dashboard that shows today's activity, daily totals for the last 7 or 30 days, and a country or region breakdown. The D1 console remains the quickest starting point for a new setup.

## 9. Add Google Analytics for the public side

The private D1 report answers product questions: did anyone export a document, and which features did it include? For visits and traffic sources, add a GA4 property. Create a GA4 web stream for your domain and configure its Google tag inside a Google Tag Manager container. Place the installation snippet near the top of the `<head>` of the template your build copies into your static assets, so the tag stays on your hosted site and out of any documents the browser generates later.

```html
<script async src="https://www.googletagmanager.com/gtm.js?id=GTM-XXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag() { dataLayer.push(arguments); }
  gtag('js', new Date());
</script>
```

The two counters begin at different points in the browser, so the page counters can disagree. A script blocker, for example, can suppress the Google tag while the site still sends its own event to the Worker. When one number is lower than the other, that is usually the explanation rather than a bug. [Install a GTM web container](https://support.google.com/tagmanager/answer/14847097?hl=en) · [Set up GA4 in Tag Manager](https://support.google.com/tagmanager/answer/9442095?hl=en)

## 10. Fix the Wrangler 403 when you publish

When I rebuilt the site with the Google tag added, the browser tests and the dry run passed, and Cloudflare accepted the new `index.html` into static asset storage. Then the API refused to create a Worker version with `403` and `No access to the specified resource`. The domain kept serving the old release because the new asset never joined an active version.

The fix was a narrower login, not a broader one. I first tried adding D1 write permission because the Worker uses a database binding; the two `403` responses persisted. What worked was logging in with the specific `workers_scripts:write` OAuth scope, which Cloudflare labels **Workers Scripts Write**. That scope lets Wrangler read the active deployment and upload the new version. The running Worker's D1 binding gives the application its database access independently of the CLI login. [Workers permissions and bindings](https://developers.cloudflare.com/workers/authorization/workers/)

My first OAuth attempt also timed out at the local callback; device authorization removed that dependency. To release from a checkout with dependencies installed for your machine, use the version ID returned by the upload step:

```sh
npx wrangler login --device --browser=false --scopes account:read user:read workers_scripts:write
npx wrangler whoami
npm test
npx wrangler deployments status
npx wrangler versions upload --keep-vars
npx wrangler versions deploy '<version-id>@100%' --yes
```

The version upload and traffic switch publish to the existing Worker and leave the custom-domain configuration in place. [Gradual deployments and Worker versions](https://developers.cloudflare.com/workers/configuration/versions-and-deployments/gradual-deployments/)

## 11. Verify each path from production

After the release, fetch the public homepage and check that the HTML matches the local build. If the Google setup screen previously reported that it could not detect the tag, run **Retest** to confirm detection now. Open the GA4 property's **Realtime overview**, load the public site, and confirm `page_view` events appear. Then exercise the private side: a test visit to the first-party endpoint should return `204`, and the D1 console should show the new row. [Confirm GA4 data collection](https://support.google.com/analytics/answer/9333790?hl=en)

## When the report looks empty

- **The page loads and the console shows zero rows.** Open the browser Network panel and look for `POST /api/events`. A static file server can serve the page without running your Worker. Check that your deployment includes the updated browser bundle.
- **The endpoint succeeds but the console looks empty.** Check the database name and whether the CLI command uses `--local` or `--remote`. Those stores can have different contents.
- **Exports appear in the demo column.** Load your own document before testing adoption. The sample is deliberately counted separately.
- **There are no rows for yesterday.** Collection begins when the instrumented page goes live. A day with no recorded events produces no row in this view.

For a small site, this gives me a report I can actually interpret. I can see whether visitors reach the tool and whether they take its output with them, while keeping their documents in their own browsers.
