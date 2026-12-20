---
title: "The Advisory Said Crash. I Measured a Slowdown."
date: 2026-12-20 10:00:00 +0200
categories: [Web Security, Methodology]
tags: [cve-triage, dos, multipart, api-security, pentesting, methodology]
toc: true
---

![A framework advisory claims a few megabytes of multipart parts crash the server. Measured on a real API: auth ran before the parser on most routes, one million parts cost about ten seconds of server work with no crash, and p95 latency rose from about 120 ms to about 950 ms with zero failed requests. A CVE is a claim; a finding is a measurement](/assets/img/advisory-said-crash.webp)

Okay so let's be honest: when a High CVE lands on a dependency you are running, the easiest thing in the world is to paste the advisory into a ticket and call it a finding.

I almost did exactly that this month. A popular Node.js web framework published an advisory for its multipart upload handling. The claim: a request of a few megabytes, packed with thousands of tiny parts, makes the server allocate memory until the process runs out of heap and dies. CVSS 7.5. No privileges required. Every service on the API I was testing ran an affected version.

Instead of filing it, I spent a day trying to make it true. It was not true. Not in the way the advisory said, anyway. This post is about how I measured that, and why the measuring is the whole job.

## 𓂀 The mental model: a CVE is a hypothesis

An advisory describes what *can* happen in the library, under the library author's assumptions. Your system is not the library. Between the advisory and your users sit a reverse proxy, a rate limiter, an auth guard, the framework's own defaults, and whatever limits your developers configured.

So I treat every dependency CVE as a hypothesis with three questions:

1. **Is the vulnerable code reachable?** By whom, before which checks?
2. **What is the real cost of one request?** Measured, not assumed.
3. **Where does it break?** Or, if I cannot make it break, what stopped me?

A finding needs all three. "The version is affected" answers none of them.

## Step 1: measure the edge before you attack anything

Before sending a single malicious request, I measured every ceiling between me and the parser. Every later number gets read against these, so they come first.

- **Body size at the proxy.** A 16 MB `Content-Length` body went through. So did a 52 MB chunked body. The proxy was not the control.
- **The app's own file-size limit.** A 16 MB file part came back `413 File too large`. That one is real, but it limits *files*, not *parts*.
- **The rate limiter.** Every response carried `x-ratelimit-limit: 100`. Request 101 in a minute got `429` with a `Retry-After` counting down. Per route, per client IP, fixed window. Any flood hits this first.
- **Parser defaults that still hold.** A field value over 1 MB was rejected. A part with more than 2,000 header lines was rejected. The configured limits only set `fileSize`, but the parser's built-in caps were still working.

That last point narrowed the whole advisory down to one missing limit: the **number of parts**. Everything else had a ceiling.

## Step 2: ask who reaches the parser

This is the step that killed most of the attack surface.

The app had 25 upload routes. On 24 of them, the authentication guard ran **before** the upload interceptor. I sent the same 6 MB, 100,000-part body with no token, and then with a garbage token:

```
no Authorization header      ->  401   (body never parsed)
Authorization: <role> a.b.c  ->  401   (body never parsed)
```

The baseline latency did not move. The server read the headers, rejected the request, and never looked at the body. The advisory's "no privileges required" was simply not true for those 24 routes.

The 25th route was a public signup endpoint that accepts a profile photo. No guard, so the parser runs for anyone. That is where the real exposure was, and that is where I spent the rest of the day.

**Lesson:** middleware order is a security control. "Unauthenticated" in an advisory means "unauthenticated *to the library*", not to your app.

## Step 3: scale until it breaks, or until you run out of road

I built requests with more and more parts and sent them one at a time to an authenticated upload route, so I could see the pure parser cost:

| Parts | Body | Server work after last byte |
|---|---|---|
| 10,000 | 0.6 MB | under 1 s total |
| 100,000 | 6.4 MB | 1.7 s |
| 300,000 | 19.4 MB | 4.0 s |
| 1,000,000 | 64.9 MB | 10.4 s |

