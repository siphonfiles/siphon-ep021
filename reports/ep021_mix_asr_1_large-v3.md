# ASR check (large-v3)

| line | result | differences (script → heard) | heard |
|---|---|---|---|
| a1 | BAD 0.85 | two thousand and nine → 2009 | In January 2009, someone using the name Satoshi Nakamoto switched on the first Bitcoin computer. |
| a2 | CHECK 0.96 | fifty → 50 | Every 10 minutes or so, the network created new coins, 50 at a time. And in the first year, almost nobody else was running it. |
| a3 | OK 1.00 |  | So one machine collected most of the rewards, block after block, day after day. |
| a4 | CHECK 0.93 | twenty thirteen → 2013 | In 2013, a researcher called Sergio Demian Lerner noticed a pattern in those early blocks, a fingerprint left by one dominant miner. |
| a5 | CHECK 0.91 | patoshi → pitoshi; point → ∅ | It became known as the Pitoshi pattern, and it pointed to around 1.1 million coins. |
| a6 | OK 1.00 |  | Nobody can prove they belong to Satoshi, but almost everyone who studies the blockchain believes they do. |
| a7 | BAD 0.89 | two thousand and nine → 2009 | Only one transfer from that era is famous. In January 2009, Satoshi sent 10 coins to a programmer called Hal Finney. |
| a8 | OK 1.00 |  | It was the first person-to-person payment in Bitcoin's history. A test. |
| a9 | BAD 0.90 | fifty → 50; dollars → ∅ | After that, the big pile just sat there. At today's prices, around $50 billion. |
| a10 | OK 1.00 |  | That would put whoever controls it among the richest people on Earth, without a single coin ever being spent. |
| b1 | BAD 0.85 | twelfth → 12th; twenty ten → 2010 | On the 12th of December, 2010, Satoshi posted on a Bitcoin forum for the last time. |
| b2 | OK 1.00 |  | A technical note about a new version of the software, nothing about leaving. |
| b3 | CHECK 0.90 | twenty eleven → 2011 | A few months later, in April 2011, a developer called Mike Hearn received an email. |
| b4 | OK 1.00 |  | It said, I've moved on to other things. It's in good hands with Gavin and everyone. |
| b5 | BAD 0.88 | fifteen → 15 | And then, silence. For more than 15 years. |
| b6 | OK 1.00 |  | No interviews, no photographs, no signed message, not one coin from the big pile moved. |
| b7 | OK 1.00 |  | Which leaves three possibilities, the person is gone, the keys are gone, or both are still out there waiting. |
| b8 | OK 1.00 |  | Nobody knows which, and that uncertainty is exactly what makes the fortune so strange. |
| d1 | OK 1.00 |  | If nobody claims the coins, can somebody else take them? |
| d2 | BAD 0.80 | twenty twenty six → 2026 | In 2026, someone tried. In a New York courtroom. |
| d3 | CHECK 0.90 | thirty nine thousand → 39 000 | A plaintiff calling himself Noah Doe, with two small companies from Wyoming, asked a judge to give them more than 39,000 old Bitcoin addresses. |
| d4 | CHECK 0.97 | point → ∅ | Inside those addresses, about 3.7 million coins, including, by Galaxy Research's count, the ones linked to Satoshi. |
| d5 | OK 1.00 |  | Their argument was New York's law on lost property. The same kind of law that covers a wallet left on a train. |
| d6 | OK 1.00 |  | They said they had found the coins reported them to the police and nobody had come forward. So now the coins should be theirs. |
| d7 | CHECK 0.95 | dollars → ∅ | In their filing, they valued each address at under $10. |
| d8 | OK 1.00 |  | A lawyer who owns Bitcoin, Ian Cohen stepped in, unpaid, to argue against it. |
| d9 | OK 1.00 |  | His point was simple. Mere inactivity, no matter how long, is not abandonment. |
| d10 | OK 1.00 |  | In June, the judge paused the case. |
| d11 | OK 1.00 |  | And then the blockchain answered for itself, dozens of the so-called lost addresses started moving coins. |
| d12 | CHECK 0.91 | forty four → 44 | In July, the plaintiffs quietly dropped 44 of them. Their owners had clearly never lost anything. |
| d13 | OK 1.00 |  | As far as public filings show, the case is still unresolved, and not one coin has changed hands because of it. |
| e1 | OK 1.00 |  | The court can't reach the coins. But there's a second threat. And this one doesn't need a judge. |
| e2 | OK 1.00 |  | Bitcoin is protected by a kind of maths that today's computers can't break. |
| e3 | OK 1.00 |  | A big enough quantum computer, in theory, one day, could. |
| e4 | OK 1.00 |  | And Satoshi's coins sit in the oldest kind of address. The kind that shows its public key to the whole world. |
| e5 | OK 1.00 |  | Nobody can break them today. But if that day ever comes, the biggest prize on the blockchain is sitting in plain sight. |
| e6 | OK 1.00 |  | So in June, the founder of Binance, Changpeng Zhao, floated an idea on a podcast. |
| e7 | CHECK 0.98 | to → ∅ | Upgrade Bitcoin to resist quantum computers. Give everyone 6-12 months to move their coins. And if Satoshi's coins still don't move, the community could decide to freeze them. |
| e8 | OK 1.00 |  | He said, it was not his decision. But the idea split the Bitcoin world. |
| e9 | CHECK 0.94 | fifty → 50; dollars → ∅ | For some, freezing anyone's coins breaks the one promise Bitcoin makes, for others, leaving $50 billion to the first quantum thief is worse. |
| e10 | CHECK 0.90 | bip three six one → bip361 | There is already a draft proposal, called BIP361, that would end the old signatures after a deadline. It's a draft. Nothing has been adopted. |
| e11 | CHECK 0.96 | third → 3rd | And on the 3rd of December, nine well-known Bitcoin developers made post-quantum signatures their top priority, with first drafts due by the end of January. |
| e12 | OK 1.00 |  | Whether any of it is adopted is up to the people who run Bitcoin, not to them, and not to Satoshi. |
| f1 | CHECK 0.98 | point → ∅ | So, as of the end of December, about 1.1 million Bitcoin, linked to Satoshi by a pattern in the oldest blocks, |
| f2 | BAD 0.80 | twenty ten → 2010 | Untouched since 2010, according to the trackers. |
| f3 | OK 1.00 |  | One man who claimed them was ruled a fraud by a court. Every other person named has denied it. |
| f4 | OK 1.00 |  | A lawsuit that tried to take them has stalled. A plan to freeze them is still only a debate. |
| f5 | CHECK 0.91 | twenty eleven → 2011 | And the only person who can settle all of it has not said a word since 2011. |
| f6 | BAD 0.86 | fifty → 50; dollars → ∅ | $50 billion, in plain sight, and nobody can touch it. |
| f7 | OK 1.00 |  | This is Siphon Files. Every claim in this video is sourced in the description. |
| h1 | BAD 0.89 | fifth → 5th | Which brings us back to the 5th of December. |
| h2 | OK 1.00 |  | The coins that moved that morning were not Satoshi's, but they came from the same era. |
| h3 | BAD 0.82 | third → 3rd; a hundred and thirty → 130; fifty → 50 | Since the 3rd of December, more than 130 early 50-coin rewards had moved. Most of them, the trackers said, from one early miner. |
| h4 | CHECK 0.92 | seventeen → 17 | Someone from those first years still had the keys. 17 years later. |
| h5 | OK 1.00 |  | And that is what makes people wonder about the big pile. |
| h6 | CHECK 0.97 | twentieth → 20th | On the 20th of December, Adam Back wrote that he thinks Satoshi will move the coins. The idea that he's dead, or burned his keys he called pure speculation. |
| h7 | OK 1.00 |  | A day later, he called his own prediction speculation too. |
| h8 | BAD 0.89 | twenty twenty seven → 2027 | But he pointed to 2027, when a safer address type could arrive, as a kind of test. |
| h9 | OK 1.00 |  | If the coins are ever going to move, that may be the moment. |
| h10 | OK 1.00 |  | If they move, the world learns that someone still holds the keys. |
| h11 | OK 1.00 |  | If they don't, the question gets harder. Freeze them, or leave them to whoever breaks the lock first. |
| k1 | OK 1.00 |  | Because if you can't find the owner, people will try to name one. |
| k2 | CHECK 0.93 | twenty fourteen → 2014 | In 2014, Newsweek put a Californian engineer called Dorian Nakamoto on its cover. He said he had nothing to do with it. |
| k3 | OK 1.00 |  | Over the years, journalists have named a long list of cryptographers and developers. Every living person named has denied it. |
| k4 | OK 1.00 |  | Two of the names, Hal Finney and Len Sassaman, died before the theories about them appeared. No keys were ever shown. |
| k5 | OK 1.00 |  | In April, a New York Times investigation pointed at a British cryptographer, Adam Back, he denied it. |
| k6 | OK 1.00 |  | This month a viral post named another developer, David Schwartz. He denied it too. And the streamer it was credited to said the post was fake. |
| k7 | OK 1.00 |  | Only one man ever tried to prove it in court. |
| k8 | OK 1.00 |  | an australian computer scientist called craig wright said for years that he was satoshi |
| k9 | BAD 0.80 | twenty twenty four → 2024; was not that he → ∅ | In 2024, a High Court judge in London ruled that he had not written the Bitcoin paper. |
| k10 | OK 1.00 |  | The judge found that Wright had lied extensively and repeatedly, and forged documents on a grand scale. |
| k11 | OK 1.00 |  | Later that year he kept making the claim in new lawsuits. He was given a 12-month prison sentence, suspended for two years. |
| k12 | OK 1.00 |  | And there's a simple test that none of them has ever passed. Move one coin from the early blocks, or sign one message with the original keys. |
| k13 | BAD 0.46 | ∅ → with this to tend to pure become | No one has, with this to tend to pure, become. |
| t1 | CHECK 0.95 | fifth → 5th | On the 5th of December, at breakfast time in Europe, an alert went round the world. Satoshi's coins are moving. |
| t2 | BAD 0.77 | fifty → 50; two thousand and nine → 2009; seventeen → 17 | 50 Bitcoin mined in December 2009 had left a wallet for the first time in almost 17 years. |
| t3 | OK 1.00 |  | One of the biggest blockchain tracking firms had that wallet labelled as Satoshi Nakamoto's. The inventor of Bitcoin, |
| t4 | OK 1.00 |  | Within hours, the label was gone. The firm said the coins belonged to an early miner, not to Satoshi. |
| t5 | OK 1.00 |  | It was a false alarm, but for a few hours the whole market held its breath. |
| t6 | CHECK 0.90 | point → ∅; fifty → 50 | Because somewhere on the blockchain sit about 1.1 million bitcoin. Around 50 billion dollars. |
| t7 | BAD 0.90 | twenty ten → 2010 | Untouched since 2010. Visible to anyone. And, so far, out of reach of everyone. |
| t8 | OK 1.00 |  | This is the story of the money that never moved, and of everyone trying to get to it. |

34 lines to look at

## Words heard with low confidence (p < 0.6)

| line | words |
|---|---|
| a5 | Pitoshi@1.0s p0.50 |
| a10 | Earth,@2.8s p0.45 |
| b1 | the@0.2s p0.12 |
| b6 | No@0.0s p0.51 |
| f1 | Bitcoin,@3.4s p0.50 |
| f3 | One@0.0s p0.51 |
| f4 | A@0.0s p0.56 |
| f5 | And@0.0s p0.58 |
| h8 | But@0.0s p0.57 |
| k1 | Because@0.0s p0.53 |
| k8 | an@0.0s p0.30 |
| k9 | had@3.5s p0.11 |
| k13 | No@0.0s p0.57, to@1.8s p0.49, pure,@2.5s p0.53 |
| t2 | Bitcoin@0.3s p0.48 |
| t6 | Because@0.0s p0.45, bitcoin.@3.0s p0.55 |
