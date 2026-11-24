---
date: 2026-11-24
authors:
  - harryr
categories:
  - Bruno
slug: what-is-a-tornado-relayer-waiting-for
---

# What is a Tornado relayer waiting for?

Say you've got a 0.1 ETH note in Tornado Cash Classic and you want to withdraw it to a fresh
address. The fresh address has no ETH to pay for gas, and if you send it some from a wallet you
already use, you've linked the two before you've even withdrawn. Classic gets you out of that
neatly, which is the part of its design I like most. When you make the proof you name a relayer
and a fee, the relayer sends the withdrawal, and the pool pays it the fee out of your note, so
the fresh address never needs gas of its own.

It's the same problem I wrote about with
[account abstraction](erc-4337-api-key-problem.md#an-operation-that-pays-for-itself), and
Classic got to the same answer years earlier, a transaction that pays whoever sends it. So I
wanted to see what that costs you today, what the relayer does for the money, and how much it
needs to know about Tornado Cash to do it. The relayer turned out to do very little, slowly, at
a price that grows with your note rather than with the work, and to need to know almost nothing.

<!-- more -->

## What a withdrawal costs

We took every withdrawal from Classic's four ETH pools in the week to November 18 that paid a
relayer, 752 of them, and split each fee into the gas the relayer paid to send it, the share it
owed TORN stakers, and what it kept. Then we asked Bruno, our relay, what it would charge to
send the same call.

| Note | Median fee | Gas | Stakers | Relayer kept | Bruno quote | Fee / Bruno |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.1 ETH | 0.00212 ETH (2.12%) | 0.00013 ETH | none | 0.00193 ETH (1.93%) | 0.00039 ETH | **5.5×** |
| 1 ETH | 0.00575 ETH (0.575%) | 0.00023 ETH | 0.003 ETH (0.3%) | 0.00249 ETH (0.249%) | 0.00039 ETH | **15×** |
| 10 ETH | 0.0403 ETH (0.403%) | 0.00018 ETH | 0.03 ETH (0.3%) | 0.0101 ETH (0.101%) | 0.00039 ETH | **104×** |
| 100 ETH | 0.387 ETH (0.387%) | 0.00041 ETH | 0.3 ETH (0.3%) | 0.0866 ETH (0.087%) | 0.00039 ETH | **1,001×** |

*Each column is a median over the withdrawals with a fee and a relayer, from blocks 26,392,383
to 26,442,782, so a row's parts don't add up exactly. Percentages are of the note. Bruno's quote
was for 400,000 gas and 516 bytes of calldata at block 26,442,987, when the base fee was about
twice the week's median.*

The gas barely moves with the note. Every one of these withdrawals went through the Classic
router and used around 410,000 to 435,000 gas, which at last week's base fee of about 0.15 gwei
cost the relayer between 0.0001 and 0.0004 ETH. Everything else is a percentage. A relayer has
to cover its gas and earn something for running the service, and nobody should begrudge it
that, but once the fee is a share of the note it grows with what the pool pays out, not with
anything the relayer does. On a 0.1 ETH note the relayer keeps almost 2% of it, and on a 100 ETH
note the total comes to about a thousand times what Bruno would charge to send the same call,
which I think is egregious for the work involved.

A good part of that percentage isn't the relayer's at all. Frontends find relayers through
Classic's registry, and to be listed there an operator stakes TORN. For every withdrawal it
sends through the router on a 1, 10 or 100 ETH note, the registry takes 0.3% of the note, priced
in TORN, out of its stake and pays it to TORN stakers. The relayer software charges 0.4% of the
note by default, on top of the gas, and the stakers' 0.3% comes out of that, so it's you who
pays them. The fee was set by Classic's governance, where only TORN locked in the governance
contract can vote, and it's that same locked TORN the fee is paid to, so the people who decide
what a withdrawal costs are the people who earn from it, and the person withdrawing has no say.
The stakers do nothing for your withdrawal, and not much for Classic either, whose governance is
a zombie by now, but the fee keeps reaching them, because nothing in the design ever asks
whether it should. I don't think there was ever a need to give them 0.3%. It's the incentive
working exactly as it was set up, and it's a pattern I keep running into, where whoever sits in
the path of a payment gets to set their own share of it.

- [Tornado Cash docs, *Staking*](https://github.com/tornadocash/docs/blob/en/general/staking/README.md),
  on the relayer registry, the stake a relayer keeps, and the fee per withdrawal paid from it to
  the TORN locked in governance
- [The InstanceRegistry contract](https://etherscan.io/address/0xB20c66C4DE72433F3cE747b58B86830c459CA911#readProxyContract),
  whose `instances(pool)` gives a protocol fee of 30 basis points for the 1, 10 and 100 ETH
  pools, and none for 0.1 ETH, read at block 26,442,987
- [tornado-relayer 4.1.6, `.env.example` line 16](https://github.com/tornado-dao/tornado-relayer/blob/89367a8b437b5ece5be7d62a80d130e51e3ac87e/.env.example#L16),
  `REGULAR_TORNADO_WITHDRAW_FEE=0.4`, the relayer's default fee as a percentage of the note

## Waiting its turn

Then there's the wait. You make your proof with the fee your relayer quoted, hand it over, and
your withdrawal joins the relayer's queue, which it works through one job at a time. When it
gets to yours, it checks your fee against the gas price at that moment, sends the transaction,
and then waits for it to be mined and for four more blocks on top before it lets go and picks
up the next job. So every withdrawal ahead of you costs you about a minute, and if gas has gone
up in the meantime the check fails, with "Provided fee is not enough. Probably it is a Gas Price
spike, try to resubmit." Resubmitting means making the proof again, because the fee is in it,
and joining the back of the queue.

The wait comes from how the relayer keeps track of its nonces. It sends everything from one
account, and the library it sends with holds a single lock from the moment it signs a
transaction until that transaction has its confirmations, so it never has to work out which
nonce comes next while another transaction is still in flight. That's simple, but it means a
relayer sends at most one withdrawal every five blocks or so, however many people are waiting,
and the confirmations it waits for are for its own bookkeeping, not for your withdrawal, which
is just as final whether the relayer is watching it or not.

This was never the best way to do it, and it limits the relayer's throughput for no reason. A
sender can keep several transactions in flight and track its own nonces, or send from several
accounts. On Ethereum it can do better still, by signing afresh for every block and sending a
bundle for that block alone, so a transaction that misses its block is simply not included,
there's nothing to cancel, and the next attempt is signed at whatever nonce the account has
reached by then. Nobody has to wait for anybody else's confirmations.

- [tornado-relayer 4.1.6, `src/worker.js` line 105](https://github.com/tornado-dao/tornado-relayer/blob/89367a8b437b5ece5be7d62a80d130e51e3ac87e/src/worker.js#L105),
  `queue.process(processJob)`, which takes jobs one at a time
- [`src/worker.js` lines 277 to 299](https://github.com/tornado-dao/tornado-relayer/blob/89367a8b437b5ece5be7d62a80d130e51e3ac87e/src/worker.js#L277-L299),
  `submitTx`, which checks the fee only when a job comes off the queue, then sends it and waits
- [`src/worker.js` lines 120 to 141](https://github.com/tornado-dao/tornado-relayer/blob/89367a8b437b5ece5be7d62a80d130e51e3ac87e/src/worker.js#L120-L141),
  `checkTornadoFee`, and the error a withdrawal gets when its fee falls short
- [`.env.example` line 19](https://github.com/tornado-dao/tornado-relayer/blob/89367a8b437b5ece5be7d62a80d130e51e3ac87e/.env.example#L19),
  `CONFIRMATIONS=4`
- [tx-manager 0.4.9, `src/Transaction.js` lines 128 to 140](https://github.com/tornadocash/tx-manager/blob/57aa950a2f3fc1b02d0a7327d1c3ce33927caf9e/src/Transaction.js#L128-L140),
  `_execute`, which holds one lock from signing a transaction until it has its confirmations

## A way around the relayer

Classic has had an answer to both the queue and the percentage from the start, in what the pool
does and doesn't check. The pool checks the proof, and the proof names the recipient, the relayer and the fee, but the
pool never checks who sent the transaction, and it pays the fee to whichever address the proof
names. So a frontend can put any sender's address in the proof as the relayer and call the pool
directly, without going through the router, which means without the registry or its 0.3%.

So back to your 0.1 ETH note. Everything a frontend needs from whoever sends the withdrawal, it
can have before you make the proof, which is a price, how long the price holds, and an address
to pay. None of that depends on Tornado Cash, because the pool does all the checking, so the
sender only needs to know how much gas the call takes and how long its calldata is. That's all
we gave Bruno for the quote in the table, before there was any proof to send.

That's the way we'd like frontends to go. Ask for the price and the payee first, show you what
the withdrawal will cost, and let you choose who sends it before you make the proof, not after
you've waited your turn in someone's queue.

- [tornado-core, `contracts/Tornado.sol` lines 76 to 98](https://github.com/tornadocash/tornado-core/blob/1ef6a263ac6a0e476d063fcb269a9df65a1bd56a/contracts/Tornado.sol#L76-L98),
  `withdraw`, which checks the recipient, relayer, fee and refund against the proof, and nothing
  about the sender
- [`contracts/ETHTornado.sol` lines 29 to 45](https://github.com/tornadocash/tornado-core/blob/1ef6a263ac6a0e476d063fcb269a9df65a1bd56a/contracts/ETHTornado.sol#L29-L45),
  which pays the recipient the note less the fee, and the fee to `_relayer`

## Try it with Bruno

Bruno is our relay, and it's a gas relay, nothing more. It sends a call without knowing or
caring what the call does, whether it's a Tornado withdrawal or anything else, and it never
holds your funds, because the pool pays your note to your recipient and the fee to Bruno's
address, in the same transaction. You pay for the gas your call is quoted for, at the block's
price, plus a fee for sending it that tracks the block's tip, with a small floor, and the quote
shows you the price before you sign or prove anything.

It sends the way we described, too. A submission never holds an account. Before each block,
Bruno simulates the submissions that are waiting, signs those that pay that block's price from
whichever of its accounts are free, at their current nonces, and sends each as a bundle for
that block alone, so a withdrawal waits behind nobody's confirmations, and one that would revert
is dropped by the builders rather than included.

For a Classic frontend, that means asking for Bruno's terms and a quote before the proof.

```ts
import { Bruno } from "@mailam/bruno";

const bruno = new Bruno({ chain: "ethereum" });
const { payee } = await bruno.terms(); // GET /ethereum/v1/config
const quote = await bruno.quote({ gas: 400_000n, callDataLength: 516 }, ["ETH"]);
console.log(quote.prices[0].decimal);
```

If you're happy with the price, the frontend hands the fee and Bruno's payee to the prover it
already uses. `makePoolWithdrawal` stands in for that prover here, building the proof locally
and encoding the call to the ETH pool, so the note never leaves the frontend and Bruno only
sees the call.

```ts
const fee = quote.prices[0].baseUnits;
const call = await makePoolWithdrawal({ relayer: payee, fee });
const id = await bruno.submit({
  call,
  gas: quote.gas,
  token: "ETH",
  amount: { baseUnits: fee },
  maxBlockNumber: quote.validUntilBlock,
});
```

The quote is priced for the most the base fee can rise by its last block, so it holds until
then, and the submission is good until then too. If it lapses before the call lands, you'll
need a new quote and a new proof, because the pool checks the fee and the payee, but you'll
have known how long you had before you made the proof.

If you run a Classic frontend, or any app that pays a relayer out of a call, get a quote for
the call you send today and put it next to what your users pay now. It takes no account and no
API key, just the gas and the length of the calldata.

- [Bruno's documentation](https://docs.mailam.app/bruno/), to get started
- [The REST API](https://docs.mailam.app/bruno/using/rest/), for quotes and submissions
- [How Bruno's queue works](https://docs.mailam.app/bruno/development/design/queue/), and
  [how it prices a call](https://docs.mailam.app/bruno/development/design/price/)
- [The TypeScript client](https://jsr.io/@mailam/bruno), and
  [the code](https://github.com/mai-lam-labs/bruno)
