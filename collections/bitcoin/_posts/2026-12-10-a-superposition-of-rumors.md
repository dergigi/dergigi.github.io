---
layout: post
title: "A Superposition of Rumors"
subtitle: "He said, she said, they said: It doesn't matter what's true, it matters that you panic!"
author: Gigi
date: 2026-12-10
blocktime: 979570
description: "He said, she said, they said: It doesn't matter what's true, it matters that you panic!"
redirect_from: /superposition
category: bitcoin
tags:
- Bitcoin
- Writing
- thoughts
image: /assets/images/a-superposition-of-rumors.jpg
social_image: /assets/images/a-superposition-of-rumors-card.jpg
---

Has everyone lost their God-damn minds? The last thing I want to do is add to the pile of half-informed takes on post-quantum cryptography. But I feel like I have no choice!

So, there's a rumor going around that elliptic curve cryptography has been "broken" - multiple curves, if the rumors are to be believed, but I want to specifically focus on our curve's cousin: secp256r1. I have to say "broken" with air-quotes, because as everyone should know by now, when cryptographers say that something is "broken" it means something very different than when normal people talk about things being broken. It means that the cryptographic assumptions aren't as strong as we thought they would be, meaning that an algorithm provides weaker protection, meaning that instead of a gazillion years it might only take a thousand years to break something. Okay. Fine.

