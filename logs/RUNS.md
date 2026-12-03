# Payment-only runs, 1 Dec 2026

Question: 4,000 tx/s accepted on the desk node for 60 minutes, then 180 minutes more without a stop. Payments only. Testnet-10. Counts only.

## Run 1

Started 2026-12-01T07:25:58Z. Four lanes, offer 1,000 each. Stopped in the first minute.

The fee rate climbed from 1 to 1,000 sompi/gram because the first rejects were classed as fee, and the lane raised the rate for every coin. No scored chain minute. Bag before the burst was about 10,059 tKAS. After it, about 9,754 tKAS in 1,206 coins.

## Run 2

Not started. A keeper exited before an arm line. 2026-12-01T07:53:03Z.

## Run 3

Lane 0 armed at 2026-12-01T07:45:55Z with 17 coins, fee 169,000 sompi, offer 500. One minute logged 3,986 submit-OK. A second start of the same lane hit already-accepted. Eight lanes then left about 60,000 transactions in the desk mempool. Chain blocks stayed sparse (max 65 tx). The desk node was restarted. That restart is a miss. Do not restart it again.

## Run 4

Lane 0 produced no arm line. It was stuck before submit. Stopped. No second copy was started.

## Run 5

2026-12-01T08:05:13Z. One sender, offer 20, priority fee 200,000 sompi, on the payment key. It reported 17.5 tx/s, one input, two outputs, about 1,032 available UTXOs. No reject line. Stopped after the probe. Desk mempool was 0 again after the stop.

## Run 6

2026-12-01T08:06:41Z. Same sender on the treasury key, offer 4,000, priority fee 200,000 sompi. The key has about 3.1 million UTXOs, so it consolidated 8 inputs into 1 output and reported about 65 tx/s. Outputs stayed on that key. Stopped. The desk node was not restarted.

## Run 7

2026-12-01T08:11:28Z. Same consolidator, outputs aimed at the payment key. It selected the largest coins first (about 16,900 tKAS average in the opening sample) and had not settled a rate. Stopped. The desk node was not restarted.

## Run 8

2026-12-01T08:18:28Z. Six lanes, 726 coins each, 1,330,111 tKAS in the snapshot, coins under the 100,000 tKAS line. Fee 169,000 sompi. Three lanes on each of two unique public kaspads. Offer 667 each.

Partial minute 08:18Z was about 2,100 submit-OK/s with zero rejects. Full minute 08:20Z: 101,640 submit-OK, 1,694/s, zero rejects. Desk inclusion 2,389.5 tx/s at 08:19Z and 2,152.5 tx/s at 08:20Z, mempool 1,346 then 1,525. One kaspad took about 400/s per lane and the other about 160/s. Stopped to add the desk node as a third kaspad. Pools were not rebuilt while those chains were still in the mempool.

## Run 9

2026-12-01T08:25:21Z. Nine lanes on 4,346 coins. Three lanes on each of the two public kaspads and three on the desk node. Offers 200, 600 and 800. The desk mempool reached about 64,000 within 15 seconds and every lane paused. A chain sample while paused showed about 238 tx/s. The desk lanes were stopped. The mempool then fell from about 58,000 to 15 over roughly 25 minutes. Desk inclusion during the drain was about 80 to 110 tx/s. The desk node was not restarted. No new snapshot was taken while that mempool was still full.

## Run 10

2026-12-01T08:50:33Z. Six lanes, two public kaspads, three senders each, offer 667. Snapshot 4,346 coins, 1,329,131 tKAS, none at or above 100,000 tKAS. Fee 169,000 sompi. First full minute, 08:51Z: 111,207 submit-OK. Desk inclusion that minute 2,029.4 tx/s, 298 chain blocks, p50 308, max 1,089, mempool 1,619. A minute later the mempool was 2,688. The same shape was still near 1,600 to 2,050 included just before 16:15Z, mempool under 1,200. Stopped then, with the mempool near empty. Not 4,000.

## Run 11

2026-12-01T16:17:31Z. Open. Ten lanes on the faster of the two public kaspads, offer 600. First full minute 157,490 submit-OK, zero rejects. Inclusion on the following minutes was 1,876, 2,110.2, and 2,036. A later minute, 16:41Z, included 2,302.8 tx/s with 157,365 submit-OK. The 17:21Z minute included 2,452.8 tx/s, p50 410. Ten lanes on the fast kaspad were cut after its mempool passed 200,000.

