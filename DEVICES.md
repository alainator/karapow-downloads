# What your devices can do with Encore

Encore runs on whatever you already have. This page says what each device brings to the party, and what you give up
compared with the ideal setup. **Today** = works now. **Coming** = planned, not built yet.

Building a setup? See [Build your own, for any budget](BUILD.md).

## The ideal setup: the Encore kit (coming)

A small box you carry to any party. It does everything on this page at once, with no internet needed.

| Part | Why |
|---|---|
| Mini PC (Intel N100 or N150, 16 GB, HDMI and USB-C video) | Runs the party, draws the TV picture and scores every singer |
| USB-C touchscreen (about 15") | The Station: the host's (or anyone's) controls at the box |
| 8 TB drive | Thousands of songs, no internet needed |
| USB Wi-Fi adapter | The kit's own Wi-Fi: guests scan two codes (Wi-Fi, then the party) and they're in |
| **2-4 USB wireless mic sets** (each mic with its own USB receiver), or UHF wireless mics into a multi-channel USB audio interface | **Every singer scored separately** and every voice through the speakers with almost no delay (the kit's own audio, not the browser) |
| Speakers (or the TV's) | Music and voices |

Songs come from KaraPOW! Studio: synced at home over the network, or carried on a USB stick.

## The cheaper rungs: scoring without a mic on the TV

Not every party has a computer with a USB mic by the TV. Two cheaper ways to get a singing score, with the Encore TV
app (or any TV) showing the picture. Both only **score**: Encore never plays the voice through the speakers this way
(Party settings -> Scoring -> **Score with**; how it works: [GUIDE](GUIDE.md), "Remote mics").

| Rung | What you need | Score with | What you give up |
|---|---|---|---|
| **2: the Station listens** | The host's Android tablet running Encore Station, near the singers. A Bluetooth karaoke mic with its own speaker if you like: the singer hears their voice from it | The Station's mic | One shared score for a duet. The tablet must stay on the Station screen, close to the singer. Most all-in-one Bluetooth karaoke mics don't send the voice to the tablet at all (they're speakers): then the tablet's own mic does the listening, from the combo's speaker and the room |
| **1: each singer's phone** | Every singer's phone, and the party on an **https** address (for example a home server behind a TLS proxy) | Singers' phones | Each singer taps "Use my phone as my mic" and keeps the page open. Phone browsers block the mic on a plain http address (a tablet party, a LAN address): the phone says so. The phone's mic hears the music too: hold it near your mouth |

How well the path holds up (30 real singers' clean vocal recordings sent through it, a Wi-Fi jittering 0-150 ms and a
Bluetooth mic 0.25 s late): 84% median, against 85% for the same recordings on a USB mic on the TV. That measures the
link, not the room: a phone or tablet mic also hears the music. The score finds the delay from the singing within a
verse (no Timing check needed, or possible, for these mics).

## Hosting the party (pick one)

| Host | Without internet | TV picture | Singing score | Voice through the speakers | What you give up |
|---|---|---|---|---|---|
| **Encore kit** | Yes (its own Wi-Fi) | HDMI | Every mic, each singer | Yes, almost no delay (coming) | Nothing |
| **Android tablet or phone** (Encore Station) | Yes, if everyone is on the same Wi-Fi or the tablet's hotspot | Encore TV app, casting, or screen mirroring (Smart View) | From the tablet's mic: while the tablet draws the TV picture itself (Smart View), or with any TV through Score with: the Station's mic (one shared score) | Through the tablet, with a noticeable delay | Multi-mic scoring; low-delay voices; the kit's own Wi-Fi and join codes. Keep the tablet charged: it runs the party |
| **Windows PC or laptop** | Yes, on the same Wi-Fi | A second screen (HDMI): the TV page full screen | USB mics, each singer on their own (or the laptop's one mic) | Yes, with some delay | Low-delay voices; a touchscreen Station unless the laptop has one |
| **Home server** (Docker) | No: your home network | Encore TV app on each TV | A USB mic in the lead TV's box (Encore TV app), or a computer with a mic showing the TV page | On that TV (or computer) | The server can't hear a room: scoring needs a mic at the TV |

## TVs and streaming devices

| Device | Today | Gives up |
|---|---|---|
| **Encore TV app**: Android TV, Google TV, NVIDIA SHIELD, Chromecast with Google TV, Fire TV | The full TV picture (the app finds a party on Encore Station by itself; for any other host, type the party's address), several TVs in sync (each with its own sound and volume, for TVs in different rooms), the screensaver, the next song saved ahead (weak Wi-Fi), and **the singing score from a USB mic plugged into the TV box** (from 0.18: the TV asks to use the microphone the first time a song needs it; the Station's TV list shows "Mic: USB Audio Device"), or with the Station's mic or the singers' phones (Score with) | One mic input in practice (the box's USB port; a hub for more). Not tried on a real SHIELD or Chromecast yet. "Don't allow" on the TV's question: allow it later in the TV's Settings → Apps → Encore TV → Permissions → Microphone |
| **Google Cast** (TVs with Chromecast built in) | The picture and sound, from the Station's "Cast to a TV" | The last resort: can freeze mid-party, no mic. Use the Encore TV app when you can |
| **Screen mirroring** (Samsung Smart View, Miracast) from the tablet | The tablet's TV picture on the TV, and scoring with the tablet's mic | The tablet has to stay on and close by; a little lag |
| **Smart TVs without Android** (Samsung Tizen, LG webOS) | — | No Encore TV app: plug in a streaming stick, or cast |

## Wi-Fi: where the host and the TVs stand

Every song goes from the host (the tablet running Encore Station, the laptop, the kit) over Wi-Fi to every TV, as
it plays. A weak link anywhere on that path pauses the song mid-way.

- **Keep the host near the router**, on 5 GHz if you can. A tablet carried into a garage or the yard makes every TV
  stutter, even the ones next to the router. Encore Station on Android watches its own Wi-Fi and tells the host on
  the station (and the host's phone) when it's weak: "This tablet's Wi-Fi is weak — the TV may stutter. Move it
  closer to the router."
- **A TV on weak Wi-Fi** (a garage, the far end of the house): the Encore TV app saves the next song to the TV while
  the current one plays (Party settings → Download the next song ahead, on by default) and plays it from there, so
  only the first song after it joins can pause. The station's TV list says when a TV's Wi-Fi is weak and whether it
  plays from storage. A cable (Ethernet) or a mesh point near the TV still beats any setting.
- A browser as the TV saves ahead only on an https:// address (for example behind a reverse proxy); on a plain
  http:// address it streams as before.

## Microphones

| Mic | Heard through the party's speakers | Scored | Notes |
|---|---|---|---|
| **USB wireless mic set** (USB receiver) | Yes (kit, PC, the Encore TV app's box) | Yes | The best choice. Several at once, each singer scored on their own. Into an Android TV box (SHIELD, Chromecast with Google TV: a USB-C hub with power): the Encore TV app scores it |
| **Two wireless mics on one USB receiver** | Yes (kit, PC) | Yes: each mic separately when the receiver gives each mic its own channel (stereo), else one shared score | Encore tells by itself which kind it is. Not tried with a real receiver yet |
| **UHF wireless mics + USB audio interface** | Yes, mixed by the interface, no delay | Yes: one shared score today; each mic separately with a multi-channel interface (coming) | The classic karaoke setup |
| **USB mic** (wired) | Yes (kit, PC, the Encore TV app's box) | Yes | One per USB port. The Encore TV app uses the one plugged into the box (Android picks it over any built-in mic) |
| **Bluetooth mic or headset** paired with the host | Through the host, with a delay | One at a time | Phone-call sound quality and about 0.15-0.3 s of delay: run the Timing check so scoring lines up. Paired with a tablet running the Station: Score with the Station's mic, if Android gives the page that mic (the Station's line names the mic it listens on) |
| **All-in-one Bluetooth karaoke mics** (a speaker in the handle) | No: each plays from its own speaker | With the Station listening (Score with: the Station's mic), through the tablet's own mic | Just sing: they work next to any Encore party, as many as people bring. Most send nothing to the tablet over Bluetooth, so keep the tablet near the singer |
| **Phones** | No: over Wi-Fi the voice comes too late to sing with | Yes, each singer on their own phone (Score with: singers' phones), on an https party address | Scoring only. The phone's mic hears the music too |

**Run the Timing check once for each mic** (Party settings -> Scoring -> Run the Timing check on the TV, between songs:
8 beeps, clap on each; under a minute). Every mic and speaker hears the TV a little late, and a USB or Bluetooth mic
0.2 s late halves a good singer's score if nothing takes it off. Without a check the score finds the delay from the
singing itself after a verse or so and judges the song again with it (the Station reminds the host), but it needs
clear, in-tune singing to be sure, and the check is exact. Run it again after changing the mic, the speaker or the TV.

## Guests' phones

Any phone with a browser (iPhone, Android): scan the code, add songs, see the queue, play the games, vote, change the key,
save a profile, add a photo. While the page is open, the phone calls its singer when it's their turn. Nothing to install.
They can add the page to their home screen if they like.
