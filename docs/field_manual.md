# GarterPass DOT — Field Operations Manual
### Mobile Survey App v2.3.1 (build 441)
**Internal use only — not for distribution to contractors**

---

> **NOTE from Priya:** this doc is still like 70% done, i have to finish the chain-of-custody section before the Caltrans walkthrough on the 17th. if you're reading this and you needed the CoC stuff already, call me. — P.S.

---

## Before You Leave the Truck

Install the app. Seriously. Every single time someone shows up without it installed and we lose two hours. The APK is on the shared drive under `/field_ops/releases/garterpass_v2.3.1_prod.apk`. iOS build is still pending because Jakub is fighting with App Store review again (see ticket #2291).

Make sure your device has:
- Battery above 80% (the GPS drains it fast, no really, fast)
- Offline basemap downloaded for your survey zone — Settings → Maps → Cache Zone
- Bluetooth enabled (for the Bluetooth thermometer integration, see section 4)
- Your assigned field ID loaded — ask dispatch if you don't have one

Log in with your DOT credentials. If the login screen shows `AUTH_FALLBACK_MODE` in red, stop and call the office. That means the cert chain is broken again and your submissions won't sync. Do not continue working in that state. We had someone do 40 waypoints offline and none of them came through. I am still angry about this.

---

## Section 1 — Starting a Survey Session

Open the app. Tap **New Survey** on the home screen.

You'll be prompted to select:

1. **Project code** — this should be pre-populated from your assignment. If it isn't, it means dispatch didn't push your roster yet. Pull down to refresh or enter the code manually (format: `DOT-[STATE]-[YEAR]-[SEQ]`, e.g. `DOT-NV-2026-008`).
2. **Survey type** — choose from:
   - *Pre-construction baseline*
   - *Active relocation*
   - *Post-relocation monitoring*
   - *Incidental encounter* (rare, but it happens)
3. **Weather conditions** — tap each field, don't skip them. The USFWS reviewer specifically complained about missing weather data on the I-80 project and we had to resubmit everything. Don't make that happen again.
4. **Team lead** — your name. Not Marcus's name. Your name.

Tap **Begin Session**. The app will acquire GPS lock — wait for the accuracy indicator to show ≤ 5m before you start moving. If you're under tree cover and it won't get below 12m, that's okay for a walking waypoint but flag it in the notes.

---

## Section 2 — Recording GPS Waypoints

Every animal contact gets a waypoint. Every. One.

Tap the **+** button (bottom center, big orange one, you can't miss it) or press the volume-up button if you've enabled the hardware shortcut (Settings → Accessibility → Hardware Shutter).

The waypoint form opens. Fields:

| Field | Required | Notes |
|---|---|---|
| Species | yes | see species list below |
| Life stage | yes | adult / subadult / juvenile / egg mass |
| Count | yes | individuals observed |
| Substrate | yes | burrow / rock / open ground / road surface / water |
| Behavior | no | basking / foraging / transit / defensive / unknown |
| Associated habitat | no | free text, be specific |
| Notes | no | put anything weird here |

Tap **Record Location** — do NOT move your feet while it's averaging. It takes 8 seconds. I know 8 seconds feels long. Stand still.

The waypoint gets assigned a UUID automatically. Write the last 6 characters on your paper backup sheet. Yes we still use paper backup. No this is not up for debate. USFWS requires a physical chain of custody for any relocated specimen.

### Species Quick Codes

The app lets you type these codes instead of scrolling the full list:

- `THAM-E` — *Thamnophis elegans* (western terrestrial garter snake)
- `THAM-S` — *Thamnophis sirtalis* (common garter snake)
- `THAM-G` — *Thamnophis gigas* (giant garter snake — **ESA listed, extra steps required, see Section 5**)
- `THAM-A` — *Thamnophis atratus* (aquatic garter snake)
- `COLU-C` — *Coluber constrictor* (racer, non-target but log it anyway)
- `UNK` — unknown / not safely approachable

> TODO: add *Thamnophis hammondii* to this list, Marcus said he's seen them in zone 4 and they're not in the dropdown yet. filed as #2308 but it's been sitting there since March.

---

## Section 3 — Photographing Specimens

Every waypoint with an animal contact needs at least **3 photos**:

1. **Habitat/context shot** — zoom out, show the surrounding area, capture any markers or stakes you've placed
2. **Dorsal ID shot** — animal from above, natural light preferred, flash if necessary. Get the head, full body, tail tip if possible
3. **Scale reference shot** — same angle, with your ruler or your hand in frame for scale

If the animal is in hand (relocation scenario), also take:
- Ventral shot (underside, for pattern ID)
- Cloacal photo if sexing is required by the project permit

The app camera opens automatically when you tap **Add Photos** on the waypoint. Do NOT use your phone's native camera — the metadata won't attach to the waypoint correctly and we can't use those photos for the permit record. I've explained this at every training. Priya has explained this. We put it in the last version of this manual. Please use the app camera.

Photos are geotagged, timestamped, and linked to the waypoint UUID. They upload over WiFi when you're back in range, or immediately if you have cell signal. Do not delete them from your device until you've confirmed sync in the **Session Summary** screen.

### Bad Photo Examples

I was going to put example images here. I don't have them formatted yet. For now: if the snake is blurry, retake it. If you can't see the head, retake it. If it's just a photo of your boot, delete it and try again. Use your judgment. You're a biologist, you know what a usable ID photo looks like.

---

## Section 4 — Temperature & Microhabitat Logging

For *T. gigas* and any other listed species, body temperature is required per permit condition 7(c)(ii).

Pair the Thermoworks Bluetooth probe via Settings → Devices → Add Thermometer. Once paired it shows up in the waypoint form automatically. Tap **Measure** and hold the probe near the animal's cloaca (do not contact) for 10 seconds.

Substrate surface temp is also captured automatically using the phone's IR sensor if you have a Pixel 7 or newer. On older devices you have to enter it manually. The field is labeled *T_substrate*.

> **Обязательно** record both air temp and substrate temp. The AI system on the backend uses these to generate the thermal profile summary. If one is missing the report errors out and someone (me) has to fix it by hand.

---

## Section 5 — Giant Garter Snake Protocol (ESA Listed)

Stop. If you have positively identified *Thamnophis gigas*, you need to:

1. Do not handle the animal without your ESA take authorization in hand. It should be in your permit packet. If you left it in the truck, go get it. I am not kidding.
2. Tap **Initiate ESA Contact** in the waypoint form. This flags the record for immediate supervisor review.
3. The app will prompt you to call the Biological Monitor on duty. Do this.
4. Fill out the extended observation form — it has different fields than a standard waypoint. Don't skip the microhabitat characterization section even though it's long.
5. If relocation is authorized, proceed to Section 6.

Do NOT relocate a giant garter snake on your own authority. Even if you've done it before. Even if it seems obvious. The permit language is very specific and we are not risking a section 9 violation.

---

## Section 6 — Documenting Relocation Releases

Chain of custody starts the moment you pick up an animal. This is the part that actually matters for legal defensibility.

### Capture

1. Log the capture waypoint (Section 2)
2. Photograph the animal in situ before handling (Section 3)
3. Place the animal in a numbered cloth bag. Write the waypoint UUID's last 6 characters on the bag tag in permanent marker
4. In the app: tap **Begin Relocation**, enter the bag number, confirm the UUID
5. The app generates a **Custody Record ID** — this is different from the waypoint UUID. Write this one down too.

### Transport

Keep bags in a temperature-controlled cooler (target range 12–18°C). The app can log cooler temps via the Bluetooth probe if you want to track this — tap the cooler icon in the active session dashboard. It's optional but recommended for anything over a 2 hour transport.

Max transport time before release: **4 hours** unless the supervising biologist authorizes an extension in writing.

### Release

Navigate to the release site. The app will show you the approved release polygon on the map — releases must occur within this polygon. If the polygon doesn't load (it needs cell signal the first time, after that it caches), do not release until you've confirmed the location.

At the release site:

1. Tap **Record Release** — the app opens a release form
2. Confirm you're inside the approved polygon (green border means yes)
3. Photograph the animal being released, with habitat visible
4. Record any observations (behavior on release, direction of travel if observable)
5. Tap **Close Custody** — this timestamps and seals the chain of custody record

The sealed record cannot be edited after this point. If you made an error, flag it in the notes field, submit as-is, and contact the office to file a correction. We have a correction process. Use it. Do not try to delete records.

> // TODO: add the correction form link here, Fatima was supposed to send it over — checked on June 30th and still nothing, following up

---

## Section 7 — End of Day Sync & Quality Check

Before you leave the site:

1. Tap **End Session** from the main dashboard
2. Review the session summary — total waypoints, total contacts, any flagged records
3. If you have cell signal: sync immediately (button at bottom of summary screen)
4. If you don't: the records are saved locally. They will sync when you reconnect. Do NOT turn off the phone before syncing if you can avoid it.

At the office or back in range:

1. Connect to WiFi
2. Open the app → Sessions → find today's session → tap **Sync Now**
3. Wait for the checkmarks on all records. Green = synced. Orange = pending. Red = error (see below).

### Sync Errors

If a record shows red:
- Tap it to see the error code
- `E_GPS_NULL` — waypoint has no coordinates. This means you moved before the GPS averaged. You'll need to estimate from neighboring waypoints or from your paper backup. Add a note explaining the gap.
- `E_PHOTO_CORRUPT` — photo file damaged. Check if the original is still on your device. If not, document what you can from memory.
- `E_SPECIES_INVALID` — species code not recognized. Probably a typo. Fix it.
- `E_AUTH_EXPIRED` — your token expired mid-session. Log out, log back in, retry sync.

If you see `E_BACKEND_500` on multiple records, that's a server issue, not you. Stop trying to sync and email dispatch. It's happened twice this year and both times people kept hammering the sync button for an hour and it didn't help.

---

## Appendix A — Contact List

| Who | When to call |
|---|---|
| Priya Subramanian (Bio Lead) | ESA-listed species contact, permit questions, anything unusual |
| Marcus Okonkwo (Field Coord) | App problems, schedule changes, zone assignments |
| DOT ESA Hotline | 1-800-[REDACTED — check your permit packet] |
| USFWS Ventura Field Office | Escalations only, Priya calls them, not you |

---

## Appendix B — Known App Issues (v2.3.1)

- Waypoint form sometimes freezes after adding a 5th photo on Android 13. Workaround: rotate your phone to landscape and back. No idea why this works. #441 is open.
- The Bluetooth thermometer occasionally reads 0.0°C. This is a pairing glitch. Unpair and re-pair from settings.
- Session map doesn't render correctly on devices with display scaling above 150%. Set scaling to 125% or use the web viewer instead.
- The cooler temperature log doesn't export to PDF correctly — the values are there in the raw data but they show as dashes in the formatted report. We know. Working on it. Use the raw CSV export for anything that needs to go in a permit document until this is fixed.

---

*last updated: 2026-07-09 — pls ping me before you make changes to this file, i know it's not protected — r.k.*