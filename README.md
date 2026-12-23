# Email Spam Test: How to Check If Your Emails Land in Spam, and What Actually Fixes It

If you're reading this, you probably suspect something: opens dropped, a client said your email went to spam, or you're about to launch a campaign and don't want to find out from silence. An email spam test is how you find out before your subscribers do. But there's a catch most guides skip: "spam test" means two completely different things, and running the wrong one tells you almost nothing about where your mail actually lands.

This guide covers both — what each type measures, what a score actually means, the failures that send mail to spam in the first place, which free tools are genuinely useful, and when it's worth paying for a placement test like [👉 MailReach's email spam test](https://mailreach.co?fpr=li-9056d2), which sends your email to dozens of real Gmail and Outlook mailboxes instead of analyzing one copy.

## The two kinds of spam test (and why results differ)

**A single-address test** gives you a one-time email address, you send your message to it, and a tool dissects the copy it receives: authentication records, headers, blocklists, content. It tells you what's technically wrong with the email. It does *not* tell you which folder the mail lands in for a real recipient.

**A seedlist placement test** does the second thing. You send one email to a list of real mailboxes (MailReach uses 30+ Gmail and Outlook addresses), a tracking snippet identifies your message in each one, and you see the actual placement — inbox, promotions tab, or spam — per mailbox.

The distinction matters because Gmail and Outlook don't filter the same way. It's entirely possible to land 100% inbox on professional inboxes (Google Workspace, Microsoft 365) while landing in spam on personal ones like Gmail.com or Outlook.com, because the big providers treat business mail sent to private inboxes as suspicious. A single-address test will never surface that split. MailReach reports it explicitly as separate B2B and B2C scores.

Also worth setting expectations: no test guarantees the inbox. Gmail and Outlook weigh domain and IP history, complaint rates, and how recipients engage with your mail. A brand-new domain needs warming up regardless of how clean the test report is.

## Why emails land in spam — check these first

Most spam placement traces back to something visible in the message headers. These are the failures that come up again and again:

- **No DMARC policy.** Since February 2024, Gmail and Yahoo require DMARC from bulk senders and reject more mail without it. In one common scoring system, a failed DMARC check alone costs 3 points out of 10 — the heaviest penalty of any single check.
- **No alignment.** SPF and DKIM pass, but for your ESP's domain instead of yours, so DMARC still fails. The fix is a DKIM signature with d= set to your own domain.
- **No DKIM signature at all.** Nothing proves the email came from your domain. Costs 2 points in most scoring.
- **A blocklisted sending IP.** Common on shared hosting, where someone else's mail got the IP listed. A listing typically costs 2 points.
- **Failed SPF.** Whether the sending IP is authorized for your Return-Path domain. Costs 1.5 points. (By standard, SPF is checked against the Return-Path, not the From address — many free testers get this wrong and show a false failure.)
- **PHP mail from a web host.** If your WordPress site sends through the host's shared mail server, your domain doesn't vouch for it and DKIM usually fails. This is the single most common reason WordPress emails go to spam.
- **Missing one-click unsubscribe.** Without List-Unsubscribe headers, recipients click "Report spam" instead of unsubscribing — and complaints damage your domain reputation more than almost anything else.
- **Content issues.** URL shorteners like bit.ly (they hide the real destination from filters), image-only emails, spam trigger phrases, all-caps subjects, no plain-text part, oversized messages. Individually these cost half a point to a point, and they add up.

The good news: the top four are all fixable in DNS and your sending setup, usually in an afternoon.

## How to run a spam test in three steps

Every serious tool follows the same flow, whether free or paid:

1. **Get the test target.** A one-time address (free tools) or a seedlist plus a tracking snippet to embed in the email body (MailReach).
2. **Send a real email.** Use your actual sending tool and the actual content — a password reset, a campaign draft, a WooCommerce order email. Testing under different conditions than your real campaign gives you numbers that don't transfer. Test emails that carry nothing private, like a password reset you requested yourself.
3. **Read the report and work top-down.** Fix the biggest point-loss first, retest after each change. Fixes at the top of the list are usually worth several times more than the ones below.

## How to read a spam score (the scales are not comparable)

Scores come on different scales depending on the tool:

- **Out of 10** (SendWP, MailPeek, Bulko): 8.5+ means filters have little to hold against the email; 6–8 needs work; under 6 is likely spam. MailPeek uses slightly different bands (9+ excellent, below 5 likely spam).
- **0–100** (Unspam, MailReach): 0–49 is high risk. Note that Unspam flags high risk regardless of the number if core authentication fails, because a failed SPF, DKIM, or DMARC check alone can send mail to spam.

Treat every score as a guide, not a promise. Where the email actually lands is decided by the receiving provider, and it weighs reputation and engagement on top of everything the test can see.

## Free spam test tools: what each one actually does

If you just need to find out what's broken, several free tools do a genuinely good job. No affiliate links here — these are for information only.

**Bulko** runs 13 checks against 9 blocklists (IP blocklists including Spamhaus ZEN, Barracuda, SpamCop, PSBL, Mailspike, UCEPROTECT; domain blocklists including Spamhaus DBL, SURBL, URIBL), verifies SPF against the correct Return-Path domain, and gives fix tips per issue. No signup, up to 20 tests per hour, report link stays private for 30 days.

**SendWP** is built for WordPress. You send a password reset or a plugin test email to a one-time address and get a score out of 10 with each point loss itemized (DMARC −3, DKIM −2, blocklist −2, SPF −1.5, PHP mail −1). Five test addresses per hour, no signup.

**Unspam** scores 0–100, runs an inbox placement test across providers, and offers automated scheduled tests with alerts. Creating an account gets you daily free spam tests plus monthly allowances of previews, heatmaps, and placement tests.

**MailPeek** is the most generous free option: no signup, no daily limit, one-time address valid an hour, score out of 10 with plain-English explanations, email deleted within the hour.

If you run a WordPress site or you're diagnosing a one-off problem, start free. You'll likely find the answer is "fix DMARC and DKIM," and no paid tool changes that.

## When it's worth paying for a placement test

A free tool tells you your DMARC failed. It can't tell you that your email lands in the promotions tab for Gmail users and spam for Outlook.com users — which is exactly what decides whether a campaign works. That's the gap a seedlist test fills, and where [👉 MailReach](https://mailreach.co?fpr=li-9056d2) is built differently from the tools above.

Instead of forwarding your test email from one inbox (which biases the result), MailReach has you send the email yourself to a provided list of inboxes with a code snippet in the body. That keeps the sending path identical to your real campaign. The test then reports:

- **Placement** across 30+ Gmail and Outlook mailboxes — inbox, categories, or spam, per mailbox
- **Separate B2B and B2C scores** (Google Workspace/Microsoft 365 vs Gmail.com/Outlook.com/Hotmail)
- **Authentication checks** for SPF, DKIM, and DMARC
- **Blacklist hits** on your sending IP and on links inside the email
- **Content analysis** — spam words, HTML complexity, image-to-text ratio, insecure or broken links, attachments, tracking pixels
- **Reverse DNS, domain age, and DNS records** including SPF, DKIM, DMARC, and MX

Two features make it more than a one-off checker. **Automated spam tests** run on a schedule you pick — before every campaign, or on fixed days — and push alerts to Slack or your app via webhooks when placement or score slips, so you hear about a problem before customer complaints do. There's also an **API** for running tests from code: create a test, send to the returned seedlist, poll for a 0–100 score with per-mailbox placement as JSON. Failed tests don't consume credits.

The free tier is real: you can run the spam checker free up to 3 times per 24 hours without paying anything, which is enough to see whether it catches something your free tool missed. G2 reviewers rate MailReach 4.6/5 across 45 reviews, and its warmup network claims 30,000+ accounts. Fair warnings from the same reviews: there's no free warmup trial (the spam checker free tests are the only way to try before buying), and several reviewers flag that per-mailbox warmup pricing adds up quickly at scale.

## MailReach pricing: every plan on the official page

MailReach sells two things: the **All-In-One** plan (email warmup plus the spam tester, priced per connected mailbox) and standalone **spam test credits**. Every All-In-One plan includes at least 20 spam test credits — which the pricing slider shows at $0/month on top of warmup.

| Plan | Price | Billing period | What's included | Where to buy |
| --- | --- | --- | --- | --- |
| All-In-One, 1–5 mailboxes | $25 per mailbox | Monthly ($20 annual, ~20% off) | Warmup + 20 spam test credits + Co-Pilot + health checks | [ Start with MailReach](https://mailreach.co?fpr=li-9056d2) |
| All-In-One, 6–20 mailboxes | $19.50 per mailbox | Monthly (~$15.60 annual) | Same features, lower per-mailbox rate | [ Start with MailReach](https://mailreach.co?fpr=li-9056d2) |
| All-In-One, 21–50 mailboxes | $18 per mailbox | Monthly (~$14.40 annual) | Same features | [ Start with MailReach](https://mailreach.co?fpr=li-9056d2) |
| All-In-One, 50+ mailboxes | Custom quote | Custom | Priority support, custom terms | [ Contact MailReach](https://mailreach.co?fpr=li-9056d2) |
| Spam Tester credits (add-on or standalone) | 200 credits: $210/month (~$1.05 per test); slider stops at 20, 50, 100, 200, 300, 500, 1,000, 1,500, 2,000, 3,000, 5,000, 10,000+ | Monthly | One credit = one placement test with a full report; unused if a test fails to collect results | [ Get spam test credits](https://mailreach.co?fpr=li-9056d2) |

Two notes before you check out. The live pricing page is a slider, so confirm the final rate at checkout rather than trusting any third-party screenshot. And on the standalone Spam Tester entry price, MailReach's own blog posts disagree with each other — one says it starts at $15/month, another says $19.50 for 20 credits — so if you only want placement testing without warmup, verify the current number on the pricing page. MailReach's API carries no extra cost beyond the credits.

For context on what you're comparing against: Saleshandy's comparison lists MailReach's inbox placement testing starting around $54/month, which lines up with roughly 50 credits a month at credit pricing.

## Quick answers

**Is an email spam test free?** Yes, if you use the free single-address tools above, or MailReach's checker within its 3 tests per 24 hours. Seedlist placement testing across 30+ mailboxes is a paid feature.

**How often should I run one?** Every time you change the email content (wording, links, images) or the sending setup (tool, IP, domain, tracking domain). Sending from different countries doesn't require separate tests. For campaigns, a test before every send is the standard recommendation.

**I have a great score but mail still lands in spam. What now?** The usual suspects are reputation and engagement rather than the message: past blacklisting, spam complaints, a previously flagged IP, or recipients ignoring your mail long enough that providers learn to filter it. MailReach's own advice for this case: run a second test with a plain two-sentence email sent without your sending tool. If that scores well, the problem is your tool's sending path (IP, tracking domain) or your content, not your domain.

**What score is good?** On a 10-point scale, 8.5 or higher. On 0–100 scales, aim high but remember the B2B/B2C split — a 95 on business inboxes and 60 on personal ones is a common and important pattern to know about.

**Do tools store my test email?** Policies vary. MailPeek deletes within an hour; SendWP drops pasted emails immediately and keeps only a score card for 24 hours; Bulko keeps headers and the start of the text for 30 days; MailReach stores test emails because the placement reports depend on finding your message in each seedlist inbox. Either way, test with content that has nothing private in it.

## Where that leaves you

If your problem is a WordPress site mailing through PHP or a missing DMARC record, a free tool finds it in five minutes and the fix is DNS work, not a subscription. If you send campaigns at any volume — cold outreach, newsletters, transactional mail — the question "is my email technically clean" stops being enough, and "where does it actually land, for which inbox type, this week" is the one worth paying to answer. MailReach's free 3-tests-a-day checker is the cheapest way to find out whether the seedlist view changes your picture; if it does, the credit plans scale from 20 to 10,000+ tests. Start here: [👉 MailReach email spam test](https://mailreach.co?fpr=li-9056d2).
