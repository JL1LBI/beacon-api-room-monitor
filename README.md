# Beacon API Room Monitor

A one-file, read-only monitor for QSO One Beacon room owners/admins, built on the official **Beacon status API**.

Open `index.html` (or the GitHub Pages site), paste your own API key, and watch your room's participants, current talker, Last Heard, and 7-day over history — without joining the room. Each participant's route (`via`) is shown: RF hotspot / linked node-repeater / Web / app.

UI languages: **日本語 / English / Français / Русский** (switcher at the top; choice is remembered).

## Who this is for

Room owners/admins. The API only exposes participant/talker/history detail for rooms where **you** are owner/admin. For other public rooms it exposes only counts and whether someone is talking, which this tool does not display.

Official guide: https://qso1.net/guides/beacon-api

## How to use

1. Sign in at https://qso1.net/ and open your account page.
2. Open **Account > API keys** and create a key (starts with `qb1_`, shown only once, up to 5 keys, revocable any time).
3. Open this page and paste the key. It is stored only in your browser's `localStorage` (masked display, delete button included) and is sent only to `https://beacon-api.qso1.net` as the `X-API-Key` header.
4. Your rooms load automatically; Japan-X is preselected when present, otherwise pick a room. Refresh is 5-second polling (rate limit 60 requests/minute), with backoff on errors. Toggle the 7-day over history as needed. Raw JSON is available under Debug.

## Safety notes

- **Never publish or share your API key.** Anyone who knows it can read your room details. Do not paste it into chats, issues, or social media.
- This page itself contains no key. Sharing the page link is fine; each admin uses their own key in their own browser.
- Read-only: no audio, no PTT, no room changes. There is no WebSocket; polling is the official update model.

## 概要（日本語）

QSO One Beacon status API を使った、ルーム管理者向けの読み取り専用モニターです。自分のルームの参加者・送信中の局・Last Heard・7日分のover履歴を、ルームに入らずに確認できます。via（RF経由／ノード・レピーター経由／Web／アプリ）も表示します。キーは qso1.net の Account > API keys で発行し、このページに貼るだけです。キーはブラウザ内にだけ保存されます。**キーは公開・共有しないでください。**

## Aperçu (Français)

Moniteur en lecture seule pour les propriétaires/admins de salons Beacon, basé sur l'API officielle Beacon status de QSO One. Participants, émetteur en cours, Last Heard et historique des overs sur 7 jours, sans rejoindre le salon, avec le `via` de chacun (RF hotspot / node-relais / Web / application). Créez votre clé dans Account > API keys sur qso1.net et collez-la dans la page ; elle reste dans votre navigateur. **Ne publiez jamais votre clé.**

## Обзор (Русский)

Монитор только для чтения для владельцев/администраторов комнат Beacon на основе официального Beacon status API QSO One. Участники, текущий передающий, Last Heard и история over за 7 дней — без входа в комнату, с указанием маршрута (`via`) каждого: RF-хотспот / узел-ретранслятор / Web / приложение. Создайте ключ в Account > API keys на qso1.net и вставьте его на странице; ключ хранится только в вашем браузере. **Никогда не публикуйте свой ключ.**

## License / status

Experimental companion tool by JL1LBI. Not an official QSO One product. API behaviour may change; see the official guide above.
