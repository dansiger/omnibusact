# Omnibus Act

An interactive simulator for a Twilight Imperium 4th Edition Agenda-phase variant built around a **Legislation Board**.

## The variant

- Each player is dealt 2 private agenda cards at the start of the Agenda phase; the phase keeps its two rounds of votes.
- The Speaker places one card in the **central slot**. It is the only card that can resolve either way.
- Clockwise, every other player inserts one card into a **FOR** or **AGAINST** pocket. Each side has pockets equal to half the player count, rounded down. A FOR pocket hides a card's Against text, and an AGAINST pocket hides its For text.
- Players vote as normal. The central card plus the winning side's cards resolve together.
- Standing law effects from the winning package become a single **Omnibus Act**. Repeal Law discards the whole Act.

### Test variants

- **Elect cards:** Pork rule (default; the inserter names the target), Top contributor (the biggest voter on the winning side names targets), or Center only.
- **Resolution order:** Pocket order (default) or Speaker chooses.

## Using it

Open `index.html` in a browser. There are no build steps or dependencies.

- **How it works:** an illustrated introduction showing the Legislation Board at the table, one round step by step, and a worked example bill.
- **Play:** a hot-seat board for 3–8 players (default 6). Each seat is human or bot, and player models are optional and editable.
- **Batch simulation:** bots play many games and compare standard agenda rules against each Omnibus variant.
- Every option has a tooltip: hover over it, focus it, or tap the ⓘ buttons.
- **Rules & model:** the full variant rules and how the bots value each card.

## Notes

- Card texts are short paraphrases of the Prophecy of Kings agenda deck (base cards replaced or removed by PoK are excluded). Covert Legislation is left out.
- Riders, other agenda-phase action cards and faction voting abilities aren't modelled yet.
- Bot valuations are rough heuristics, so treat batch results as directional.
