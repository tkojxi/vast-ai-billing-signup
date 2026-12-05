# Vast.ai Sign Up: Do You Need a Credit Card, What's the Minimum Deposit, and How Fast Can You Launch a GPU? (Plus the Charges That Keep Running After You Stop)

Vast.ai sign up takes about five minutes and costs $5 to start. You need a credit card or a crypto payment, there is no free trial, and you cannot rent a single machine until you click the verification link in your email. The deposit is prepaid credit, not a subscription, and the GPU itself is billed by the second while the instance runs.

This guide covers the four-step signup, the real prices behind the cheapest cards on the marketplace, the difference between on-demand, interruptible and reserved billing, and the charges that continue after you hit Stop. Most of the surprises on a first Vast.ai bill come from storage and bandwidth, not from the GPU.

## The short version if you just want a machine running today

> Deposit **$5** by card (Stripe) or crypto (BitPay, Crypto.com). Verify your email first, or the Rent button won't work for you. Pick the cheapest card that fits your model, run it on-demand, and **Delete** the instance when you're done rather than stopping it. At $0.053/h for an RTX 3060 on-demand, $5 buys roughly 94 GPU-hours; on an RTX 4090 at $0.347/h it's closer to 14 hours (my arithmetic on verified hourly rates, not a quoted figure).

