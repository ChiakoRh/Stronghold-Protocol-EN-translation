## 2026-12-31

### Upstream merge

- Merged upstream 0.4.2 at [`41776f6c`](https://github.com/sganggs/Stronghold-Protocol/commit/41776f6cc7b644a809ea5133502fdd92b9baf5cc) into the English fork; the release notes are in [CHANGELOG.en.md](CHANGELOG.en.md). English interface text, generated data and golden files were refreshed for the merge.
- Fork-side decisions: the fork's official-effect motes and lane effects are kept, and the 0.4.2 update-news text is left for the upstream author.

Kind: player

Server cost:

| Measure | Typical | Worst case |
|---|---|---|
| Bandwidth out / in, per player | 0.002 / 0.0005 MB/s (0.17 / 0.04 GB/day) [unverified] | 0.01 / 0.001 MB/s [unverified] |
| Bandwidth out / in, per room (4 players) | 0.008 / 0.002 MB/s [unverified] | 0.04 / 0.004 MB/s [unverified] |
| Bandwidth out / in, 300 players | 0.6 / 0.15 MB/s (52 / 13 GB/day) [unverified] | 3 / 0.3 MB/s [unverified] |
| Server CPU | 0.5 % of one core [unverified] | 2 % [unverified] |
| Memory | 1 MB [unverified] | 4 MB [unverified] |
| Disk | 0 MB/day [unverified] | 0 MB/day [unverified] |
| Bot budget | 0 ms/round (host-browser bot, unchanged) [unverified] | 0 ms/round [unverified] |

- Cap: one update per unit per second, at most 32 units per room [unverified].
- Estimated from the upstream 0.4.2 merge diff; the fork adds no server features in this merge.
