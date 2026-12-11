# QipIM

[Русская версия / Russian version](README.ru.md)

A revival of the abandoned **QIP Mobile** ICQ client for current Android. The goal is the original UI with a new,
OSCAR-only protocol core that runs on 64-bit Android.

> This project is not affiliated with QIP or its owners. "QIP" is a trademark of its respective owner and is
> used here only to describe where the code came from. The app is named **QipIM** and installs as
> `io.github.symnok.qipim`, so it can sit next to an original QIP install.

> QipIM for Android is the sister of [QipIM for Windows](https://github.com/Symnok/QipIM) (a QIP 2005 look-alike
> whose network core was ported from this app); both show to other clients as QipIM (client capability `QipIM`;) 
> QipIM uses layout elements of the original QIP Mobile (the placement of graphical elements, the names of buttons and icons) to stay as close to the original as possible.
> The user interface is based on QIP Mobile code; the OSCAR protocol implementation is new.
> The X-status icons have been replaced with open-source ones.

## Renamed from qip2026 (build 20)

The app was called **qip2026** up to build 19. From build 20 it is **QipIM**: application ID
`io.github.symnok.qipim`, Java package `io.github.symnok.qipim`, QipIM's icon, APKs `qipim-b<N>-debug.apk`,
and a new signing key. QipIM therefore installs as a new app next to an old qip2026 (it can't update it):
move profiles over with *Backup / Restore* on the accounts screen; chat history is not carried over.
The reaction capability (`qipim-reaction`) and message cookies (`QIM…`) changed too, so reactions don't
work between QipIM and old qip2026 builds.

**Signing:** builds are signed with `qipim-debug.keystore` at the repository root (git-ignored; keep a
copy safe). An APK signed with any other key won't install over QipIM.

> QipIM was developed with the help of Claude, Anthropic's AI assistant: reverse engineering the
> original APK, the new OSCAR core and the Android fixes were done together with Claude.

## SSL/TLS

Each profile has a **Use SSL/TLS** switch in its network settings (off for the presets). With it on,
the login, main (BOS) and avatar connections use TLS with the server name sent (SNI) and the
certificate checked against the host name; when the server gives the main server as an address,
the certificate name it sends with it (TLV 0x8D) is used, else the login server's name.
The **Jimm.Online** preset uses it: `icq.jimm.online` port 5193 with TLS, MD5 login (as the Jimm app
itself connects; 5190 there is plain text).

## Avatars

Avatars come the standard ICQ way, as in QipIM for Windows (and QIP 2005): a contact's presence (03/0B) carries its
BART id (TLV 0x1D), and when that id differs from the saved picture's, the picture is downloaded from the
server's avatar service (SSBI, family 0x10, reached with 01/04 → 01/05 and one 10/06 request per picture).
The profile's **own avatar** comes the same way from the server's own-info reply (01/0F) and is shown in
the accounts list. A contact that announces the "no icon" id, an empty BART list, or signs on without any
avatar information has its saved avatar removed. The profile's **avatar server** (HTTP,
`<url>/avatar/<uin>`, the Jasmine IM avatar proxy) is now only a fallback, used when the OSCAR server has
no avatar service or the SSBI download fails.

## X-statuses (since build 28)

ICQ X-statuses, as QIP shows them: a picture with a title and a text. QIP Mobile's own X-status dialog (the
X-status button next to the status) now works: the chosen one is announced on every ICQ account, at every login,
and kept with the words last used for each picture. Contacts' X-status pictures show in the contact list and the
chat, with their title under the name; QipIM asks for it (the "Xtraz" request QIP uses), one contact at a time, and
answers such requests for ours. Same protocol and table as QipIM for Windows (`core/XStatuses.java`).