👉 [Create your Vast.ai account and add the $5 minimum](https://cloud.vast.ai/?ref_id=893641)

## Vast.ai has no packages, and that changes how you budget

Vast.ai is a GPU cloud marketplace. Hosts list their own machines and set their own rates, so the same RTX 4090 can carry a different price depending on which host you rent from. There is no price list and no tier called "Pro" or "Starter" to compare. What you choose instead is a GPU model, a billing type, and a host.

Three things get billed separately, and the host sets all three:

- **GPU**, per second, only while the instance is running
- **Storage**, per GB, for as long as the instance exists, including while it's stopped
- **Bandwidth**, per byte, for uploads and downloads

Hover over the price on any offer card before you rent and you'll see the split. The table below shows only the GPU portion, which is why a $0.053/h card can still cost you more than $0.053/h in practice.

### What the cheap end of the marketplace looks like

The figures come from third-party tracking of live listings on 3 December 2026, 14:58 UTC, covering verified machines that were free at that moment. They are GPU-only rates and are not Vast.ai's official pricing. Listings change hourly, and the number on the offer card at checkout is the one you pay.

| GPU | On-demand from | Interruptible from | 30 days on-demand | Rent |
| --- | --- | --- | --- | --- |
| RTX 4090 | $0.347/h | $0.087/h | $249.62 | [Rent](https://cloud.vast.ai/create/?ref_id=893641) |
| RTX 5090 | $0.427/h | $0.236/h | $307.22 | [Rent](https://cloud.vast.ai/create/?ref_id=893641) |
| RTX 5060 Ti | $0.079/h | $0.064/h | $56.66 | [Rent](https://cloud.vast.ai/create/?ref_id=893641) |
| RTX 3090 | $0.147/h | $0.092/h | $106.13 | [Rent](https://cloud.vast.ai/create/?ref_id=893641) |
| RTX 5070 Ti | $0.151/h | $0.111/h | $108.50 | [Rent](https://cloud.vast.ai/create/?ref_id=893641) |
| RTX 5080 | $0.187/h | $0.110/h | $134.42 | [Rent](https://cloud.vast.ai/create/?ref_id=893641) |
| RTX 3060 | $0.053/h | $0.040/h | $38.38 | [Rent](https://cloud.vast.ai/create/?ref_id=893641) |
| RTX PRO 6000 S | $1.333/h | $0.467/h | $959.98 | [Rent](https://cloud.vast.ai/create/?ref_id=893641) |
| RTX PRO 5000 | $0.600/h | $0.160/h | $432.00 | [Rent](https://cloud.vast.ai/create/?ref_id=893641) |
| RTX PRO 6000 Max-Q | $0.800/h | $0.467/h | $576.00 | [Rent](https://cloud.vast.ai/create/?ref_id=893641) |
| RTX 4060 Ti | $0.077/h | $0.040/h | $55.66 | [Rent](https://cloud.vast.ai/create/?ref_id=893641) |
| RTX PRO 6000 WS | $1.133/h | $0.467/h | $815.98 | [Rent](https://cloud.vast.ai/create/?ref_id=893641) |

Those twelve cards are a sample. The marketplace listed 99 GPU models at the time of that read. The "interruptible" column is the lowest minimum bid, not a fixed price, and a bid only holds the machine while nobody bids higher.

## Signing up in four steps, one of which is a hard gate

The official quickstart lists the flow as sign up, add credit, pick a template, rent. In practice the second step is where people get stuck, because a fresh account can't rent anything until the email is verified.

**1. Create the account and verify your email.** The verification link arrives at the address you registered with. Check spam before you assume it failed; you can resend it from Settings → Resend Verification Email at any time. Until that link is clicked, both renting a machine and creating a team are blocked. This is the single most common reason a new account sees no working Rent button.

**2. Add credit.** The minimum deposit is $5. Card payments run through Stripe; crypto runs through BitPay and Crypto.com. The marketing page says PayPal is coming soon, but it isn't live, so don't plan around it. Credit is prepaid: you spend down a balance rather than being invoiced at the end of the month.

**3. Choose a template and a machine.** Templates cover the usual setups (PyTorch, TensorFlow, ComfyUI and similar), and you can also supply your own Docker image and tag. On the search page you filter by GPU model and count, GPU RAM, system RAM, CPU count, network speed and price. Every rented machine runs a Linux Docker image. Windows isn't available on the host side, though Windows, Linux and macOS all work as clients.

**4. Launch and wait.** Cached images start in seconds. A fresh pull can take anywhere from 10 to 60 minutes, which is worth knowing before you assume the instance is broken.

## On-demand, interruptible or reserved

Vast.ai prices the same GPU three ways, and picking the wrong one is the difference between a $0.09/h and a $0.35/h RTX 4090.

| Type | How the price works | Can it be interrupted? | Fits |
| --- | --- | --- | --- |
| On-demand | Fixed rate set by the host | No | Jobs that must keep running |
| Interruptible | You place a bid, often 50%+ below on-demand | Yes, if outbid or rented on-demand | Jobs that checkpoint regularly |
| Reserved | Prepay for a discount of up to 50% | No | One instance for weeks or months |

Interruptible is the cheapest route and the one that punishes sloppy code. If your training script doesn't save checkpoints, an interruption throws away everything since the last save. For anything under an hour, the saving usually isn't worth the setup.

Reserved has a quirk that trips people up. You cannot rent a reserved instance directly from search. You rent on-demand first, then prepay from that instance's card on the Instances page. The prepaid credit is locked to that one instance and can't be moved to another host. Cancelling early means Vast.ai reclaims the discount you've already used plus a 5% fee and refunds the remainder; adding small amounts mid-term recalculates the discount and can leave you with a worse rate than you started with. Confirm the current terms on the prepay screen before committing, since this is policy detail rather than something the quickstart spells out.

## The charges that keep running after you stop

This is where first bills go wrong.

**Stop doesn't stop billing.** Stop releases the GPU, so the per-second GPU charge ends, but your disk stays on the host's machine and storage keeps accruing. Delete is the only action that ends all charges. If you're done with the work, delete the instance, and move any data you need first.

**Disk size is fixed at creation.** You pick a disk size when you create the instance and you cannot grow it later. Run out of space and your only option is a new instance with a larger disk, which means re-downloading your environment. Allocate more than you think you need.

**Bandwidth is billed per byte and varies wildly between hosts.** Pulling a 70B model or a large dataset can cost more than the GPU time it took to train on it. Check the per-TB rate on the offer card before you start a big download.

**A zero balance stops everything.** When your balance hits zero, running instances stop automatically. If a card is on file, Vast.ai charges it to cover the negative balance and your data survives. Without a card, the instances and their data are eventually deleted. For long runs, enable autobilling on the billing page and set the auto-charge threshold above your average daily spend. Add a low-balance email alert at a slightly lower threshold as a backup, so you hear about it if the auto-charge fails. Autobilling requires a credit card; crypto-only accounts don't get it.

👉 [Start with $5, run one hour, and see the real cost before committing](https://cloud.vast.ai/create/?ref_id=893641)

## Jupyter or SSH, and the certificate most guides skip

Both connection methods work from Windows, Linux and macOS. Jupyter is the friendlier option if you're not comfortable with a Linux shell; SSH needs a key pair and some command-line fluency.

For SSH, generate a key locally with `ssh-keygen -t rsa`, then copy the contents of `~/.ssh/id_rsa.pub` into the Keys page or account settings. The default connection routes through a proxy, which works even on hosts with no open ports but is slower. Ticking "Use direct SSH connection" gives you faster uploads and downloads, at the cost of filtering out every machine without an open port, so your pool of rentable hosts shrinks.

Jupyter has a sharper edge. If you don't install the TLS certificate Vast.ai provides, Windows and Linux browsers show a "Your connection is not private" warning that you can click through each time. On macOS, browsers block Jupyter outright until you install and trust the certificate in Keychain Access. No certificate, no connection, and the error doesn't explain itself. Install it once and the warning is gone for good.

👉 [Pick a template and launch your first instance](https://cloud.vast.ai/templates/?ref_id=893641)

## Who shouldn't sign up for Vast.ai

**You need to run a Windows program.** Rented machines are Linux Docker only. No exceptions, no workaround.

**You want a free tier or a trial before paying.** Vast.ai doesn't offer one. The official position is that testing an instance costs pennies, which is true at $0.05/h but still means funding the account first.

**You want a managed environment with a support line.** Hosts are independent operators. Prices, reliability and network quality differ from machine to machine, and choosing well is part of the job. If you'd rather not evaluate hosts, a managed provider will cost more and ask less of you.

**You need a long-running single machine but don't want to prepay.** Reserved is the discount mechanism for that use case, and it requires locking money to one instance.

## FAQ

**Does Vast.ai have a free trial?** No. The official answer is "Not currently."

**Do I need a credit card?** Yes, for the card route, with a $5 minimum. Crypto through BitPay and Crypto.com is also accepted. PayPal is announced but not live.

**Why am I still charged when my instance is stopped?** Stopping ends GPU billing only. Storage stays billed until you delete the instance.

**Can I get a refund?** Not for credit you've already spent. Unspent credit is refundable in most cases if you ask through the website chat.

**Is billing per hour or per second?** Prices are quoted per hour, but the GPU is billed per second while the instance runs, and your balance updates every few seconds.

**What happens when my balance reaches zero?** Running instances stop. With a card on file, Vast.ai charges it and your data stays. Without one, instances and data are eventually removed.

## How to choose, and two things to check before you pay

Match the billing type to the job. A one-off test or a short inference run: cheapest on-demand card that fits your VRAM, deleted the moment you're done. A multi-hour training job that saves checkpoints: interruptible, at roughly half the on-demand rate. Weeks on the same machine: on-demand first, then prepay reserved from the instance card, accepting that cancelling early costs you the discount plus 5%.

Before you confirm the rental, check two numbers on the offer card. The storage rate per GB, because it keeps billing while the instance sits stopped, and the bandwidth rate per TB, because one large model download can outweigh a day of GPU time. Then size the disk generously, since it's permanent.

Everything else is straightforward: verify the email, add $5, pick a template, rent, and delete when finished.

👉 [Open the Vast.ai console and fund your account with $5](https://cloud.vast.ai/?ref_id=893641)
