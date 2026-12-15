# Variants Privacy Policy

**Last updated 15 December 2026**

Variants is a collectible card game on Root. This policy explains what happens to your information when you play, what other players can see and how to request a correction or deletion.

For privacy requests, use [Root Support](https://www.rootapp.com/support) or open **Profile → Privacy and requests** in the game. For help with the game, contact the Variants developer through the **Overseas** support community on Root.

## Who handles your information

Root Communications, Inc. is the data controller for personal information processed through the Root Developer Platform. The Variants developer acts as Root's processor and handles that information on Root's instructions to operate the game. The [Root Privacy Policy](https://www.rootapp.com/privacy-policy) explains how Root handles your account and its platform services.

## What Variants collects and why

- **Account and community** — Your Root user ID, the ID of the community where you play, when you first joined the game, and a randomly generated public collector ID and name. Recognize your account, load the right community's save, check access and let players find one another.
- **Collection** — Card and character IDs, ownership, claim and issue records, rarity, generation, First Edition status, favorites, frames, wishlist, discoveries, recycling and evolution history. Restore your collection, display your showcase, track card origins and prevent duplicate claims or reuse of consumed cards.
- **Credits and exchanges** — Credit balance, daily rewards and streaks, transaction amounts, resulting balances, reasons, references, dates, listings, offers, participants, cards, prices and outcomes. Run the virtual economy, settle trades and sales, and check that rewards and transfers are applied once.
- **Battles and progression** — Saved teams, challenges, matchmaking requests, opponents, training difficulty, battle state, recent actions, results, ratings, seasonal records, XP, missions, titles, achievements and rewards. Resume matches, display history and standings, match opponents and calculate progression.
- **Game activity** — Cooldowns, timestamps, request identifiers, card reservations, in-game notifications and read status. Enforce game rules, prevent repeated actions and show updates in your inbox.

The server uses a hash of the community ID to check that maintenance is applied to the correct installation. It retains account-linked hashes of used request codes to prevent replay after the original records expire.

The server also processes search terms and filters to return results. Variants does not save a search history in its game tables. It uses temporary request counters in server memory to limit excessive requests.

The game does not ask for your Root password, email address or payment details. Credits are in-game currency. Root's SDK can supply community, channel, membership and role information and maintains its own community and role records. Variants does not read community chat or direct messages for gameplay.

## What other people can see

- **Players in the same community** can see your collector ID and name, equipped title, collection totals, First Edition count, completion, showcased favorites, open market listings and applicable Ranked standings. Marking a card as a favorite adds it to your public showcase. Removing the favorite takes it off the showcase.
- **Shared drops** show available and claimed cards. The board tells you which drops and claims are yours. Wishlist demand is shown as a count. The game does not publish a list of who wished for a character.
- **Trading partners, buyers and sellers** can see the terms, status and history of exchanges they participate in. **Battle participants** can see their opponent's collector name, participating cards, combat actions and results.
- **Your account views** include your full collection, wallet ledger, individual wishlist, saved formations and inbox. Other players do not receive those views through the game's community features. The game uses collector names instead of displaying Root user IDs on leaderboards.

## Storage, access and security

Root hosts the game server and provides a separate SQLite database for each community. Your collection, Credits and progress are specific to that community. Root operates the hosting and backup systems. The developer may process game records to operate and troubleshoot Variants and assist Root with privacy requests.

Variants uses the identity supplied by Root and checks the community, ownership and participants on the server. Database transactions and duplicate-request checks protect claims, Credit transfers, trades and battle rewards.

The production game uses Root's services for identity, communication and storage. It has no separate advertising, analytics, payment or external portrait service receiving player information. Variants does not sell player data or use it for advertising. Information may also be disclosed when required by law.

## How long information is kept

We keep the information needed to restore your save and run the game while your save is in use. This includes your profile, cards and claim history, progression and seasonal totals, cooldowns, open exchanges, replay checks, and the Credits ledger used to reconcile your balance. There is no automatic account wipe for inactivity. We review continued need at least annually and remove information sooner when its purpose ends. Leaving a community or starting a new season does not by itself erase a save.

The hosted server checks for expired records at startup and every 24 hours while running. If the server is offline, cleanup resumes at startup. These are the normal cleanup thresholds.

- **24 hours** after a drop expires, an invitation or queue entry closes without a match, or an Arena request is recorded, the server removes the details used to handle late or repeated requests. Drops expire after 60 seconds.
- **30 days** after creation for notifications and after completion for training battles. Starting training can remove old practice sessions sooner.
- **35 days** after the end of a daily or weekly mission period for its progress details.
- **90 days** after multiplayer battles end for detailed histories and individual results. The game keeps lifetime totals and achievement progress.
- **180 days** after exchanges close for trade and marketplace histories used to review transactions.

Earlier deletion takes priority. Under [Root's Developer Terms and Data Processing Addendum](https://www.rootapp.com/developer-terms-of-service), we must promptly correct or erase information as requested by you or Root, remove data that is no longer needed, and delete affected data when a community removes Variants, the game closes or the law requires deletion. Only a legal requirement can justify keeping data beyond required deletion. Root manages hosted backups. We cannot give a specific backup expiry date or confirm automatic erasure on uninstall.

**When your save is erased**, you lose your collection, Credits, ledger and progress in that community. The procedure clears shared exchanges and battles involving your account and releases reservations. Other players keep cards already transferred to them, their own balances and transaction entries, and results without a link to your account. Generation counters prevent previously issued numbers from being reused. Opening the game again can create a fresh save.

**On your device**, sound, volume and motion preferences remain until you change them or clear local storage. Clearing these settings does not erase your server save.

## Request access, correction or deletion

1. Open the [Root Support form](https://www.rootapp.com/support). Identify **Variants** and say whether you want to access, correct or delete your game data.
2. Name the affected Root community or communities. If available, include the collector name shown under **Profile** so the relevant save can be identified.
3. Specify which records the request concerns or say that it covers all your Variants data. You can request deletion of game data separately from closing your Root account.

Submit the form to send your request. Opening the link does not send your player information or create a ticket. Root handles verification and the response. The developer promptly forwards any personal data request received directly, including through **Overseas**, to Root Support and directs the requester to Root. The developer makes changes on Root's instructions. Correcting a collector name replaces the old collector ID and name. When a Credits balance needs correction, the game appends a correcting entry and preserves the original transactions until erasure.

Please keep personal details out of public community posts and GitHub issues. Never send passwords or authentication tokens with a request.
