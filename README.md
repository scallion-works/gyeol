<p align="center">
  <img src="assets/hero.png" width="600" alt="결 Gyeol – Photo editing for RAW files on macOS. Built with Claude; contains no AI capabilities.">
</p>

<p align="center">
  <a href="https://github.com/scallion-works/gyeol/releases/latest/download/Gyeol.zip"><b>Download Gyeol</b></a> (59 MB)
</p>

| | |
|---|---|
| **Version** | 1.0 alpha 6 – all versions under [Releases](https://github.com/scallion-works/gyeol/releases) |
| **Mac** | Apple silicon (M1 or newer), macOS 12 or newer |
| **File** | Gyeol.zip |
| **Activation** | None – no key, no account |

Optional check that the file arrived complete and unaltered: in Terminal, this command must print the SHA-256 value shown next to `Gyeol.zip` on the release page.

```
shasum -a 256 ~/Downloads/Gyeol.zip
```

This repository holds the published releases of Gyeol. It contains no source code.

## A note from Timmy

I think a photograph is best kept as close as possible to how it was taken. Gyeol deliberately contains no AI editing functions, so it does not alter what an image shows. Think of it as a collection of tools I felt I needed to edit my Ricoh GR III stills. I tried some of the flagship photo editors but got overwhelmed and frustrated, so I asked Claude for help, and this is what came out of it.

It is by no means perfect. I am not a software engineer but a medical doctor by training – I was simply curious how far Claude could help me.

According to Google Gemini,

> "Gyeol (결) is a Korean noun that literally means grain, texture, or natural pattern—such as the grain of wood, the weave of fabric, or ripples in water."

I thought it suited the app. Also, my mom is Korean, and I am learning the language again.

Oh, and since I am not in the Apple Developer Program, you need to allow the app yourself, at your own risk (see below how). Because it is vibe-coded, I cannot guarantee its safety to the degree a professional developer could. If you have any feedback, let me know – or shout "AI slop!", that would be fair. I tried to be as transparent as possible.

Take care and have a nice day!

– Timmy

## The name

결 (gyeol, said roughly "gyol", with a short o) is Korean for grain, texture and the inherent nature of a thing.

| 나뭇결 | 물결 | 숨결 | 마음결 |
|---|---|---|---|
| the grain of wood | ripples on water | breath | temperament |

Gyeol edits along a photograph's own grain: it brings out what is already there, through tone, colour and detail, without adding or removing anything.

The colours follow 나전칠기 (najeonchilgi), Korean lacquerware inlaid with mother-of-pearl. Inside the app, the surfaces around the photo stay neutral grey, so they do not influence how its colours are judged.

## How it works

The recommended sequence. Every step is optional.

<p align="center">
  <img src="assets/workflow.gif" alt="Workflow: 1 Import – new photos are copied from the memory card into folders by day; the card is not modified. 2 Review – browse the folder, mark picks and rejects, filter by file type or flag. 3 Develop – start from a look, then refine light, colour and detail; masks and dodge & burn for local work. 4 Check – clipping warnings, 100 % zoom and before/after; alternatives are kept as versions. 5 Apply to a series – copy settings to other photos, or let an export recipe edit them in one pass. 6 Export – recipes for web sizes, prints with white borders, and collages. Saved automatically after every change.">
</p>

## Installing: the macOS security check

Only needed once. After that, Gyeol opens with a normal double-click.

<p align="center">
  <img src="assets/guide.png" alt="Six steps: 1 Move Gyeol to Applications. 2 Open it and click Done. 3 System Settings, Privacy & Security, Open Anyway. 4 Confirm with your password. 5 Accept the terms. 6 Allow folder access.">
</p>

**Why the warning?** macOS only opens apps without asking if they are signed by a developer registered with Apple and checked by Apple (notarised). Gyeol is not, because Timmy is not in the paid Apple Developer Program. The warning says "not checked", not "harmful". Gyeol's source code is included in the app, and the checksum shows that your download is the original file. On macOS 14 or older you can also right-click Gyeol → **Open** → **Open**.

<details>
<summary><b>Alternative for Terminal users</b></summary>

After moving Gyeol to Applications, this command removes the download mark from Gyeol only, so macOS no longer asks. Use it only for apps you trust, and only for this one.

```
xattr -dr com.apple.quarantine /Applications/Gyeol.app
```
</details>

<details>
<summary><b>Auf Deutsch</b></summary>

1. **In Programme ziehen:** entpacken und „Gyeol" in den Ordner Programme ziehen.
2. **Öffnen, „Fertig":** Doppelklick, macOS meldet, dass die App nicht geprüft werden konnte. Auf „Fertig" klicken (nicht „In den Papierkorb").
3. **Einstellungen:** Systemeinstellungen → Datenschutz & Sicherheit, ganz nach unten scrollen, neben Gyeol auf „Trotzdem öffnen".
4. **Bestätigen:** noch einmal „Trotzdem öffnen" und mit Passwort oder Touch ID bestätigen.
5. **Bedingungen annehmen:** lesen, Häkchen setzen, „Get started". Kein Schlüssel, kein Konto.
6. **Ordnerzugriff:** Beim ersten Öffnen von Fotos auf dem Schreibtisch, in Dokumente, Downloads oder auf einer Speicherkarte fragt macOS einmal: „Erlauben".

**Warum die Warnung?** Gyeol ist nicht bei Apple registriert und geprüft, weil Timmy nicht im kostenpflichtigen Apple-Entwicklerprogramm ist. Die Meldung heißt „nicht geprüft", nicht „schädlich". Nur einmal nötig, danach öffnet sich Gyeol normal.

Die Nutzungsbedingungen in der App: kostenloses Geschenk für private Nutzung; ohne Gewähr, Nutzung auf eigenes Risiko, Haftung nur für Vorsatz und grobe Fahrlässigkeit nach § 521 BGB; eigene Sicherungen der Fotos behalten; Lizenz nur für private, nicht-kommerzielle Nutzung.
</details>

## Your photos and data

Original photos are never written to. Edits are stored in a small hidden `.gyeol.json` file beside the photos and in `~/Library/Application Support/Gyeol`. No data is collected or transmitted; there is no activation, registration or account.

If something goes wrong, send Timmy the file `~/Library/Application Support/Gyeol/gyeol.log`.

## Capabilities

- RAW development for most cameras via LibRaw (Canon, Nikon, Sony, Fujifilm, Ricoh, Pentax, OM System/Olympus, Panasonic, Leica, DNG and others), plus JPEG, PNG and TIFF.
- Autosave, undo and redo.
- Light, colour and film character: tone curve, colour by hue, clarity, grain, halation, black-and-white filters, looks.
- Local adjustments: masks, dodge & burn, dust-spot removal.
- Crop with ratio presets, frames and white borders; versions, clipping warnings, before/after.
- Camera settings: reads Fujifilm film simulation and Ricoh Image Control settings from your files.
- Workflow: card import, batch editing, export recipes, collages.

## Deliberately excluded

- AI functions (automatic enhancement, subject or sky detection, generative removal or fill, AI noise reduction or upscaling). Adjustments remain deterministic, reproducible and under the user's control.
- Alteration of image content (retouching of people, liquify, sky replacement, object removal other than sensor dust, layers, compositing). The application adjusts tone, colour and detail; it does not add, remove or replace content.
- Catalogue, cloud storage, account, subscription, tracking.

Users who need these functions are better served by a professional application such as Lightroom Classic, Capture One, DxO PhotoLab or Photomator.


## Licence

© 2026 Timmy (Scallion.Works). Gyeol is licensed under the PolyForm Strict License 1.0.0 (noncommercial use; no distribution, changes or new works); see [LICENSE.md](LICENSE.md). The licence grants no rights to the name "Gyeol", the 결 logo or the name "Scallion.Works". The included third-party components remain under their own licences, listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

Gyeol was designed and directed by Timmy, a Ricoh GR III user, and written by Claude, an AI model developed by Anthropic. Fujifilm and its film simulation names are trademarks or product names of FUJIFILM Corporation; Ricoh and GR are trademarks of Ricoh Company, Ltd. Gyeol is not affiliated with, sponsored or endorsed by these companies. The 결 in the icon is drawn from Jalnan Gothic (여기어때 잘난체 고딕) by Yeogi Eottae Company, used under its licence for logos. Gyeol was previously called Dunkelkammer.
