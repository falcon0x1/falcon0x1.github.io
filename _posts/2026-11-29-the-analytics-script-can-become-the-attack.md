---
title: "The Analytics Script You Added Can Become the Attack"
date: 2026-11-29 09:00:00 +0200
categories: [Web Security, Supply Chain]
tags: [third-party-scripts, csp, sri, watering-hole, mobile, n-day, appsec, defense]
toc: true
---

![A third-party analytics script is tampered with and pushes exploits to iPhone and Android visitors. Sekoia linked it to APT29 with moderate-to-high confidence, and the flaws were already patched. Two lessons: a third-party script inherits your site's trust, and a patch only counts once installed. Inventory scripts, enforce CSP and SRI, and update staff phones](/assets/img/analytics-script-attack.webp)

## 𓂀 You never wrote that script. Your visitors still run it.

Think about the last "just add this snippet" request on a website. Analytics. A chat widget. A heatmap tool. Someone pasted one line into the page template and moved on.

That line makes a promise: **whatever this other company serves tomorrow, my visitors will run it with my site's trust.**

Most of the time that is fine. This month it was not.

## 𓅃 What was reported

Sekoia published research on 2026-11-04 (covered by [Help Net Security](https://helpnetsecurity.com/2026/11/04/apt29-watering-hole-mobile-devices-n-day-exploits) and [Dark Reading](https://www.darkreading.com/mobile-security/apt29-watering-holes-target-mobile-users)). In short:

- A web analytics script was tampered with for about a week, so every site that loaded it also loaded attacker code.
- The injected code fingerprinted each visitor's device and browser, then decided whether to send exploit code.
- The exploits targeted **iPhone and Android** visitors.
- Every exploit chain used **flaws that were already patched**. They worked only on people who had not updated.

Two honest caveats before you repeat this:

- Sekoia ties it to the Russian group APT29 with **moderate-to-high confidence**. That is an assessment, not proof.
- The reports do not give a confirmed number of infected phones.

The technique is the lesson, not the name of the group.

## 𓆲 Two lessons hiding in one incident

### Lesson 1: a third-party script is part of your site

When your page loads `<script src="https://other-company.example/tracker.js">`, that file runs inside your page. It can read what your page can read. It can redirect your visitors. It can load more code.

Your security review covered your code. Nobody reviewed that file, and it can change **without you changing anything**.

### Lesson 2: "patched" only counts once it is installed

A vendor shipping a fix does not protect anyone. The fix protects a phone only after that phone installs it. Attackers know this. Old, public flaws are cheap to use and still work on a large number of devices.

So the exploit did not need to be new. It only needed the right visitor on an old version.

## 𓅃 The mental model: whose code runs on my page?

> your page = your code + every script you point to + whatever those scripts load next

Draw that chain for your own site. The last item is the one nobody owns.

## 𓂀 Step 1: list what actually loads

Do not trust the tag manager list. Look at what the browser really loads.

Open your site, open DevTools, go to **Network**, filter by **JS**, and sort by domain. Every domain that is not yours is a third party. For a quick list from the console:

```javascript
// third-party script domains on this page
[...new Set(
  performance.getEntriesByType('resource')
    .filter(r => r.initiatorType === 'script')
    .map(r => new URL(r.name).hostname)
    .filter(h => h !== location.hostname)
)];
```

Then ask, for each domain: who asked for this, who owns it, and do we still use it? Old scripts that nobody uses are the easiest to forget.

## 𓅉 Step 2: shrink what a bad script can do

1. **Remove what you do not need.** The safest script is the one that is not there.
2. **Use a strict Content Security Policy (CSP).** List which domains may serve scripts, and which servers a script may talk to. A tampered script that tries to load code from a new place gets blocked.
3. **Use Subresource Integrity (SRI) for scripts that never change.** The browser checks a hash of the file and refuses it if it differs.

```html
<script src="https://cdn.example.com/lib.js"
        integrity="sha384-BASE64HASHHERE"
        crossorigin="anonymous"></script>
```

SRI has a limit you must know. Analytics and tracking scripts usually **change often**, so you cannot pin them to one hash. For those, CSP and removing what you do not need matter more.

4. **Self-host where you can.** A copy you host and version is a copy that cannot change behind your back.
5. **Give one person the job of approving new scripts.** If anyone with page access can add a script, you have no owner.

## 𓅉 Step 3: do not forget the visitors

Remember Lesson 2. The site fix limits what a bad script can load. It does not fix an old phone.

For your own staff, push OS and browser updates and set a deadline. Phones are the devices people forget when they list what needs patching.

## 𖤍 For the managers reading this

You do not need to read a script. Ask your team three questions:

- **"Which third-party scripts load on our public pages right now?"** If nobody can answer, that is the finding.
- **"Who approves a new one?"** If the answer is "whoever has access", you have no owner.
- **"How fast do company phones get updated?"** An old patch you never installed is the same as no patch.

None of this needs a budget. It needs a list and one owner.

## 𓅃 The takeaway

Your site is not only your code. It is every script you point to and every script they load. **Know what runs, limit what it can do, and treat "patched" as a to-do that is finished only when it is installed.**

𓅃 *Stay curious, stay paranoid.*
