# Fang card database

Every Yu-Gi-Oh! card in one JSON file, used by the Fang rules engine. Text and data only, no card images.

- `carte.json`: 14764 cards, one per line, sorted by id.
- `tavolo.txt`: the same cards as tab-separated text, read by the Fang table in VRChat.
- `versione.json`: source version, date, card count, size and SHA-256 of `carte.json`.

| Field | Meaning |
|---|---|
| `id`, `name`, `desc` | card number, English name, English text |
| `type`, `frameType`, `race`, `typeline`, `attribute`, `archetype` | classification |
| `level`, `atk`, `def`, `scale`, `linkval`, `linkmarkers` | monster values (`level` is the Rank for Xyz monsters) |
| `question_atk`, `question_def` | the printed value is "?" |
| `treated_as`, `konami_id`, `altri_id` | name it counts as, official database number, numbers of alternative artworks |
| `tcg_date`, `ocg_date`, `ban_tcg`, `ban_ocg`, `ban_goat` | release dates and card limits |

Data from the [YGOPRODeck API](https://ygoprodeck.com/api-guide/). Yu-Gi-Oh! and all card names and texts belong to Konami. Unofficial fan project, not affiliated with or endorsed by Konami or YGOPRODeck.