Adding sockets past that point slowed the kaspad instead of raising inclusion. A CPU miner pointed at the desk then had blocks accepted, and the median chain block fell to 2 accepted transactions. Inclusion fell under 500. The miner was stopped. The desk node was not restarted. At 16:55Z inclusion was 391.9 and the median chain block held 42 transactions. By 17:32Z the median block was full again (p50 306) and inclusion was 1,584.6, with the desk mempool near 11,000. The desk process then exited at 17:49Z. The log has no panic. The last lines were normal acceptance around 1,830 to 2,150 unique tx/s. It was started again. That is not the run 3 restart, which cleared a full mempool. The 17:53Z minute included 1,646.3, p50 308, mempool 1,522.

At 18:50Z eighteen lanes included 2,125.2, p50 308. They paused when the desk mempool crossed 60,000. Resume is under 20,000, and that check uses the desk socket, so lanes pointed at a public kaspad paused too. From 18:55Z to 19:43Z inclusion was about 110 and the median chain block held 1 transaction. The ten public lanes were stopped. The eight desk lanes stay paused until the desk mempool is under 20,000. Ten new lanes on the slow kaspad pause on that kaspad's own mempool at 12,000. The 19:50Z minute included 1,014.4, p50 180. The 19:51Z minute included 1,319.6, p50 260. The 19:52Z minute included 1,364.1, p50 307, mempool 24,668. The next minute was 1,061.5, p50 286, while those lanes paused for about 15 seconds.

The same CPU miner was started again at 21:10Z, and stopped whenever the desk template fell under 100 transactions. The 21:11Z minute included 2,018, p50 308. The 21:14Z minute included 2,525.6, p50 361, max 1,214. The next minutes held about 2,220 to 2,488 with a full median block. At 21:22Z inclusion was 2,092.4, p50 308, and the desk mempool was 616 while the template was still full. Twelve miner threads did not raise that. Not 4,000. Best minute is 2,525.6.

At 22:03:48Z the desk kaspad crashed with an access violation. The log has no panic. The last line was normal acceptance, about 1,316 unique tx/s. It was started again. That is not the run 3 restart. The two catch-up minutes were 59.5 and 64.5 included, p50 2 and 3.

At 22:35:05Z it crashed again, same code, while pruning. The minutes just before included 1,786.1, 1,657.8, 1,538.2, and 1,261.8, p50 303 to 377. It was started again. Not 4,000.

On 2 Dec the coins in lanes 102 to 109 reached the 1 tKAS park. Inclusion fell from 724.4 at 03:56Z to 192.9 at 04:00Z, then 74.3 at 04:06Z. Lanes 94 to 101 were rejecting every spend as an orphan, about 7,000 to 8,300 a minute, and were stopped. They were not restarted from the JSON. The desk node was not restarted. Sixteen new desk lanes, 110 to 125, at 80/s with 75 coins each, logged zero orphans. The 04:08Z minute included 614.7. The 04:12Z minute included 1,254.2, p50 276. The desk already had 21 RPC clients, so no further desk lane was added. Eight lanes on the slow public kaspad, 126 to 133, same rate and no desk socket, logged zero orphans, and that mempool stayed near 5,000. The 04:18Z minute included 1,956, p50 358, desk mempool 661. Eight more slow lanes paused at 04:20:29Z when that mempool read 13,682. They resume under 4,000. The 04:20Z minute included 2,012.6, p50 337. The 04:21Z minute included 1,540.2, p50 307. The faster public kaspad stayed near 6,600 to 7,700, so its paused lanes were left. Not 4,000. Best minute is 2,525.6.

At 06:12Z on 2 Dec the question changed. Hold about 1,000 included per second until 11:12Z, then stop this run. The sixteen desk lanes 110 to 125 were still accepting about 3,860 each minute with zero orphans. The 06:11Z minute included 1,200.8, p50 301, mempool 207. Paused lanes were stopped so they would not resume and leave that band. The desk node was not restarted.

At 07:31Z lanes 110 to 125 were replaced with lanes 142 to 157, same shape, 75 fresh coins each. The old lanes were not restarted from the JSON. The 07:31Z minute included 1,143.7. The 07:32Z minute included 1,127.8, p50 302, with zero orphans on the new lanes. The desk node was not restarted.

After 11:12Z the next question is about 2,000 included per second until 16:12Z, at 300 sompi per gram. Lanes 158 to 173 were funded at 08:46Z with about 188 coins each and were not started. The 1,000 hold continues until 11:12Z.

At 10:06Z the desk kaspad panicked while pruning and exited. It was started again. That is not a mempool wipe. Lanes 142 to 157 were stopped and were not restarted from the JSON. Lanes 174 to 189 replaced them at the same rate and the minimum fee. The 10:11Z minute included 1,158.7, p50 243, mempool 726, with zero orphans.

At 11:13Z the priority-fee set started. Lanes 158 to 173, fee 300 sompi per gram, rate 150. The first full minute with all sixteen, 11:15Z, included 2,518.8 and the desk mempool was climbing. Two lanes were stopped. The 11:16Z minute included 1,994.3, p50 419, mempool 2,026, with zero orphans. Fourteen lanes remain. This hold runs until 16:12Z. The desk node was not restarted for the switch.

