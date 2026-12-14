# VERSE 1.4.7 – Connect preview

Upgrade from 1.4.6 as usual, keep /data. Opens /connect/ after owner login. Create a token and paste into the Windows application. Token is scoped to event ingestion and can be revoked. Existing finance, missions and trade engine are unchanged. No updater yet. The page lists the most recent 60 observations. Events are deduplicated and stored in separate SQLite tables. Unknown location and resource codes remain raw game data identifiers, not player IDs.
