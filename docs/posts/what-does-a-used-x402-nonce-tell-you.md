---
date: 2026-12-06
authors:
  - harryr
categories:
  - x402
slug: what-does-a-used-x402-nonce-tell-you
---

# What does a used x402 nonce tell you?

*Updated 17 December 2026: the design described here shipped in
[v0.4.0](https://github.com/mai-lam-labs/x402-payto-split/releases/tag/v0.4.0) of the split scheme.
The one change is that the merchant now sets the intent salt and the client signs it as given.*

Pat Helland has an example about retries that I keep coming back to. In
[Idempotence Is Not a Medical Condition](https://doi.org/10.1145/2160718.2160734) he points out
that "withdrawing $1,000,000,000 is not idempotent", whereas "processing withdrawal ‘XYZ’ for
$1,000,000,000 if not already processed is idempotent". ‘XYZ’ is what anyone in payments would
call a reference, the job an invoice number, an order ID or an idempotency key does. Because every
retry carries the same reference, whoever receives it can match it to the original instead of
treating it as a new withdrawal, so asking twice gets you the same answer rather than a second
billion.

x402 needs the same property because one payment should buy one resource. On Ethereum its `exact`
scheme gets it from the nonce in the payer's ERC-3009 authorization, which is the only reference
the chain keeps for a payment and which the token accepts only once. I'd been relying on that
while building a
[fee-splitting scheme for x402](https://github.com/x402-foundation/x402/pull/4532), and it was
one of our own end-to-end tests that made me doubt it. In the test someone other than the
facilitator settles a payment first. The merchant has been paid and the payer charged, yet the
test checks that the facilitator reports a failure and the customer is turned away, because
that's what the spec asks for. The facilitator can see that the nonce has been used, but not what
it was used for. So what does a used nonce actually tell you?

<!-- more -->

## Why `exact` fails safe

With `exact` as it stands the answer is not much. The payer chooses the nonce, and since `exact`
doesn't say how, its reference client uses 32 random bytes, which is the simplest thing that works
and gives nothing away about the payer. But a random nonce doesn't refer to anything, so once the
token has marked it as used nobody can tell whether it paid for this authorization, for another
one the payer signed with the same nonce, or whether the payer simply
[cancelled it](https://eips.ethereum.org/EIPS/eip-3009).

Faced with a nonce that could mean any of those things, `exact`'s
[replay rule](https://github.com/x402-foundation/x402/blob/4ca731b487f9b78888baddbaf6a0fa949021ba74/specs/schemes/exact/scheme_exact.md#L41)
takes the safe way out and says that "a consumed primitive MUST produce a settlement failure, never
a success". That works well enough because it turns the chain into the deduplication store. The
first settlement uses up the nonce and every later attempt fails, so one payment produces one
success and the facilitator decides, since it's the party that talks to the chain.

- [x402 TypeScript SDK at 4ca731b, `mechanisms/evm/src/utils.ts` lines 51 and 52](https://github.com/x402-foundation/x402/blob/4ca731b487f9b78888baddbaf6a0fa949021ba74/typescript/packages/mechanisms/evm/src/utils.ts#L51-L52),
  `createNonce`, the 32 random bytes the `exact` client signs.

## A payment anyone can spend

The worst of it is that an `exact` payment works like cash. Security people call this a bearer
token, which [RFC 6750](https://www.rfc-editor.org/rfc/rfc6750) defines as one that "any party in
possession of the token (a "bearer") can use". Since the payment says who pays whom and how much
but not what for, anyone who sees it before it settles can spend it on something else at the same
price wherever the same recipient takes payment. If your payment for a report is read from a proxy
or a log on its way through, the reader can send it with their own request, and if theirs settles
first you've paid for what they asked for.

`exact` already warns about this for
[payments the client submits](https://github.com/x402-foundation/x402/blob/4ca731b487f9b78888baddbaf6a0fa949021ba74/specs/schemes/exact/scheme_exact.md#L51),
which it requires to be bound to the request because "unbound, a proof is equally valid at any
resource server sharing `payTo`". The ERC-3009 payments a facilitator submits have no such rule
even though the payer already signs 32 bytes that could carry one.

The missing reference hurts honest parties too. We first hit it through a deliberate choice to let
a split payment's fee go to whoever settles it, so that the payer only signs once. When somebody
other than the facilitator settles it, the money has gone exactly where the payer wanted, yet the
facilitator finds the nonce used and has to report a failure. A lost response does the same with
nobody else involved, since a resource server that asks `/settle` again is told the payment
failed. Either way the customer is turned away, and if their client signs again they pay twice.

In each case the facilitator is asked whether a payment has bought something, when all it can see
is whether the payment was made. It makes that call, but it's the merchant and the payer who pay
when it's wrong.

- [x402 TypeScript SDK at 4ca731b, `mechanisms/evm/src/exact/facilitator/eip3009.ts` lines 248 and 294](https://github.com/x402-foundation/x402/blob/4ca731b487f9b78888baddbaf6a0fa949021ba74/typescript/packages/mechanisms/evm/src/exact/facilitator/eip3009.ts#L248-L294),
  where the facilitator checks that the payment's recipient is `payTo` and its value is exactly
  the price, which is all that ties a payment to what it buys.

## What payments already learned

None of this would surprise anyone who has worked in the payments industry because card networks
have been dealing with lost responses for decades. Their message standard
[ISO 8583](https://www.iso.org/standard/79451.html) requires a repeated request to be identical to
the original message apart from being marked as a repeat (clause 4.2), and when a sale times out
altogether the gateway doesn't simply start again with a new one. Instead it cancels the original
by reference, and in Worldpay's specification that time-out reversal carries the original
message's trace number, date and time so that the host can find what it's being asked to cancel.
Both refer back to the original transaction by the identifiers it was first sent with.

Payment APIs reached the same conclusion over HTTP. Stripe has the client choose an
[idempotency key](https://stripe.com/blog/idempotency) and send it again with every retry, and a
retry with the same key [gets back the saved response](https://docs.stripe.com/api/idempotent_requests)
instead of making a second charge. Amazon's account of how it
[makes retries safe](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)
goes a step further, with a point that could have been written about `exact`. When a retry arrives
for something that already exists, the service answers the way it did the first time instead of
saying that it exists, because "returning ResourceAlreadyExists has a side effect from the
client's perspective". `exact`'s replay rule is the answer Amazon decided against.

That still leaves the question of who should do the remembering. Marc Brooker's general answer, in
a post about [exactly-once delivery](https://brooker.co.za/blog/2014/11/15/exactly-once/), is that
"end-to-end system semantics matter much more than the semantics of an individual building
block." A facilitator is one of those building blocks. It can tell you that a payment settled, but
whether that payment has already bought something is a fact about the merchant's orders, which
only the resource server holds.

- [Worldpay, Lync ISO 8583 Message Specification V1.5, February 2026](https://docs.worldpay-bsh.securedataplatform.com/assets/pdf/Lync_ISO8583_Msg_Spec_V1.5.pdf),
  section 2.12.3 (pages 18 to 20) on time-out reversals and resubmissions, and section 5.38
  (page 125), the original data elements a reversal carries.

## Put the reference in the signature

So the fix starts with giving every payment a reference and putting it inside what the payer signs,
which is what our scheme does. The nonce the payer signs is the EIP-712 hash of the whole split
(who pays whom, how much, the fee and the time window) together with a 32-byte intent salt. The
salt is the payment's reference and says which request it pays for, what ISO 8583 calls the
intention of the sender of the original message (clause 3.30). When the client derives the salt
from the request and the resource server checks it, a copy of the payment is no use to anyone else
because it can only pay for the request it refers to.

On top of that the forwarding contract refuses a nonce the token reports as used, so it only ever
emits one `Settled` log per nonce, and that log is what gives a used nonce its meaning. A used
nonce with the log means this payment was made, whoever settled it, and a used nonce without one
means it wasn't. Because of that `/settle` can give the same answer every time it's asked. A client
that times out can send the same signature again, as a card terminal sends a repeat, and the worst
it'll get is a refusal rather than a second charge.

Once the payment carries a reference the remembering can move to the end of the exchange, the
resource server. It's the only party that sees a request between verification and the resource
running, so it can claim the nonce at that point and let only one of two copies through before any
work is done for the other. That isn't a stretch for x402 either, since `exact`'s own
[binding for Solana](https://github.com/x402-foundation/x402/blob/4ca731b487f9b78888baddbaf6a0fa949021ba74/specs/schemes/exact/scheme_exact_svm.md#L642)
already says that "Merchants and/or Facilitators SHOULD" keep a cache like this. The claim doesn't
need to last long because once the payment settles, the nonce is used on chain and the
facilitator's `/verify` turns away every later copy even after a restart.

- [x402 TypeScript SDK at 4ca731b, `x402ResourceServer.ts` lines 204 to 210](https://github.com/x402-foundation/x402/blob/4ca731b487f9b78888baddbaf6a0fa949021ba74/typescript/packages/core/src/server/x402ResourceServer.ts#L204-L210),
  `AfterVerifyHook`, which can abort before the handler runs.

## Our small part

Helland's withdrawal ‘XYZ’ had a reference, and that turned out to be most of what it needed. Card
networks, payment APIs and cloud providers have each ended up with the same two rules. A retry
carries the reference of the payment it retries, and whoever delivers keeps track of what's been
delivered. I don't think x402 needs to be any different, and it doesn't need to change shape to
get there. A client can derive its nonce from the request today, as I suggested in
[an earlier post](composable-x402.md), and a resource server that recomputes it can refuse a
payment made for something else and claim each nonce in the SDK's after-verify hook until the
settlement is confirmed.

That's the direction we're taking [the `split` scheme](https://github.com/mai-lam-labs/x402-payto-split)
in. Its [0.3.0 release](https://github.com/mai-lam-labs/x402-payto-split/releases/tag/v0.3.0)
already has the forwarder refusing a used authorization. The rest is being worked out in
[an open issue](https://github.com/mai-lam-labs/x402-payto-split/issues/4), including what the
intent salt binds and how a settlement response should point to the log it found. If you've built
idempotent settlement on x402, or tried to, I'd like to hear where you put the memory.
