# Aktualisierung der Daten (data.js)

Quelle: Windsor.ai (Konnektoren `instagram`, Konto gravity_card, und `tiktok_organic`, Konto Gravity Card).
Facebook: Konnektor `facebook_organic`, Seite Gravity Card (ID 1713459262305637). Followers `page_follows`, Aufrufe `page_impressions`, Interaktionen `page_post_engagements`, Beiträge aus `post_id`, `post_created_time`, `post_message_oneline`, `post_engagements`, `post_impressions`. Beitragslink: https://www.facebook.com/1713459262305637/posts/<Teil nach dem Unterstrich der post_id>.

Windsor liefert in der Testphase nur die letzten 30 Tage. Deshalb wöchentlich aktualisieren und nichts überschreiben, was schon in data.js steht.

## Regeln
- `months`: Monate als "JJJJ-MM". Neuer Monat = neue Position in allen Arrays (followers, reach, engagement, posts).
- `social.followers`: Stand zum Monatsende (aktueller Monat: heutiger Stand). Instagram `followers_count`, TikTok `total_followers_count`.
- `social.reach` (in der Seite "Aufrufe"): Summe der Tageswerte. Instagram `views`, TikTok `video_views`.
- `social.engagement`: Instagram `total_interactions`, TikTok `likes + comments + shares` (Kontoebene, pro Tag summiert).
- `social.posts`: Anzahl Beiträge im Monat. Instagram: Feed-Posts und Reels (keine Stories). TikTok: Videos.
- `social.top`: Beste Beiträge nach Interaktionen. Instagram: `media_like_count + media_comments_count + media_shares + media_saved`. TikTok: `video_likes + video_comments + video_shares`. Reichweite: `media_reach` bzw. `video_reach`. Link: `media_permalink` bzw. `video_share_url` (ohne Parameter). Alte Einträge behalten, neue ergänzen, nach Interaktionen sortieren, höchstens 20.
- Den laufenden (unvollständigen) Monat bei jedem Lauf neu berechnen. Abgeschlossene Monate nicht mehr ändern.
- `updated` auf das heutige Datum setzen. `partial` und `note` entfernen, sobald nur noch vollständige Monate vorliegen.
- Nur aggregierte Zahlen und öffentliche Beitragslinks speichern. Keine Nachrichten, keine privaten Daten.
