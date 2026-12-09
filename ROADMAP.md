# Roadmap & updates

Where things are, and what is next. Updated as things land.

## Now: beta

GateQuake is playable at [gatequake.com](https://gatequake.com) and is
**in beta**. Play free, free games and the Practice gate are open to
everyone, with no wallet required.

Paid gates are functional and settle correctly. What they have not had
is a crowd. Everything so far has been verified by us and by automated
tests, which catches a great deal, and never catches everything a real
population does in the first week.

So we are calling it beta and behaving accordingly: opening slowly,
watching closely, and fixing fast. Start on the small tiers.

**What beta does not mean here:** it does not mean your money is
provisional. Pots settle in full, refunds work, withdrawals work. If a
bug of ours ever costs you money, we will make you whole. Tell us.

### Leaving beta

We will drop the label when there is a steady player base, paid matches
have run at volume across tiers without incident, and the issues a real
crowd surfaces have been fixed. No fixed date; it depends on players
arriving, not on a calendar.

## Community

| | |
|---|---|
| **Discord** | [discord.gg/jaAe4VPN5X](https://discord.gg/jaAe4VPN5X) |
| **X / Twitter** | [@GateQuake_BR](https://x.com/GateQuake_BR) |

Those two are the only official GateQuake community channels. There is
no official Reddit, Telegram or anything else. If you find one, it is
not ours.

The Discord has a full manual in it: controls for keyboard, controller
and phone, all four melee weapons and all six guns with real damage
numbers, free games, the pods, the creatures, the quake, and how the
money works.

> **On scams.** We have no token, no NFT, no presale, no airdrop and no
> investment round. Anyone offering you any of those in our name is
> stealing from you. We will never DM you first, never ask for your seed
> phrase, and never ask you to "verify" a wallet by connecting it to a
> site other than gatequake.com.

## Next

- Growing the Discord enough to run a real tournament.
- Wider testing of the paid gates.
- Tournament schedule once the population supports it.

## Changelog

Notable player-facing changes.

### 2026-11

- **Free games.** Create Free Game and Join Free Game on the front
  page: a full match with no stake, by invite link or from the public
  list. No wallet, no buy-in, no pot.
  ([how](docs/HOW_TO_PLAY.md#2-play-with-friends-free))
- **Play free.** One button on the front page, straight into a practice
  arena. No name, no sign-up.
- **Lighter to run.** The arena takes far less work to draw, which
  helps modest laptops and phones hold their frame rate.

### 2026-09

- **Guns.** Six of them, from a pistol to a sniper rifle. Nobody spawns
  with one: they come out of chests on the arena floor.
  ([how](docs/HOW_TO_PLAY.md#guns))
- **Phone play.** Touch controls in the phone's browser, in landscape.
  Every button can be moved, resized or hidden.
- **A rebuilt look.** The fighters, the creatures, the sky and the
  gates were rebuilt.
- **Every key can be changed**, under Controls in the pause menu.

### 2026-08

- **Gate progression now requires three or more distinct paying
  wallets.** Closes off unlocking tournament and VIP gates by playing
  against yourself. Pots are unaffected and always pay out in full.
  ([why](docs/RULES.md#gate-progression))
- **Paid rooms lock once a match starts.** Nobody joins a fight already
  in progress; late arrivals get a fresh room instead.
- **Buy-ins are refunded if you leave before a match starts.**
  Previously a stake in a match that had not begun could be left behind.
- **Wallet sign-in for paid entry.** Entering a paid gate now requires a
  signature from your wallet, so nobody can enter a paid match using
  someone else's address.
- Fixed a bug where walking through a gate could bounce you back to the
  title screen.