Since build 47 every profile has its own X-status: long-tap a profile in the Accounts tab and choose
*Set x-status…* to set it for that profile only; the X-status button at the bottom still sets one for all
profiles. Each profile's X-status picture and title show under its name in the Accounts tab. Profiles from older
builds keep the X-status they had. A change is announced at once (with a status-flag nudge, since servers such as
kicq.ru pass on capability changes only with a status change - build 41).

## File transfer and pictures in the chat (since build 29)

Files (chat menu *Send file* / *File transfers*; received files go to Downloads/QipIM) now go **directly between
the clients first**, as QIP Infium and QipIM for Windows do it: QipIM opens a port and offers it, the contact's
client connects, or, when it cannot, asks QipIM to connect to it instead. Only when neither side can be reached does
the file go through the profile's ARS proxy (MandarinIM has `ars.mandarin.im`). So files also work on servers with
no proxy, whenever one side can be reached: the same Wi-Fi, a public address, or a forwarded port (on mobile data
the phone usually cannot be reached, but it can still connect out to the other side). Offers from other clients
are taken the same way. Settings → User Interface → *File transfer*: *Direct connection first* (on) and the port
(empty = any free one).

Pictures sent or received as files show in the chat as a preview under the "Received / Sent" line, and links to
pictures in messages (http/https, up to 5 MB, downloaded once into the app's cache) show their picture too; tap a
preview to open it in the phone's picture viewer. Settings → User Interface → *Show pictures in chat* (on).

## Block list and ignore list (since build 30)

A long tap on a contact (contact list) or a chat (chats list), and the chat's paperclip menu, offer **Block** and
**Ignore**, as in QipIM for Windows:

- **Block list** (kept on the phone, per profile): messages, authorization requests, files and typing notifications
  from the user are dropped without any notice.
- **Ignore list** (the server's SSI ignore list, the same list QipIM for Windows shows): messages still arrive and stay
  in the chat, but without a sound, a notification or an unread mark; authorization requests and files are refused.

Settings → Anti-spam lists both, with the profile of each entry; tap one to unblock it or take it off the ignore
list (the ignore list needs the profile online).

## Contact search (since build 31)

Search (ICQ) asks the server's white pages, as QipIM for Windows does: by UIN, by e-mail, or by nick / first / last
name (Advanced). Results show the nick, UIN, real name and, when the server gives them, gender and age; tap one to add
it. When a UIN search finds nobody (servers without a directory), the number itself is offered, so it can still be
added. A search needs the profile online and ends after 30 seconds at the latest. Before build 31 e-mail and advanced
search always failed with "requires network connection", and a "Searching..." dialog left open by that failure made the
next search hang.


Since build 51 the internal name "Reborn" is gone as well: the UI package is `io.github.symnok.qipim.app` (the old
`.reborn` merged into it), `QipRebornApplication`/`QipRebornService` are `QipImApplication`/`QipImService`, the smiley
classes are `SmileyPackManager`/`SmileyPack`, and the client capability sent to the server is `QipIM` instead of
`QipReborn`. The "QIP Labs" settings section is removed; its options (do not save history, delete old history, LED
colour) now stay at their defaults: history is saved and kept, the LED is green.

## Jabber (XMPP) (since build 60)

Add a profile and choose **Jabber/XMPP** in the account list, then enter the Jabber ID (`name@server`) as the login.
There are no server presets: the server comes from the Jabber ID through DNS SRV (Android 10 and newer; older Android
connects to the domain itself on port 5222). Enter another server and port under *Advanced* only when it differs.
The profile is shown as `Jabber-name@server`. The same features as in QipIM for Windows (`core/XmppSession.java`, a port
of its `xmpp.cpp`):

- TLS is required (STARTTLS, or direct TLS on port 5223); switch it off only for a server without TLS. The certificate
  must be valid for the Jabber domain. Login: SCRAM-SHA-256, SCRAM-SHA-1, or PLAIN (only over TLS).
- Roster with groups (contacts without a group are under *General*), presence (the highest-priority resource wins),
  one-to-one chat, typing notifications, offline messages with their original time, receipts answered,
  subscriptions shown as authorization requests, vCard details and avatars (XEP-0153, or the vCard photo when a
  contact does not announce one), keep-alive pings.
- Smileys go to Jabber contacts as Unicode emoji (QIP's codes are converted when sent).
- Files: *Send file* uploads through the server's HTTP File Upload (XEP-0363) and sends the link, which the contact's
  client shows as a file; a received file link (XEP-0066) shows in the chat (pictures with a preview).
- Other devices: with message carbons (XEP-0280) what you send and receive on another device shows up here too, and at
  login the server's message archive (XEP-0313) fills in what was exchanged while QipIM was off. Nothing comes twice;
  the first login only notes where the archive ends (older history is not imported).
- Adding a contact (since build 62): "Add contact" on a Jabber profile opens its own dialog instead of the ICQ search
  screen: Jabber ID, an optional name, and the group (pick one of the profile's or type a new name; "General" when the
  profile has none). The contact is asked for authorization when added.
- Not for Jabber (as in QipIM for Windows): group chats, search, editing your own vCard or avatar, privacy lists,
  X-statuses, reactions. Jabber has no invisible status, so the status list offers only Online, Free for chat, Away,
  N/A and Do not disturb. Passphrase Encryption works as on ICQ; OMEMO since build 63 (below).

## Terms of Use (since build 64)

After every installation and every update (once per build) QipIM shows its Terms of Use before it is used: beta
software without any guarantee, use at your own risk, no liability for damage, data loss or outages, no illegal use,
third-party servers, encryption without guarantee, no analytics, no affiliation with QIP, ICQ or Mail.ru. Accept
remembers the build; Decline closes QipIM. Text: `qipim_terms_text` in the strings (English, Russian, Ukrainian;
other languages get English); dialog: `ui/Terms.java`.


## OMEMO encryption for Jabber (since build 63)

One-to-one Jabber chats are end-to-end encrypted with OMEMO in its widely used form (namespace
`eu.siacs.conversations.axolotl`), the one Conversations, Gajim, Dino, Monal, Cheogram and Psi+ speak. The Signal
protocol itself is libsignal-protocol-java 2.8.1 (GPLv3, see [LICENSE](LICENSE)); QipIM adds the Jabber side
(`core/Omemo.java`, `core/OmemoStore.java`):
- Each Jabber profile gets its own OMEMO device (identity key, device id, 100 one-time pre-keys), made at the first
  login and kept in `omemo-<jid>.dat` next to the profiles; deleting the profile deletes it. The device is added to the
  account's device list and its key bundle is published through PEP, open to everyone.
- QipIM advertises entity capabilities (XEP-0115) with `...devicelist+notify`, so the server sends the contacts' device
  lists as they change; a chat that opens also looks its contact's list up.
- **Automatic**: a chat is encrypted when the contact has OMEMO devices, as in Conversations. The chat's paperclip menu
  has "OMEMO encryption" (automatic / always on / off) and "Fingerprints". When encryption is on and cannot be done (no
  devices, no usable keys, devices not trusted), the message is **not** sent and the profile says why; nothing goes out
  in plain text by accident. Passphrase Encryption, when set for a chat, comes first.
- Messages go to all of the contact's trusted devices and to the account's own other devices, and are decrypted live,
  as carbons and from the message archive. Encrypted messages show the lock; one not encrypted for this device says so.
- Trust: new devices are trusted blindly until a device of that contact is verified ("blind trust before
  verification"); then new devices wait. In "Fingerprints" each device has a box: ticked = verified, cleared = not
  trusted (gets no messages). A device whose key changes is no longer trusted.
- Not done: group chats (MUC), OMEMO for file uploads (aesgcm:// links), the newer OMEMO 2 (`urn:xmpp:omemo:2`).

Tested on the desktop: two QipIM sessions through a small XMPP router (Alice with two devices, Bob restarting from his
key file, a contact without OMEMO, a distrusted device); all 32 checks pass.

## Auto away (since build 61)

**Settings - Device - Auto away**: Off, 5 (the default), 10, 15 or 30 minutes. That long after the screen turns off,
every profile that is Online or Free for chat goes Away (ICQ and Jabber); when the screen turns on, they go back.
Profiles set to another status or offline are left alone, and changing a profile's status yourself ends auto-away for
it. Auto-away is never saved: a restart connects with the status you chose. A profile that reconnects while the screen
is off does so as Away. The timer is an alarm that also fires while the phone dozes (`AutoAway.java`, run by the
messaging service). While QipIM is not running nothing can change; the servers then show the profiles offline.

## Idle icon in the status bar (since build 58)

The status-bar icon of the plain "connected" notification is now a hollow bubble (outline with three dots), while the
new-message icon stays the filled bubble with three bars, so the two are easy to tell apart on a small screen
(`tools/make_stat_hollow.py`, also used by `tools/make_ui.py`).

## "Mark as read" in the notification (since build 56)

While QipIM's notification shows an unread chat, it has a *Mark as read* button: it marks that chat as read without opening
it (a short message can be read in the shade already). The notification then shows the next unread chat, or goes
back to the plain QipIM one when none is left. Since build 59 the notification has two blue buttons like Telegram's:
*Reply to <sender>* on the left (type the answer right in the shade, Android 7+) and *Mark as read* on the right;
both mark the chat as read.

## Quotes (since build 54)

*Quote* in a message's menu puts a block into the input field: a blue bar on the left, the author's name in bold
blue, then the quoted text, with the cursor below it for the reply. When sent, every line of the block starts with
"> " (the first one is "Name:"), so other clients see a normal text quote; QipIM shows such "> " lines in the chat as
the same bar block. Before build 54 only the first line got ">". The input field now also uses the chat text size
from the settings. Since build 55 there is half a line of space between the quote and the reply.

## Uploading your avatar (since build 52)

Long-tap a profile in the Accounts tab and choose *Upload avatar…*, then pick a picture. QipIM takes its middle
square, makes a 64x64 JPEG of at most 7 KB (the size ICQ-era clients such as QIP 2005 show) and sets it the ICQ way:
the server-side buddy-icon record (SSI type 0x14, name "1", TLV 0xD5 = MD5 of the picture) is added or updated, the
picture goes to the avatar service with 10/02 (answered by 10/03), and a status-flag nudge makes servers like kicq.ru
pass the new avatar on. If the server asks for the picture again (01/21 with flag 0x40), it is sent again. The profile
must be online and its server must offer the avatar service (family 0x10); otherwise QipIM says so.

## Chats grouped by profile (since build 49)

The Chats tab groups the open chats by profile, like the contact list: a blue bar with the profile's name and its
number of open chats, then that profile's chats. Tap a bar to fold or unfold its chats; long-tap does nothing on a bar.
Profiles with no open chats get no bar.

## Own icons (since build 33)

The ICQ status icons are the QipIM logo bubble in five colours (green online, red offline, orange connecting/busy,
blue invisible, grey not in the list) instead of QIP Mobile's flowers, and the Accounts / Contacts / Chats tabs have
new icons. The QIP logo in the main screen's top-left corner is gone (build 32). `tools/make_icons.py` draws them:
`python tools/make_icons.py install app/src/main/res`.
Since build 34 the top bar is blue (`tools/make_bars.py`). Since build 35 a profile in the contact list is a deep blue
bar with a white arrow, and a group has no bar: dark name, grey count, blue arrow and a thin line under it.
Since build 36 all other QIP Mobile artwork is replaced too (`tools/make_ui.py`): start screen and logo, notification
icons, own-status icons (the logo bubble in a colour with a symbol), buttons, fields, checkboxes, popups, title bars
and menu icons. Since build 38 the five sounds are QipIM's own too, synthesised from pure tones by
`tools/make_sounds.py` (incoming message: a dull knock). QIP's original files are kept, under their own names, in
`qip-originals/` (not built into the app). The smileys are QIP's originals (the Kolobok smileys, back since build 44).
The X-status pictures are Noto Emoji since build 63 (`tools/make_xstatus.py`, see "X-status pictures" below); QIP
Mobile's X-status icons are only kept in `qip-originals/`. QipIM's own drawn smileys tried in builds 42-43 are kept,
not built in, in `qipim-artwork/` (`tools/draw_smileys.py`); copying them into `app/src/main` brings them back (they
also need the 48 px source densities in `SmileyPackManager.getSourceDensityForSmileys`).

## Passphrase Encryption

Per chat, opt-in: tap the paperclip at the top of a chat → **Passphrase Encryption**, enter the
passphrase your contact also uses. Message text then travels encrypted; the server sees only
ciphertext. The scheme is the one of JasmineIM (Symnok's fork), SimpleOKM and Komet, so they
interoperate: Argon2id (64 MiB, 3 passes) turns the passphrase into a key, each message is
ChaCha20-Poly1305 with a random nonce, sent as Russian-letter Base32. Received encrypted messages
show a 🔒; the chat header shows 🔒 while it is on. Limits: no forward secrecy, the passphrase is
stored in the app's private storage, metadata (who, when, size) stays visible to the server.
OTR may be added later as a separate option.

## Reactions

**Off by default**: turn on in Settings → User interface → Chat options → *Enable Reactions*. Whether they
get through depends on the server: the MandarinIM server doesn't pass these packets on and doesn't send its own
reactions to OSCAR clients.

Tap a message: a row of reactions appears above it (Telegram emoji first, then the QIP smileys,
scroll sideways). The chosen reaction shows as a chip under the message on both sides; tap the same
reaction again to remove it. One reaction per side per message.

OSCAR has no reactions, so this is a QipIM extension: a message is named by its 8-byte ICBM cookie,
which both sides see. QipIM sends its own messages with the cookie `QIM<part><message id>` and keeps the
cookies of received messages. A reaction travels as a channel-2 rendezvous with the capability
`qipim-reaction` (`716970696D2D7265616374696F6E0000`) and TLV 0x2711 =
`{"v":1,"msg":"<cookie hex>","r":"<emoji or smiley code, empty = removed>"}`. Other clients ignore it.
Reactions are delivered only while the contact is online. Messages received before build 15 have no
stored cookie and can't take a reaction.

Packets the core doesn't understand are logged under the tag `qipim/Probe` (hex), to learn how other
clients (e.g. MandarinIM) send their extensions.

## X-status pictures (since build 63)

X-status pictures: Noto Emoji © Google, Apache License 2.0 - [github.com/googlefonts/noto-emoji](https://github.com/googlefonts/noto-emoji). Made with `tools/make_xstatus.py` (emoji per picture in `tools/xstatus_map.py`); QIP's originals are kept in `qip-originals/`.

## Smileys

Copyright © Aiwan. Kolobok Smileys - [www.kolobok.us](http://www.kolobok.us)

Smileys in messages and in the input field are drawn at twice the size of the QIP smiley pack
(`AnimatedSmileySpan.SCALE`), as other clients show them.

## Backup / Restore of accounts

On the accounts screen, **Backup / Restore** (next to *Add account*) saves the profiles (number, account
name, network settings) to a file you choose with the system file picker, and restores them from one; no
storage permission is needed. With a passphrase the backup also contains the passwords and is encrypted
(Argon2id 64 MiB / 3 passes with a random salt, ChaCha20-Poly1305); without one it is plain JSON and the
passwords are left out. On restore, an account with the same number on the same server is updated, any
other is added. Contact lists are not in the backup: they come from the server.

## License

QipIM is licensed under the GNU General Public License version 3 ([COPYING](COPYING)), with
additional terms under its section 7. See [LICENSE](LICENSE). This includes the voice-call code
(Jabber/Jingle and OSCAR/ICQ).

What this means for a fork:

- You may change, share and sell it, but you must publish the complete source code of your app
  under the same license, including any licensing or activation code. A closed or key-locked app
  built on QipIM breaks the license.
- Keep this attribution in your app's About screen and in your README:
  **Based on QipIM by Symnok - https://github.com/Symnok/QipIM-Android**
- Use your own app name and your own application ID (not `io.github.symnok.qipim`).

## Status

| Stage | What | State |
|---|---|---|
| 1 | Decompiled `Qip.apk` into a buildable Gradle project, decompiler damage fixed | done |
| 2 | Android-layer modernization (keep-alive, notifications, permissions, profiles and open chats kept) | done |
| 4 | New Java OSCAR core (`io.github.symnok.qipim.core`) behind the unchanged UI core interface (now `io.github.symnok.qipim.lib`); `libqipcore.so` removed | done, in testing |
| 4b | Avatars (SSBI family 0x10, HTTP avatar server as fallback), moving contacts between groups, account names, contact list grouped by account, OFT2 file transfer, direct between the clients first and over the ARS proxy otherwise (`FileTransfers`; chat menu "Send file" / "File transfers", received files go to Downloads/QipIM), picture previews in the chat | done, in testing |
| 3 | Remove the remaining QIP/Jabber/VK/Mail.ru screens and strings from the UI | next |
| 5 | Raise targetSdk to 29+, AndroidX, directory search | planned |

## Building

Requirements: Android Studio (Koala or newer) or JDK 17 plus the Android SDK with platform 34.

```
gradlew.bat assembleDebug        (Windows)
./gradlew assembleDebug          (Linux/macOS)
```

The APK lands in `app/build/outputs/apk/debug/`. There is no native code, so the same APK runs on 32-bit
and 64-bit devices, Android 6 and newer (tested for Android 10+).

`dist/` holds test APKs built outside Gradle (aapt2 + javac + dx, debug-signed) from exactly this source tree,
named `qipim-b<N>-debug.apk`. The build number `N` lives in `version.properties`: it is raised for every
build handed out and becomes `versionCode` and the `-b<N>` suffix of `versionName` (shown in About). Gradle reads
the same file and names its APKs `qipim-b<N>-<buildType>.apk`.

## Layout

```
app/src/main/java/io/github/symnok/qipim/lib/     the UI's core interface (formerly JNI to libqipcore.so), now Java calling the new core
app/src/main/java/io/github/symnok/qipim/core/   the OSCAR core: OscarSession (protocol), Core (profiles, roster,
                                     events to the UI), OscarNetwork (per-profile network presets)
app/src/main/java/io/github/symnok/qipim/app/     the UI, service, history DB and helpers (decompiled)
app/src/main/java/com/seppius/...    plural-rules helper library (decompiled)
app/src/main/java/com/slidinglayer/  SlidingLayer widget (decompiled)
app/src/main/java/io/github/symnok/qipim/   new code written for QipIM
app/libs/support-v4-qip.jar          the Support Library v4 classes that shipped inside the original APK
```

## The core

- Profiles, rosters and network settings are stored in the app's files directory (`qipim-core.json`).
- Each profile has its own network: preset (Generic OSCAR, KICQ, MandarinIM, Nina.Chat, Logon.Chat,
  Jimm.Online, CrossTalk — `crosstalk.im` port 5190, plain, MD5 login, as in QipIM for Windows),
  OSCAR server/port, TLS, login method (XOR / MD5 / legacy MD5), ARS proxy and avatar server. Edit them in
  the profile's settings. Presets follow Jasmine IM's `OscarNetwork`.
- The same UIN can be added once per server (e.g. the same number on KICQ and on CrossTalk). A second
  profile with an existing UIN is known to the UI as `UIN@server`, so its history, stored messages and
  passphrases stay apart from the first one's; the first keeps the plain UIN and its history.
- Implemented: login, roster (SSI) incl. add/remove contact, add group, rename, presence, status,
  messages on channels 1/2/4, offline messages, delivery acks, typing, auth requests, keep-alive driven by
  the service alarm, automatic reconnect with back-off.
- Not yet: directory search (search by UIN works), xStatus.

## What changed from the original APK

Stage 1 (decompile fixes, behaviour-preserving):
- Fixed code jadx could not decompile correctly: `SmileyPackManager.prepareSmileys`,
  `HistoryHelper.extendWithAttachments`, `MetacontactEditorFragment` save dialog,
  `ImportantUIEventsManager.getNextEvent(int)` (the decompiler had dropped the actual get/remove),
  `ChatFragment.onLoadFinished`, `CountryCodes` static init, three SMS-confirmation threads.
- `GifReader.decodeImageData` (animated smileys) rewritten as the standard GIF LZW decoder.
- `GifReader.readContents`: jadx had dropped the `break` after the extension-block switch, so every GIF
  fell through into the image reader and failed; no smiley loaded (empty smiley list, `:)` shown as text).
- jadx had turned the literal `false` into `$assertionsDisabled` in `Contact` and `HistoryHelper`;
  on Android that evaluates to `true`, so these were real behaviour bugs. Restored to `false`.
- jadx had turned character constants (`'"'`, `'&'`, `'\''`, GIF block codes) into `R.styleable` references; restored.
- Recreated the `SlidingLayer` `declare-styleable` (not kept in compiled APKs).
- Removed the duplicate, unused `util.mobile_reg` package (`util.registration` is the live copy).
- APIs removed from the SDK: Apache HttpClient → `HttpURLConnection`, `FloatMath` → `Math`,
  `Notification.setLatestEventInfo` → `Notification.Builder`.

Stage 2 (Android 10+ with the original core):
- targetSdk 7→23 and minSdk 7→23 (minSdk can't exceed targetSdk; becomes 29 in stage 5). API 23 is the
  lowest target Android 14 will install; the new core raised it to 24, the lowest Android 15, 16 and 17
  install.
- `native/sslshim`: replacement `libssl.so`/`libcrypto.so` for the original core. Since Android 10 the
  platform's copies live in the Conscrypt APEX and apps can't load them, so the original core failed with
  `UnsatisfiedLinkError: library "libcrypto.so" not found`. The core only uses 15 OpenSSL 1.0 functions;
  the shim provides them. TLS connections fail cleanly (plain OSCAR works) until the new core replaces it.
- Keep-alive alarm: `AlarmManager.set()` → `setExactAndAllowWhileIdle()` so OSCAR keep-alives still fire in
  Doze and the server doesn't drop the session. The alarm intent is now package-scoped.
- Notification channel for Android 8+, used by the foreground-service notification and message alerts.
- Service started with `startService()` while targetSdk < 26, and `startForeground()` on every start command.
- On first start the main screen asks for the storage permission (history/settings import) and, once,
  for an exemption from battery optimization.
- New application ID and provider authorities (`io.github.symnok.qipim.*`) so it doesn't collide with an
  installed original. App and service are labelled QipIM.
- Removed a manifest entry for an HTC activity that isn't in the APK; set `android:exported` explicitly.

## Known issues / not yet verified

- Not yet run on a device. The build compiles and links, but behaviour is unverified.
- Decompiled code can carry subtle errors jadx didn't flag. Any oddity is worth checking against the
  original APK.
- Other strings in the UI still say "QIP" (about screen, QIP-account screens). Those screens go away or get
  reworded in stage 3.

## Source code:
  https://github.com/Symnok/JasmineNG