The triple fee spends a 20 tKAS coin in about a third of the time. Those lanes reached the 1 tKAS park at 12:45Z. The 12:44Z minute included 1,582.5 and the next minute was 60. New lanes 190 to 203, about 296 coins each, same fee and rate, replaced them. The 12:47Z minute included 2,017.5, p50 308, mempool 5,359, with zero orphans. The desk node was not restarted.

At 13:07Z the end moved from 16:12Z to 19:00Z, which is 20:00 local. Same shape: about 2,000 included, fee 300 sompi per gram. The 13:06Z minute included 1,894.5, p50 308, mempool 680.

At 14:51Z lanes 190 to 203 were replaced before the park. Lanes 204 to 217, about 296 coins each, same fee and rate. The swap minute included 1,766.9. The 14:52Z minute included 1,953.6, p50 308, mempool 874, with zero orphans. The desk node was not restarted. The old lanes were not restarted from the JSON.

At 16:56Z lanes 204 to 217 were replaced before the park. Lanes 218 to 231, about 289 coins each, same fee and rate. The 16:57Z minute included 2,104.6, p50 308, mempool 548, with zero orphans. These coins cover the hold through 19:00Z. The desk node was not restarted.

At 18:07Z the fee doubled to 600 sompi per gram and the end moved to 23:00Z, which is 24:00 local. Eighteen lanes were started. The mempool reached about 31,000 and the lanes paused, so four were stopped. Fourteen lanes remain. The 18:10Z minute included 1,948.8, p50 308, mempool 2,242, with zero orphans. The desk node was not restarted.

At 18:32Z four lanes were added beside those fourteen. The fourteen were not stopped. The 18:33Z minute included 2,431.5, p50 308, mempool 5,231. That is about 30 percent above the 1,900 band. Fee 600. Zero orphans. The desk node was not restarted.

The mempool kept rising: 10,221 at 18:34Z, 17,841 at 18:35Z, 23,683 at 18:36Z, and about 29,500 just after. The four added lanes were stopped so the fourteen would not stay paused. A later try with two lanes lifted the mempool from about 1,000 to about 9,700 in a minute, and those two were stopped as well. The 18:39Z minute included 1,931.1, p50 308. The next 30 percent was not started. The hold now runs until 01:00Z on 3 Dec, which is 02:00 in Brussels.

At 18:47Z four lanes were started on each of the two public nodes. The desk lanes were not stopped. A search found no third synced public node. Fee 600. The 18:48Z minute included 2,120.2, p50 308, and the desk mempool was falling through 7,357. The desk lanes were still accepting about 7,775 with zero orphans. One public set paused when its mempool rose and will resume under 4,000. The desk node was not restarted.

At 18:54Z the desk coins were replaced. Lanes 258 to 271 took over from 232 to 245 in waves of four, because the desk already had 19 of 24 sockets. The public lanes were not stopped. Fee 600. The 18:55Z minute included 2,509.9 while the waves overlapped, and the mempool reached about 12,000. The 18:58Z minute included 2,373.6, p50 323, mempool 3,212. The new desk lanes accepted about 7,800 with zero orphans. One public set was still sending about 7,500. The other stayed paused and resumes under 4,000. The next desk set is funded and not started. The desk node was not restarted.

At 19:21Z the fee was tripled, from 600 to 1,800 sompi per gram. Lanes 280 to 293 took over from 258 to 271 in waves of four. The public lanes were not stopped. A running lane cannot change its fee, so the old fee stayed up until each new wave was accepting. The 19:29Z minute included 2,256.3, p50 310, mempool 6,147. The new desk lanes accepted about 7,800 with zero orphans. The public lanes stayed at 600. One fresh public set was stopped because that node did not have the coins yet. It was not restarted from the JSON. The next desk set is funded. At this fee a coin lasts about 20 minutes. The desk node was not restarted.

At 19:38Z four public lanes were added at fee 1,800. The lanes already running were not stopped. Each new lane accepted about 1,500 with zero orphans, then paused at a mempool of 14,201. The 19:39Z minute included 2,272.4, p50 308, across 346 blocks. Four extra desk lanes were tried at 19:41Z. The minute included 2,163.4 and the desk mempool rose to 12,571, so those four were stopped. They were not restarted from the JSON. The original desk lane was still accepting about 7,790 with zero orphans. The template stayed full. Not a stable 2,400. The desk node was not restarted.

The 1,800-fee coins then ran out. The 19:44Z minute included 1,305.6, p50 267, mempool 34. The 19:45Z minute included 732.4, p50 79. Those desk lanes had empty pools and were stopped. Fresh lanes came up at the same fee. The 19:49Z minute included 1,910.4, p50 308, mempool 1,065. The new lanes accepted about 7,760 with zero orphans. The desk node was not restarted.

