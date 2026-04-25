# WordUp

WordUp is a Discord bot that mixes economy with a competitive word game called **WordUp Rush**. Think of it as a hangout bot — you can grind coins, go fishing, work a job, or jump into a word battle with your friends.

---

## What is WordUp Rush?

WordUp Rush (WUR) is our homemade word game that's baked right into the bot. It's competitive, fast-paced, and actually pretty addictive once you get going.

Here's how a game plays out:

1. Someone kicks things off with `wu?rush start` — this drops an embed in chat where others can queue up.
2. Once enough players join, the bot spins up a fresh text channel inside a dedicated category. It'll send a quick rundown of the rules so nobody's lost.
3. The game itself works like this: the bot gives everyone a set of scrambled letters. Your job is to make words out of them. Longer words score more points, but being fast matters too — so it's not just a vocabulary contest.
4. Each game runs for 4 rounds by default. When it's all over, the bot crunches the ELO numbers and updates everyone's rank.

**WordUp Premium** subscribers get access to longer games with more rounds, which honestly makes things a lot more competitive.

### ELO & Ranks

Your ELO goes up when you win and down when you lose — standard stuff. The bigger the skill gap between you and your opponents, the more ELO swings you'll see. Ranks are calculated from your ELO and are displayed on your profile for everyone to see.

---

## Economy

The economy side of WordUp is where most of the day-to-day stuff lives. Coins you earn from WUR games (and everything else) feed into the same wallet, so it all connects.

### Balance

Check your wallet at any time. You can also see how you stack up against others on the server leaderboard.

### Jobs

Pick up a job and clock in whenever you want. Different jobs pay differently and have different cooldowns — some are quick side gigs, others are more of a grind but worth it in the long run.

### Fishing

One of the more chill ways to make money. Cast your line, see what you reel in, then head to the shop to sell your catch. Some fish are worth a lot more than others, so it's worth knowing what you're looking for.

### Shop

Spend your coins on items that give you perks, cosmetics, or other stuff in the bot. The shop inventory rotates, so check back in.

---

## WordUp Premium

Premium unlocks a few quality-of-life upgrades for players who want more out of the bot:

- Extended WUR games (more than 4 rounds)
- More to come as the bot grows

---

## What WordUp will never have

We don't do gambling. No slot machines, no coinflips, no betting — none of it. If a PR comes in trying to add it, it gets closed. If an issue is opened about it, same thing. It's a hard line and it's not changing.

---

## Self-Hosting

Want to run your own instance? Clone the repo, set up your `.env` with your bot token and other required config, install dependencies, and you're off. More detailed setup docs are in the wiki.

> Note: The official WordUp instance is the one tied to our servers and leaderboards. Self-hosted instances run independently.

---

## Contributing

We're open to contributions! If you've got a feature idea or found a bug, open an issue first before jumping into a PR — just so we're on the same page about whether it fits the direction of the bot.

Pull requests that add gambling in any form will be closed without review. That one's non-negotiable.

<a href="https://github.com/wordup-bot/wordup">
  <img src="https://contrib.rocks/image?repo=wordup-bot/wordup" alt="WordUp Contributors"/>
</a>

---

## License

WordUp is licensed under the MIT license — [see here](./LICENSE).