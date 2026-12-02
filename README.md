# Upstream

**Every repository gets a market. Its author gets the fees.**

Upstream is a launchpad for GitHub repositories, built on [Montra](https://montramarkets.xyz) on the Elysium chain.
Anyone can launch a coin for any public repository. Part of every trade's fee is set aside, on-chain, for the person
who wrote the code.

**[upstreamgit.party](https://upstreamgit.party)**

![Upstream: every repository gets a market, its author gets the fees](https://upstreamgit.party/og.jpg)

## Why

Open source runs most of the software in the world, and most of it is unpaid. Donations and sponsorships depend on
somebody remembering to give.

Markets, on the other hand, form around attention every day, with or without anybody's permission. When one forms
around a piece of software, the people who wrote that software usually get nothing from it.

Upstream changes one thing: when a repository has a market, a fixed share of that market's trading fees flows back
to the repository's author. The money goes where the work came from. Upstream.

## How it works

1. **Anyone launches.** Paste the URL of a public GitHub repository that is not a fork. The coin opens on Montra in
   one transaction. Its name and symbol come from the repository, and a repository has one coin. The launcher may
   add an X profile and a website; the coin's page shows them as the launcher's links, not the author's.
2. **Every trade pays 3%.** Montra keeps 0.4%. The rest is split by contract: 62% for the repository's author, 38%
   for the platform. The person who launched the coin receives no fees.
3. **The author's share waits in a vault.** It is a contract on Elysium, and what it holds for each repository is
   public.
4. **The author claims.** Sign in with GitHub as the owner of the repository (or an admin of the organization that
   owns it), name a wallet, sign a message. It costs no gas. The claim takes effect after 24 hours, and from then on
   payouts arrive automatically in HYPE.
5. **The 7-day rule.** If the author does not claim within 7 days, that share of the fees goes to the platform. Each
   day's fees expire 7 to 8 days after they arrive; a claim stops the countdown on everything still waiting.

### Where the 3% goes

| | Until the coin passes Montra's LP line | After it |
|---|---|---|
| Montra | 0.40% | 0.40% |
| Liquidity providers | — | 0.50% |
| Repository author (62% of the rest) | 1.61% | about 1.30% |
| Platform (38% of the rest) | 0.99% | about 0.80% |

The fee is the same from the first trade on: a launch has no higher opening fee.

## What a coin here is, and is not

- **Unofficial until claimed.** Coins are launched by anyone, without the author's knowledge or consent. Every coin
  that has not been claimed says so: *Unofficial · not endorsed by the author*.
- **"Claimed" is not an endorsement.** It only means that someone who controls the repository on GitHub has claimed
  its fees.
- **Not a share in the project.** A coin gives no rights over the code, the repository or its maintainers.
- **Not a promise.** Prices move and can go to zero. Nothing here is investment advice.

## What you can check yourself

- The vault: [`0xC4151970Af295aBa581AD18ddE3826Faa6aec7A2`](https://upstreamgit.party/ledger) on Elysium (chain 99901).
  The 62/38 split, the 24-hour delay and the 7-day rule are in the contract, not in a database.
- The platform can withdraw its own share and fees that have expired. It cannot withdraw an author's fees that have
  not expired.
- The [ledger](https://upstreamgit.party/ledger) shows, for every coin, what accrued for its author, what was paid
  and what expired.

One thing rests on trust and it is better said plainly: *who the author is* comes from a GitHub sign-in checked by
Upstream's backend, which then signs the claim. Every claim waits 24 hours on-chain before it takes effect.

## Where this goes

The first version does one thing: a market for a repository, and a share of its fees for the author. What we would
like to see grow from it, as directions rather than promises:

- maintainers who are paid by the attention their work creates, without having to ask for it;
- fees that keep flowing further upstream, to the projects a repository depends on;
- organizations and teams splitting a repository's share among the people who maintain it.

## Links

- Site: <https://upstreamgit.party>
- How it works, with the questions people ask: <https://upstreamgit.party/faq>
- Ledger: <https://upstreamgit.party/ledger>
