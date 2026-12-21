# Wavestream Catalog

Wavestream reads film song and album metadata over HTTPS. These feeds contain no audio files, user profiles or listening history. They require no account.

| Language | Release Radar | New Releases |
| --- | --- | --- |
| Telugu | [telugu.json](https://raw.githubusercontent.com/chinturavula-a11y/Wavestream-Catalog/main/feeds/radar/telugu.json) | [telugu.json](https://raw.githubusercontent.com/chinturavula-a11y/Wavestream-Catalog/main/feeds/albums/telugu.json) |
| Tamil | [tamil.json](https://raw.githubusercontent.com/chinturavula-a11y/Wavestream-Catalog/main/feeds/radar/tamil.json) | [tamil.json](https://raw.githubusercontent.com/chinturavula-a11y/Wavestream-Catalog/main/feeds/albums/tamil.json) |
| Hindi | [hindi.json](https://raw.githubusercontent.com/chinturavula-a11y/Wavestream-Catalog/main/feeds/radar/hindi.json) | [hindi.json](https://raw.githubusercontent.com/chinturavula-a11y/Wavestream-Catalog/main/feeds/albums/hindi.json) |

Release Radar checks Apple Music India’s regional Best New Songs selections every three hours. It preserves the order of qualifying film songs and matches them to YouTube Music audio. An unmatched entry opens search in the app.

New Releases checks regional soundtrack and film single metadata every six hours. Albums are eligible for twelve months from their music release dates.

Schedules are in UTC and can be delayed. A failed language check keeps its previous snapshot. Unchanged feeds do not create commits. Run **Check public catalog downloads** from Actions to test all six URLs without authentication.