Every one came back as a normal `400` from the handler ("file is required"). The parser consumed the whole body, then the app complained the file was missing. No crash. No 5xx. No restart. At one million parts the heap was fine.

The cost was **linear in bytes**, about a quarter of a second of server time per megabyte. That linearity is why "a few megabytes" did not hold here. Six megabytes buys you under two seconds of one event-loop slot. That is a cost, not a kill.

## Step 4: keep a baseline probe running the whole time

"It felt slow" is not evidence. While every test ran, a second script sent one cheap `GET` per second and recorded the latency. That turns a feeling into p50, p95 and max.

Here is the minimal version. Point it only at a system you are authorized to test:

```python
import time, statistics, requests

URL = "https://lab.example.test/health"   # your authorized lab target
samples = []
end = time.time() + 120
while time.time() < end:
    t0 = time.perf_counter()
    try:
        r = requests.get(URL, timeout=10)
        code = r.status_code
    except requests.RequestException as e:
        code = type(e).__name__
    ms = (time.perf_counter() - t0) * 1000
    samples.append(ms)
    print(f"{time.strftime('%H:%M:%S')} {code} {ms:.0f} ms")
    time.sleep(1)

samples.sort()
p95 = samples[int(len(samples) * 0.95) - 1]
print(f"median {statistics.median(samples):.0f} ms  p95 {p95:.0f} ms  max {samples[-1]:.0f} ms")
```

And a generator for the many-parts body:

```python
def many_parts(n, boundary="----x"):
    chunks = [f'--{boundary}\r\nContent-Disposition: form-data; name="f{i}"\r\n\r\nx\r\n'
              for i in range(n)]
    chunks.append(f"--{boundary}--\r\n")
    return "".join(chunks).encode(), f"multipart/form-data; boundary={boundary}"
```

With the probe running, the concurrent test looked like this:

- 5, 10, then 20 parallel 100,000-part requests on an authenticated route: baseline p95 went from about 120 ms to about 950 ms. Median moved under 10 percent. Zero failed requests.
- 12 parallel 150,000-part requests on the **public** route, no token: p95 hit 1.6 s, one sample 4.4 s. Still zero failures, full recovery within 40 seconds.

I also threw about 49,000 aborted uploads at the server over ten minutes, plus a battery of malformed multipart shapes. The baseline did not notice.

## 𖤍 Step 5: write down what you could not prove

This part matters as much as the numbers.

- My uplink capped at about 4.6 MB/s. A bigger pipe could push harder. I did not find where the box breaks; I found that I could not break it from here.
- I could not see server memory or restarts from outside. I inferred "no restart" from an unbroken once-per-second probe, which is strong, but it is inference.
- Aborted uploads give no status code, so that leg is proven only by the baseline, not by server answers.

If you skip this section, your report claims more than you measured.

## 𓅉 The verdict

Real, but small. One public route lets an anonymous caller buy a few seconds of event-loop time per request and push tail latency up for everyone else. No crash, no outage, no data. It went into the report as an upgrade line on an existing dependency ticket and a recommendation to cap the number of parts, not as a new High.

The fix is still worth doing: set a `parts` limit in the upload configuration, and move public uploads behind something that costs the caller a step (a verified phone, a captcha, a separate upload endpoint with tight limits). But the severity follows the measurement, not the advisory.

## 𓅃 The takeaway

A CVE is a claim about a library. A finding is a measurement on your system. Reachability is step one. Measured impact is the finding. And when you cannot make the impact happen, say so, with the numbers, and say what stopped you.

There is a mirror image of this lesson, too: sometimes grep says "we never call the vulnerable function" and the framework calls it for you, by default, before your code runs. Same discipline, opposite direction. That one is next.

𓅃 *Stay curious, stay paranoid.*