Keep in mind that, right now, all we have is speculation[^speculation], which is to say announcements of announcements. There is nothing of substance. There is no public demonstration of a novel key recovery mechanism for secp256r1, let alone a practical one. The [lattice papers](https://github.com/anthropics/formal-math/tree/main/lattices/papers) that were dropped are entirely underwhelming (and, so far, unrelated to elliptic curve cryptography). The official statements tell us to move to new cryptography *now* on the one hand, while assuring us there's no immediate threat on the other.[^government]

Schizoposting by the NSA, vagueposting by everyone else.

Great.[^schizoposting]

Even if the curve that bitcoin uses (which is secp256k1, and thus has different parameters than the aforementioned secp256r1 that is in everyone's TV, smart fridge, and toaster) is "broken" (read: weakened), meaning that it can be cracked in a classical way faster and cheaper than we thought, bitcoin is still fine.[^bounties]

"What? Bitcoin is fine? I thought it's the end of the world!" 

Look. I understand that you would think that. If I were plugged into the outrage algo 24/7, I'd probably be worried too. But I'm not. Now take a deep breath, relax, and remind yourself as to how bitcoin works.

First of all, bitcoin's ledger doesn't use encryption. Thus it's not prone to "harvest now, decrypt later" attacks that most three-letter agencies should be worried about (if the rumors are true)[^silent-payments].

Second of all, the most commonly used address types don't even expose the public key in the first place (except during the brief window of time between transaction broadcast and settlement), so any novel attack that allows someone to somehow brute-force the associated private key from a known public key is far from practical, let alone economical.[^sha-256] And if such a novel attack exists (reminder: it's all rumors!), I doubt that it could be executed in meaningful time, which is to say in less than ~10 minutes.[^mainnet]

Third of all, even if there's a magical attack that is both practical and economical, the remaining parts of the bitcoin system are mostly unaffected. Bitcoin mining, which is to say proof-of-work, doesn't need any secret information to provide data integrity and authenticity assurances. There is no private key, there is no certificate authority, there is no cabal of signers that determine whose "stake" is valid or not. It's all out in the open, publicly verifiable, using nothing but hashes. (I wrote about that in [Inalienable Property Rights]({% post_url /bitcoin/2022-04-03-inalienable-property-rights %}) a long time ago.) Anything that is outside of consensus (the P2P layer, for example) is trivially updated. I have to mention all that because I keep seeing headlines proclaim that bitcoin is dead now, finally, for real this time.[^bitcoin-deaths]

Anyway. All of the above is Bitcoin 101, and it saddens me to see that so many commentators / talking heads / podcasters get these basics wrong. (Even some developers are confused, it seems!)

It's been over a week now since the rumors started,[^timeline] and I'm still shaking my head in disbelief. I thought that people would come to their senses. I thought that cooler heads would prevail. It seems that the opposite is happening, with seasoned core developers [agreeing to fast-track new signature types](https://delvingbitcoin.org/t/joint-statement-on-post-quantum-signature-prioritization/3166). Quote: "We are making the availability of post-quantum signatures in Bitcoin our top priority." Shouldn't the top priority be to ... I don't know ... not break anything?[^industry]

I wouldn't be shaking my head as hard as I am if the proposal weren't accompanied by panicked statements, but unfortunately it is. Quote: ["If we activate a fork in February [...] we *might* survive."](https://nitter.tiekoetter.is/TheBlueMatt/status/2130844974833131633#m)

{% include image.html path="/assets/images/a-superposition-of-rumors/matt-corallo-tweet.png" link="https://nitter.tiekoetter.is/TheBlueMatt/status/2130844974833131633#m" alt="Screenshot of Matt Corallo’s tweet about a February fork and moving 18 million BTC by the end of 2027" %}

We *might* survive? Seriously?

The one thing that bitcoin has going for it is that it is incredibly hard to change, and that will remain true *even if* all core devs band together and try to push a change.

If all it takes to change bitcoin is a state-sponsored rumor, what are we even doing?

SMFH

---

[^speculation]: Read: nobody knows shit about fuck

[^silent-payments]: Yes, there might be edge cases with silent payments et al, but that's at worst a loss of privacy, not a loss of coins

[^sha-256]: Unless SHA-256 and RIPEMD-160 are broken too, but lucky for us there are no rumors of that sort going around right now! Phew.

[^industry]: I'm not saying that we shouldn't do anything. After all, the wider industry is moving away from secp256r1, and they might have good reasons for doing so (they might just act out of an abundance of caution, though; and whatever it is, it doesn't invalidate the points made above). [Chrome plans to stop trusting secp256r1 certificates in March 2027](https://blog.google/security/keeping-https-connections-safe-in-chrome/), which is soon. But the amount of panic and worry in the bitcoin space right now hardly seems proportional.

[^bounties]: Regarding bitcoin, keep in mind that there's a multitude of [public bounties](https://bitcoinpuzzle.online/puzzles/) waiting to be collected. Gradually weakened keys with lots of sats behind them, waiting to be claimed by whoever can break the cryptography first. There's almost 1,000 BTC waiting to be collected (~$45 million USD at today's prices.) Not a single satoshi has moved since the rumors started.

[^mainnet]: Yes, there's Taproot, and yes, most transactions don't confirm in 10 minutes. But I hope you get my point. Also keep in mind that you can move to "post-quantum" cryptography today, on mainnet, as [Giacomo](https://www.giacomozucco.com/two-weeks-to-flatten-the-elliptic-curve/) and [others](https://github.com/EspressoSystems/PQSB) have pointed out. But as mentioned above, if you're using an address type that doesn't reveal your public key and refrain from address reuse (which nobody should be doing ever anyway) you're very likely fine. ([James](https://nitter.tiekoetter.is/jamesob/status/2130111108853760143#m) said it more eloquently and with more wit than I ever could. I'd also recommend listening to [his latest TFTC appearance](https://youtu.be/Bxy2JaV5SRw))

[^timeline]: If you want to get an overview of the timeline of rumors, [these notes](https://www.grc.com/sn/sn-1108-notes.pdf) might be a good starting point.

[^government]: On December 2, the [NSA urged an accelerated transition to post-quantum cryptography for national security systems](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/). In their [joint statement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/), ONCD, NSA, and CISA said companies had disclosed discoveries affecting some cryptography in use. The agencies said these advances, and I quote: "do not present an immediate and widespread threat to that cryptography."

[^schizoposting]: Reminds me of [these essays](https://counterfeitsunset.neocities.org/Schizoposting.pdf), which are great indeed!

[^bitcoin-deaths]: For really really real this time. [Promise](https://bitcoindeaths.com/).
