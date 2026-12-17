# Bot Detection & Reports

## Why we filter bots

Usage metrics should show how many **people** read or download a publication. A large share of web traffic comes from automated programs: search engine crawlers, AI agents, link checkers and scrapers. If we counted them, the numbers would be inflated and misleading.

The Metrics service checks every visit it collects from access logs, from every source, and removes the visits that come from bots before any metric is counted. This bot list (regex) filtering is the only bot filtering that is part of OPERAS Metrics.

## What applies to whom

!!! important "Bot list filtering applies to all access logs. Anything before the logs depends on who hosts the website."
    - **Bot list (regex) filtering is part of OPERAS Metrics.** It runs on all access logs from all sources, whoever runs the website and wherever it is hosted.
    - **Filtering before the logs is not part of OPERAS Metrics.** Anyone who installs the Access Logs driver runs their own website and decides for themselves whether to put a firewall or a security service (WAF) in front of it. Paradigm does this for the websites it hosts, as described [below](#example-paradigm-hosted-websites). Those protections are Paradigm's own infrastructure and do not apply to OPERAS or to any other website.

| Layer | Provided by | Applies to |
| --- | --- | --- |
| Bot list (regex) filtering of access logs | OPERAS Metrics | All access logs from all sources |
| Network firewall (blocked networks) | Paradigm | Paradigm-hosted websites only |
| Google Cloud Armor | Paradigm | Paradigm-hosted websites only |

## How it works

1. **Keeping a list of known bots.** We maintain a list of bot "signatures". It combines our own list with public, community-maintained lists, including the [COUNTER Robots list](https://github.com/atmire/COUNTER-Robots), [crawler-user-agents](https://github.com/monperrus/crawler-user-agents) and the [Matomo bot list](https://github.com/matomo-org/device-detector). The list is cleaned and merged so each bot is recognised once.
2. **Checking each visit.** Every visit to a website includes a short description of the program used to make it, called the *user agent* (for example, "Chrome on Windows" or "Googlebot"). Each day, when the access logs are collected, the user agent of every visit is compared with the bot list. This happens for **all access logs from all sources**.
3. **Counting only people.** Visits that match a known bot are rejected and never become metrics. All other visits are counted as normal.
4. **Sending a daily report.** Once all access logs for a day have been processed, the system emails a summary to the metrics team. It lists the most common visitors that were rejected as bots and those that were accepted as people.
5. **Reviewing and improving.** The team reads the report to spot new bots that slipped through, or real visitors that were blocked by mistake, and updates the bot list.

## Filtering before the access logs

OPERAS Metrics can only filter the visits that appear in the access logs it collects. Whoever hosts a website can also stop bots **before** they reach the website, so those visits never appear in the logs at all. This is entirely up to the website host: it is not provided or configured by OPERAS Metrics, and different hosts do it differently or not at all. A website running on Google Cloud, for example, only has Google Cloud Armor if its owner has set up and pays for it.

### Example: Paradigm-hosted websites

!!! warning "Paradigm-hosted websites only"
    The firewall and Google Cloud Armor described here are part of Paradigm's own hosting infrastructure. They only protect websites hosted by Paradigm. They do not apply to OPERAS, or to anyone else running the Access Logs driver, even if their website is also on Google Cloud. Logs from those websites are filtered by the bot list only, unless their own host adds similar protection.

Paradigm runs the websites it hosts on Google Cloud and puts two layers of protection in front of them.

**1. A network firewall.** This stops a large part of the unwanted traffic before it reaches a Paradigm website.

- **It blocks whole networks, not individual visitors.** Every device on the internet has an address (an *IP address*). Addresses are grouped into networks, and each network belongs to one organisation, such as an internet provider, a university or a hosting company. Each network has its own number, called an *ASN*.
- **The blocked networks are data centres and cloud hosting companies.** These are the places where automated programs run in large numbers, and real readers rarely browse from them. The firewall keeps one rule per blocked network.
- **Blocked traffic is turned away entirely.** It never reaches the website and never appears in the access logs, so it can never be counted as a metric.
- **Trusted services are let through.** A few partner services that need to contact Paradigm websites are explicitly allowed, even when they come from a hosting network.
- **The rules are kept up to date.** When Paradigm's monitoring shows an unusual spike in traffic, the source is checked and, if it is automated, its network is added to the firewall.

**2. Google Cloud Armor.** Traffic that gets past the firewall then goes through [Google Cloud Armor](https://cloud.google.com/security/products/armor), a paid Google security service that Paradigm has set up in front of its websites. Cloud Armor looks at the behaviour of each request, not just where it comes from, and turns away traffic that looks automated, for example a visitor sending far more requests than a person could. Like the firewall, it acts before a visit reaches the website or the access logs.

On Paradigm-hosted websites the layers work together. The firewall stops large volumes of traffic from networks known to host bots. Cloud Armor catches automated traffic coming from other networks. The OPERAS Metrics bot list then catches the bots that get through, for example search engines and AI agents, which come from ordinary networks but identify themselves in their user agent.

## Flow chart

The first step depends on the website host and is not part of OPERAS Metrics. Paradigm's firewall and Cloud Armor are one example. Once a visit is in the access logs, every log from every source follows the same bot list check.

```mermaid
flowchart TD
    V[Someone or something<br/>visits, reads or downloads<br/>a publication] --> H{Optional, set up by the<br/>website host, not OPERAS Metrics:<br/>is it blocked before the site?<br/>e.g. Paradigm's firewall<br/>and Cloud Armor}
    H -- Yes --> X[Blocked by the host<br/>never reaches the site<br/>or the access logs]
    H -- No, or no such protection --> A
    A[Visits to publications<br/>are recorded in access logs] --> B[Each day, the Metrics service<br/>collects the access logs<br/>from all sources]
    L[(List of known bots<br/>our own list + public lists)] --> C
    B --> C{Does the visit come<br/>from a known bot?}
    C -- Yes --> D[Visit rejected<br/>not counted]
    C -- No --> E[Visit accepted<br/>counted as a metric]
    D --> F[Daily bot report<br/>emailed to the team]
    E --> F
    F --> G[Team reviews the report]
    G -- New bot or mistake found --> L
```

## Sample report

This is an extract of a real daily report. Each row is one type of visitor that was rejected as a bot:

- **Count**: how many visits it made that day.
- **User Agent**: how the visitor described itself.
- **Client Hints**: extra details about the visitor's browser and device.
- **Matching Regex**: the rule from the bot list that recognised it.

The report then lists the visitors that were **accepted** as people, so the team can check that no bot was missed.

<div class="bot-email">
  <div class="bot-email__header">
    <div><span class="bot-email__label">From</span> access_logs</div>
    <div><span class="bot-email__label">Subject</span> Bot detections on 2026-11-14</div>
  </div>
  <div class="bot-email__body">
    <h3 class="bot-email__title">Bot &amp; User Agent Report</h3>
    <dl class="bot-email__meta">
      <dt>Provider</dt><dd>access_logs</dd>
      <dt>Search Date</dt><dd>2026-11-14</dd>
      <dt>Reporting Period</dt><dd>14 November 2026 (Full Day)</dd>
      <dt>Email Sent</dt><dd>2026-11-17 10:31:13 UTC</dd>
    </dl>
    <h4 class="bot-email__section">Rejected User Agents</h4>
    <div class="bot-email__stats">
      <div class="bot-email__stat"><strong>49,499</strong><span>rejected log entries</span></div>
      <div class="bot-email__stat"><strong>823</strong><span>unique bot signatures</span></div>
    </div>
    <p class="bot-email__note">Showing top 100 of 823 unique rejected user-agent/regex pairs.</p>
    <div class="bot-email__table-wrap">
      <table class="bot-email__table">
        <thead>
          <tr><th>Count</th><th>User Agent</th><th>Client Hints</th><th>Matching Regex</th></tr>
        </thead>
        <tbody>
          <tr><td>14,305</td><td>Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; Amzn-SearchBot/0.1) Chrome/119.0.6045.214 Safari/537.36</td><td>sec-ch-ua: "Amzn-SearchBot"; v="0", sec-ch-ua-mobile: ?1</td><td><code>Search+</code></td></tr>
          <tr><td>3,627</td><td>panscient.com</td><td>sec-ch-ua-mobile: ?0</td><td><code>panscient</code></td></tr>
          <tr><td>3,135</td><td>curl/8.5.0</td><td>sec-ch-ua: "curl"; v="8", sec-ch-ua-mobile: ?0</td><td><code>^.{1,10}$</code></td></tr>
          <tr><td>3,017</td><td>Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; Claude-SearchBot/1.0; +searchbot@anthropic.com)</td><td>sec-ch-ua: "Claude-SearchBot"; v="1", sec-ch-ua-mobile: ?1</td><td><code>Search+</code></td></tr>
          <tr><td>2,918</td><td>Mozilla/5.0 Firefox/26.0</td><td>sec-ch-ua: "Firefox"; v="26", sec-ch-ua-mobile: ?0</td><td><code>^Mozilla/\d{1,2}(\.\d{1,4})? Firefox/\d{1,3}(\.\d{1,4})?$</code></td></tr>
          <tr><td>2,159</td><td>GoogleStackdriverMonitoring-UptimeChecks(https://cloud.google.com/monitoring)</td><td>sec-ch-ua-mobile: ?0</td><td><code>check</code></td></tr>
          <tr><td>1,466</td><td>Symfony HttpClient (Curl)</td><td>sec-ch-ua-mobile: ?0</td><td><code>curl</code></td></tr>
          <tr><td>1,442</td><td>Cloud-CDN-Google (GFE/2.0)</td><td>sec-ch-ua-mobile: ?0</td><td><code>-Google</code></td></tr>
          <tr><td>1,349</td><td>Mozilla/5.0 (Macintosh; Intel Mac OS X 10_14) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/12.0 Safari/605.1.15 DeepDyve (www.deepdyve.com/DDBot)</td><td>sec-ch-ua: "DDBot", sec-ch-ua-mobile: ?1, sec-ch-ua-platform: "Mac OS X"</td><td><code>bot</code></td></tr>
        </tbody>
      </table>
    </div>
    <p class="bot-email__note">… the email continues with the remaining rejected visitors and the <strong>Accepted User Agents</strong> section.</p>
  </div>
</div>

## Good to know

- **One report per day.** Each day's report is sent once. If delivery fails, it is not sent again automatically, so nobody receives duplicates.
- **Only the bot list is part of OPERAS Metrics.** It covers all access logs from all sources. The firewall and Cloud Armor are Paradigm's own hosting infrastructure and only protect Paradigm-hosted websites.
- **Not 100% accurate.** New bots and AI agents appear all the time, and some disguise themselves as normal browsers. That is why the daily review matters: it keeps the bot list up to date.