Four more desk lanes were added at 20:02Z, same fee. The 20:03Z minute included 2,433.1, p50 451, mempool 7,294. The next minute included 2,335.1 with the mempool at 15,677. Empty lanes were replaced without a restart of the node. The 20:08Z minute included 2,399, p50 409, mempool 9,265. Zero orphans. Eighteen desk lanes are up. The 20:10Z minute included 2,402.2 and the 20:11Z minute included 2,383.2. The mempool reached about 25,000, so two lanes were stopped before the 30,000 pause. The desk node was not restarted.

The stable hold is extended 8 hours, until 04:15Z on 3 Dec, 05:15 Brussels. Fee stays 1,800. A watcher stops a desk lane only after its pool is 0 and starts the next funded lane. It calls out if inclusion leaves 1,900 to 2,700, if the mempool crosses 28,000, or if the coin queue runs low. The 20:17Z minute included 2,041.9, p50 308, mempool 24,779.

The mempool then reached the 30,000 pause. The 20:19Z minute included 1,730.8 and the 20:20Z minute included 1,792.3, both p50 308. The extra lanes were stopped and were not restarted from the JSON. Fourteen desk lanes stayed up at fee 1,800. The 20:21Z minute included 1,997.9. Four empty lanes were swapped in the 20:22Z minute, which included 1,833.9. The 20:23Z minute included 1,943.6, p50 308, mempool 9,790, and the mempool was falling. The template stayed full. The watcher now calls out under 1,600 or over 2,700. It still swaps a desk lane only when its pool is 0. The desk node was not restarted.

The 20:24Z minute included 2,155.4 and the 20:25Z minute included 2,038.3. Six lanes then emptied together. The 20:26Z minute included 1,429.5 and the mempool fell to 16. Replacements started in that minute. The 20:27Z minute included 1,672.1. The 20:28Z minute included 1,884.5, p50 308, mempool 3,003. The 20:29Z minute included 1,903.5 and the 20:30Z minute included 1,862.9, both p50 308. The 20:31Z minute included 1,920.4 and the 20:32Z minute included 2,069.6, p50 312, mempool 6,405. Fourteen lanes, fee 1,800. The desk node was not restarted.

Four desk lanes were added while the mempool was under 1,000 and the template was full. The 20:40Z minute included 2,441.5, p50 308, mempool 6,871. The mempool kept climbing, so two of those lanes were stopped. The 20:42Z minute included 2,316.6 and the mempool fell to 1,553. One lane was added. The 20:45Z minute included 2,356.9, p50 326, mempool 8,491. The next minute included 2,253.2 with the mempool at 13,322, so that lane was stopped. The 20:48Z minute included 2,212.6, p50 308, mempool 6,964, and the mempool was falling. Sixteen desk lanes remain at fee 1,800. A steady minute with a full template stays near 2,200. The 2,441.5 minute did not hold. The stopped lanes were not restarted from the JSON. The desk node was not restarted.

Five lanes emptied together and the 21:29Z minute included 1,553. The replacements accepted with zero orphans. The 21:31Z minute included 2,427.9, p50 320, mempool 2,345. One fresh lane was added at fee 1,800. The 21:32Z minute included 2,393.6 and the mempool reached 11,222. The 21:33Z minute included 2,449.9, p50 308, mempool 7,578, and the mempool was falling. Seventeen desk lanes. The desk node was not restarted.

The block rate then rose. The 21:51Z minute included 2,893.6, p50 410, mempool 2,471. The 21:52Z minute included 3,583.2, p50 465, mempool 1,542. The 21:53Z minute included 3,208, p50 472, mempool 1,354. Seventeen lanes stayed up. No lane was added for that rise, and none was stopped. The desk node was not restarted.

The fee was doubled to 3,600 sompi per gram. New desk lanes were started at that fee. The 1,800 lanes were stopped after the new lanes accepted. The 22:05Z minute included 2,778.1, p50 495, mempool 4,074. Seventeen desk lanes, zero orphans on the new fee. The desk node was not restarted.

The desk node crashed twice more that night with an access violation and was started again each time. Spending lanes were stopped and were not restarted from the JSON. Fee stayed 3,600. Short coins emptied together and the mempool reached the 30,000 pause. The 23:19Z minute included 2,123.6. Thirteen lanes included 2,217.1 at 00:36Z on 3 Dec and 2,071.2 at 01:15Z. The spendable desk coins then ran out. The 01:23Z minute included 208.5. One lane kept sending until the hold ended. The 04:14Z minute included 70.1, p50 2, mempool 26,234. The desk lanes were stopped at 04:15Z. The desk node was not restarted. Not 4,000.
