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

## Community (Collabs, später Markierungen)
- Instagram läuft über Facebook-Login. Mit `options: {"media_relationship": "owned,collaborative"}` kommen auch Beiträge, bei denen gravity_card Mit-Autor ist.
- Pro Collab-Beitrag (`media_relationship = collaborative`) einen Eintrag in `community` anlegen: `date`, `platform: "instagram"`, `handle` = "@" + `media_owner_username`, `type: "collab"`, `caption` = erste Zeile der Beschreibung (gekürzt), `likes` = `media_like_count`, `url` = `media_permalink`. Reichweite liefert Instagram für Collabs nicht.
- `kind`: "influencer", wenn der Name in `influencer2026.js` (Feld nick) steht, "partner" bei Bikeparks und Medien, sonst "nutzer". Bei Unsicherheit "partner" und im Bericht erwähnen.
- Bereits vorhandene Einträge (gleiche `url`) nicht doppelt anlegen, aber Likes aktualisieren.
- Felder `media_collaborator_username` und `media_collaborator_invite_status` gehen nur für eigene Beiträge (`owned`), nicht zusammen mit `collaborative` abfragen.
- Markierungen (@gravity_card) und Hashtags liefert Windsor nicht.

## Community: Beiträge der Testimonials mit Bezug zur Gravity Card (Instagram Public)
- Konnektor `instagram_public`. In Windsor sind die zu beobachtenden Konten unter "Konto zum Folgen" eingetragen (Testimonials aus `influencer2026.js`, Feld nick).
- Felder: `profile_username`, `date`, `media_type`, `media_like_count`, `media_comments_count`, `media_permalink`, `media_caption`. Zeitraum: letzte 30 Tage.
- Einen Eintrag in `community` anlegen, wenn die Beschreibung (`media_caption`) `gravity_card`, `gravity card` oder `gravitycard` enthält (Groß-/Kleinschreibung egal). Windsor liefert die Beschreibungen ohne "@", eine Markierung ist deshalb nicht von der bloßen Nennung zu unterscheiden. `type`: "hashtag", wenn `#gravitycard` vorkommt, sonst "tag". `kind`: "influencer". `handle`: "@" + `profile_username`. `likes`: `media_like_count` (kann leer sein, wenn der Account Likes ausblendet). `url`: `media_permalink`.
- Nicht erkennbar: Markierungen im Bild selbst, Story-Erwähnungen, Beiträge von Konten, die nicht in der Liste stehen, private Konten und Nicht-Business-Konten.
- Beiträge, die schon als Collab (siehe oben) eingetragen sind, nicht doppelt anlegen (gleiche `url`).

- Aktuell eingetragene Konten in Windsor (Testversion, Limit 12): tommybedrich, regina.hfr, philipp_gatterer, david.meierr, wibmergabriel, matteobono91, helenefruhwirth, thisis.thanh, mo.jungaberle, dennisschroettermtb, luis_gerstner, melaniebianchi. Nicht eingetragen: nakidaii.mtb, mirkybedrich, vinny_mtb, diemtb, rosa_zierl, blondiebike.
