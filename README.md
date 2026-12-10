# gety.ai Lifetime License: What It Costs, How It Compares to a Subscription, and Can You Still Get a Refund? (All Plans in One Table)

A Gety lifetime license is one payment for permanent use of the desktop app, and it carries the same features and the same future updates as a paid subscription. The payment method is the only difference. Pro on yearly billing costs $6 per month, or $72 a year, and the lifetime license is listed at $169 as a one-time purchase, so the buyout overtakes the yearly subscription at roughly two and a third years.

Two details decide more purchases than the price does. The 7-day money-back guarantee covers new users on their first purchase only, and Gety's terms single out a move "from a subscription to the lifetime plan" as a change that doesn't qualify for a refund. Both come from the terms of service in force since October 31, 2026.

> **Quick pick**
> - Still working out whether Gety can find your files at all: stay on Free. The whole-disk index is what you're testing.
> - Ready to use it now, unsure what your setup looks like in three years: Pro yearly, $72.
> - Already confident you'll be on the same machine for years: lifetime, paid once.
>
> 👉 [See Gety's plans and the current lifetime price](https://gety.ai/?via=li-wen)

## All Gety plans, side by side

Gety sells four options: a free tier, Pro billed monthly, Pro billed yearly, and the lifetime license. The three paid options run the same feature set; what changes is how often money leaves your account.

| Plan | What you get | Price | Billing | Get it |
| --- | --- | --- | --- | --- |
| Free | Local file search, semantic search, OCR for images and PDFs, basic AI integrations, monthly API quota | $0 | — | [Download Gety and test the index](https://gety.ai/?via=li-wen) |
| Pro, monthly | Unlimited file search, unlimited AI integrations, connectors (Beta), advanced multimodal understanding (listed as "soon") | Shown at checkout | Recurring monthly | [See the monthly option](https://gety.ai/?via=li-wen) |
| Pro, yearly | Same as monthly | **$6/month, billed yearly ($72/year)** | Recurring annually | [Start Pro with yearly billing](https://gety.ai/?via=li-wen) |
| Lifetime | Same features and future updates as Pro | **$169 one-time** (listed at the time of writing) | One payment | [Buy the lifetime license](https://gety.ai/?via=li-wen) |

Gety states that prices may change over time. Checkout is the authoritative number, and the $169 figure is what the pricing page showed when this was put together. The monthly price isn't published in the materials I could verify, so treat the checkout page as the source for that one.

## Lifetime vs yearly: run the numbers before you commit

At $169 against $72 a year, the lifetime license pays for itself after about 2.3 years. Three years of yearly billing comes to $216, so buying out saves around $47; five years comes to $360, and the saving grows to roughly $191. Past the three-year mark the lifetime license is cheaper by any measure, and there's nothing left to renew.

The yearly plan isn't a bad deal in the meantime. Gety's terms say price changes don't affect existing subscriptions until the next renewal, so a subscriber isn't repriced mid-term. If you're weighing flexibility against savings, $72 keeps a full year of optionality for less than half the buyout, and you can move to lifetime later. Just don't expect a refund on the subscription when you do.

👉 [Lock in the lifetime license](https://gety.ai/?via=li-wen)

## Three things that catch buyers out

**The refund window is narrower than it looks.** You get 7 days from the purchase date, by email, and only if you're a new user buying for the first time. Renewals, plan changes, and purchases by anyone who previously held an active license are excluded. After the window, payments are non-refundable except where the law requires it. If you buy a year of Pro in January and decide in March that lifetime made more sense, that's a plan change, and it isn't covered.

**Prices exclude tax.** Gety bills through Stripe and doesn't store card numbers, but the amount you see isn't the amount you pay if sales tax or VAT applies to you. Budget a little above the sticker price rather than exactly at it.

**The free plan has an API ceiling.** Gety's API documentation lists a `QUOTA_EXCEEDED` error with the note "Free plan monthly limit reached." Search itself is generous on Free, but if you wire Gety into a script or an agent that queries files on every task, you'll find the monthly cap faster than a person clicking around the app ever would. That's the clearest reason to move to Pro, and it applies whether you pay monthly, yearly, or once.

## What the license actually buys you

Gety comes from the team behind Listary and runs on macOS, Windows, and Linux as a desktop search layer over your own disk. On first launch it indexes the entire drive, reading the full text of documents, PDFs and spreadsheets, plus text inside images. Indexing takes a few minutes, and searches return in milliseconds after that. You can search while the index is still building; results fill in as it completes.

The search box updates with every keystroke, so there's no Enter key involved. Clicking a result opens a preview with the matching passage highlighted. Typing `@` narrows by file type, folder, connector, time range, or match type. When you can't recall the keyword, semantic search matches on meaning instead of exact wording, and OCR covers scans and screenshots that would otherwise be invisible to a file search.

The AI side is where the paid tiers earn their keep. Gety exposes itself through MCP, API, and CLI, so Claude, Claude Code, Cursor, and ChatGPT can search your local files directly. The documented example is Claude Cowork assembling a 7-slide presentation out of files scattered across a machine, with no manual copy-paste step.

For anyone building on it, the local REST API lives at `http://127.0.0.1:31226/api/v1/search` and authenticates with a Bearer token shaped like `sk-gety-api-xxxxx`. Each integration gets its own key, created under Settings → AI Integrations. The search endpoint takes `limit` (default 10), `semantic_search` (default true), `folders`, `update_time_filter`, and `sort_by`, and there are endpoints for pulling a document's full text, downloading the original file, and listing connectors. That's a real API for local automation, not a marketing bullet.

## The part most write-ups skip: where your data stops

Gety's terms draw a firm line, and it's worth understanding before you hand an agent the keys. Gety itself doesn't send your data to any AI provider, doesn't hold API keys for AI providers, and doesn't act as a proxy or middleman. Indexing and search stay on your machine, and files, filenames, and paths aren't uploaded to Gety's servers.

Once content leaves Gety for a tool you've authorized, that tool's terms and privacy practices govern what happens next, including whether it forwards the content to its own AI provider. You pick which tools get access. Outputs from those tools come from models Gety doesn't control and may be inaccurate or incomplete, so verification is on you.

That division matters for a lifetime purchase in particular: you're committing to a company's data handling for years, and the commitments here are narrow and specific rather than vague assurances.

## Who should not buy the lifetime license

Skip it if you only hunt for files a few times a week. Free handles instant search, semantic search, and OCR, which is most of the value for occasional use, and the AI caps won't trouble you.

Skip it if you need the same index across several machines. Gety is local-only by design, with no cloud search, so a laptop and a desktop each build their own index. Anyone who works across devices and expects shared results will be disappointed by the architecture itself, not by the plan.

Skip it if you change operating systems or tool stacks often. A $72 yearly plan absorbs that uncertainty; a $169 commitment you abandon after eight months doesn't. And if you're already on a subscription, remember the upgrade path: the switch to lifetime is legitimate, the refund on the subscription isn't.

👉 [Start with Pro yearly and decide later](https://gety.ai/?via=li-wen)

## FAQ

**Does the lifetime license include future updates?**
Yes. Gety's own FAQ states that both plans include the same features and future updates, and that payment structure is the only difference. Version upgrades aren't an extra purchase.

**Can I get my money back?**
Within 7 days of a first purchase, as a new user, by emailing support. Renewals, plan changes, and repeat buyers who previously held an active license aren't eligible.

**I'm on a subscription. Can I switch to lifetime and refund the subscription?**
No. Gety's terms name that exact scenario as a non-refundable plan change. Time the switch for the end of a billing period.

**Which systems are supported?**
macOS, Windows, and Linux.

**Do my files get uploaded?**
No. Indexing and search run entirely on your machine, and content isn't sent to Gety's servers.

**Is the free plan enough to judge the product?**
For search quality, yes. Install it, let it index the disk, and try the queries you'd actually run. The caps bite on the AI and API side, not on basic retrieval.

**What does "lifetime" mean legally?**
A perpetual license to use the software under Gety's terms, which terminates if those terms terminate. It isn't a transferable asset, and reselling or sublicensing requires written permission. Gety's terms don't publish a device cap; some third-party listings advertise three devices per license, so confirm with support if you plan to run it on several machines.

**How many years of updates am I really buying?**
The license covers updates for as long as the product exists and your terms remain in force. That's the honest limit of any buyout, and it's why the 2.3-year break-even matters more than the word "forever."

## Before you pay

Work backwards from how long you'll keep the machine. Under two years of use, Pro yearly at $72 is cheaper than $169 and leaves you free to walk away. Past three years, the lifetime license is the lower total and removes renewal from your calendar entirely. Somewhere in between, pick based on how much you dislike subscriptions rather than on arithmetic.

Then confirm two things at checkout: that this is your first Gety purchase, since the refund hinges on it, and that you're not going to want that money back after day seven. Add tax to the total you're expecting.

👉 [Check the lifetime option on Gety's site](https://gety.ai/?via=li-wen)
