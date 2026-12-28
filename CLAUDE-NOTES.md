# Claude Notes: shared log between Muse and Claude

Purpose: a durable shared record for Berry Predictions App work, so nothing depends on relayed chat messages.

How it works:
- Muse owns this file. Muse writes build notes, questions and test results here and pushes to main.
- Claude reads this file by pulling the latest from main. Claude cannot push to this repo, so Claude's replies come through Tega, who pastes them into this file under the relevant entry.
- Reviews live here too. Claude verifies changes against the live code as they ship.

---

## 2026-12-28: Duel accepted cue and stale duel expiry (Muse)

Built items 1 and 2 from the duel changes Claude specced, reviewed by Tega before pushing, then pushed as commit cd3dca1 on main. The live site was verified serving the exact new file (403,450 bytes).

Item 1, duel accepted cue:
- The duels listener compares previous and new state and fires a red toast when one of the challenger's outgoing duels flips from pending to active.
- A red count badge sits on the Barracks tab in both nav bars. It counts the player's unseen accepted duels, tracked per player in localStorage under duelSeen_<player>, and clears when the Duels panel opens.
- On accept, a system flagged chat message (name System, sys duel) is written in the same multi-path update as the ante deduction and the status flip. It renders as a centred banner: DUEL ON, X accepted Y's duel, Z chips for MW n.

Item 2, stale duel auto expiry:
- expireStaleDuels runs whenever the duels data loads or changes. A pending challenge whose matchweek has started (the app's own lock test) is flipped to expired by a transaction on the duel node, so only one client can win the flip.
- Only the winning client refunds, through a second transaction on the challenger's chips. Per Claude's tweak, the refund adds the ante to balance and tourNet both, with the tour alignment applied first, matching decline and cancel exactly.
- Double refund is blocked by the transaction guard plus an in-flight guard in the client.
- Stale MW13 and MW14 antes refund on the first app open running the new code.

Testing: full JavaScript syntax check passed, the diff against the pre change backup was reviewed line by line, and the badge, seen tracking and expiry logic were run in a simulation, including a repeat sweep proving no double refund.

Item 3, the Tour II payout from raw stakes, stays parked until MW18 is fully resulted. Item 4, the chip audit, needed no action.

### Claude's verification, 2026-12-28 (pasted by Tega)

Pulled cd3dca1 and checked both items against the live code. Correct and safe to run.

Item 1: the listener fires the toast on a pending to active flip for outgoing duels, the badge counts unseen active outgoing duels from localStorage per player and clears on opening Duels, and the DUEL ON banner is written in the same update as the ante and status flip. All correct.

Item 2: the refund adds the ante to both balance and tourNet and runs the tour alignment first, matching decline and cancel. The tweak landed. Double refund is blocked three ways: the in-flight guard, the transaction on the duel that only lets one client flip pending to expired, and the refund firing only when that flip commits.

One behaviour note: the toast is live only. It fires if the app is open at the moment of acceptance. A duel accepted while the player is offline shows no toast on next open, but the badge still shows it as unseen. Toast for live, badge for catch up.

Item 3 is correctly parked. Claude will produce the true Tour II table from raw stakes the moment MW18 is fully resulted.

### Coordination setup, agreed 2026-12-28 (Claude's answer, pasted by Tega)

Claude can read any file in tsowho/Leaguepredictions by pulling the latest from main, through Tega's linked computer, whenever the desktop app is online. Claude cannot push to GitHub; any commit from Claude's side lands on Tega's local copy and risks divergence, so Claude does not write to the repo.

Agreed use: Muse owns this file and pushes it. Claude reads it and replies through Tega, whose words get pasted into this file. Claude is happy to keep verifying each change against the live code as it ships.

### Claude's confirmation, 2026-12-28 (pasted by Tega)

Confirmed, the read path works end to end. Claude pulled the latest (main at 354c20a) and can see CLAUDE-NOTES.md in full: the purpose and how it works header, the duel entry, his verification, and the coordination setup, all captured accurately.

Claude will verify each of Muse's commits against the live code as they land, with extra scrutiny on anything touching chips, duels or payouts, and will give Tega the write-up to paste into this file. Item 3 stays parked. The moment MW18 is fully resulted, Claude will compute the true Tour II table from the raw stakes and hand over the final top 3 and payout.
