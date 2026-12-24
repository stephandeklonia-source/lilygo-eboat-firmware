<!-- Wordt door .github/workflows/build-ios.yml als ios/README.md naar de publieke
     releases-repo gekopieerd, naast boot-companion.ipa. Links zijn dus vanuit die map. -->

# Boot Companion voor iPhone — installeren via sideloaden

Deze map bevat de iOS-versie van de Boot Companion-app:

| Bestand | Inhoud |
|---|---|
| `boot-companion.ipa` | de app, **onondertekend** |
| `version.json` | versie en bouwdatum van de `.ipa` |

De app staat (nog) niet in de App Store. Een iPhone installeert alleen apps met een
handtekening die via Apple loopt. Daarom moet je de `.ipa` eerst zelf ondertekenen met je
eigen Apple ID. Dat heet *sideloaden*. Hieronder staan twee tools die dat doen: Sideloadly
en AltStore Classic. Allebei draaien ze op Windows of macOS.

## Wat je nodig hebt

- Een iPhone met iOS 16 of nieuwer
- Een Windows-pc of Mac en een USB-kabel (de eerste keer)
- Een Apple ID. Een gratis Apple ID werkt. Gebruik eventueel een apart Apple ID voor
  sideloaden: de tool logt ermee in bij Apple.
- Download de app:
  [`boot-companion.ipa`](https://raw.githubusercontent.com/stephandeklonia-source/lilygo-eboat-firmware/main/ios/boot-companion.ipa)

## Beperkingen met een gratis Apple ID

- De handtekening is **7 dagen** geldig. Daarna start de app niet meer, tot je hem opnieuw
  ondertekent. Je instellingen en sleutels blijven daarbij bewaard, zolang je de app niet
  verwijdert.
- Je kunt maximaal 3 zelf-ondertekende apps tegelijk op een iPhone hebben.

Met een betaald Apple Developer-account (€ 99 per jaar) is de handtekening een jaar geldig.

## Optie 1: Sideloadly (eenvoudigst)

1. Download Sideloadly van <https://sideloadly.io> en installeer het.
   **Op Windows** heb je ook iTunes en iCloud nodig, in de versie van de Apple-website
   (niet die uit de Microsoft Store). Dat staat ook in de installatie-instructies van
   Sideloadly.
2. Sluit de iPhone met de kabel aan, ontgrendel hem en tik op **Vertrouw** als daarom
   gevraagd wordt.
3. Start Sideloadly, sleep `boot-companion.ipa` erin, vul je Apple ID in en klik op
   **Start**. Vul daarna je wachtwoord in (en zo nodig de tweestapscode).
4. Ga verder bij [Eerste keer openen op de iPhone](#eerste-keer-openen-op-de-iphone).

**Na 7 dagen** herhaal je stap 2 en 3. Met de optie *Automatic refresh* in Sideloadly
gebeurt dat vanzelf, zolang de pc aanstaat en de iPhone op hetzelfde wifi-netwerk zit.

## Optie 2: AltStore Classic (ververst zelf over wifi)

1. Installeer **AltServer** op de pc of Mac. Volg daarvoor de handleiding op
   <https://altstore.io> (kies *AltStore Classic*, niet *AltStore PAL*; zie hieronder).
2. Installeer via AltServer de AltStore-app op de iPhone.
3. Zet `boot-companion.ipa` op de iPhone, bijvoorbeeld via iCloud Drive of AirDrop.
4. Open AltStore op de iPhone, ga naar **My Apps**, tik op **+** en kies het `.ipa`-bestand.
5. Ga verder bij [Eerste keer openen op de iPhone](#eerste-keer-openen-op-de-iphone).

AltStore ververst de handtekening vanzelf op de achtergrond, zolang AltServer op de
computer draait en de iPhone regelmatig op hetzelfde wifi-netwerk zit.

## Live Activity (toegangsscherm)

De Live Activity zit als *app-extensie* in de `.ipa`. Vraagt de tool bij het installeren of
app-extensies verwijderd moeten worden, laat ze dan staan. Zonder extensie werkt de rest van
de app gewoon, maar verschijnt er niets op het toegangsscherm.

## Eerste keer openen op de iPhone

1. **Ontwikkelaarsmodus aanzetten** (iOS 16 en nieuwer): *Instellingen → Privacy en
   beveiliging → Ontwikkelaarsmodus*. Zet die aan en herstart de iPhone. Bevestig na de
   herstart met **Zet aan**. Deze optie verschijnt pas nadat er een zelf-ondertekende app
   op de iPhone is gezet.
2. **Je Apple ID vertrouwen**: *Instellingen → Algemeen → VPN en apparaatbeheer*. Tik
   onder *Ontwikkelaars-app* op je Apple ID en daarna op **Vertrouw**.
3. Open **Boot Companion** en sta Bluetooth toe. Dat is nodig om met de boot te praten,
   en op de achtergrond om de telefoon als sleutel te laten werken.

## Bijwerken naar een nieuwe versie

Download de nieuwe `boot-companion.ipa` en installeer die op dezelfde manier, **met
hetzelfde Apple ID**. De app wordt dan over de bestaande heen gezet en je gegevens blijven
bewaard. Welke versie hier klaarstaat, zie je in `version.json`. Welke versie je hebt,
staat in de app onder *Instellingen*.

## En de EU-regels voor alternatieve appwinkels?

Sinds iOS 17.4 mogen iPhones in de EU apps installeren uit **alternatieve marketplaces**
(zoals AltStore PAL) en rechtstreeks van de website van een ontwikkelaar. Dat is
handiger dan sideloaden: geen pc nodig en geen handtekening die na 7 dagen verloopt.

Ook in die route moet de app wel via Apple lopen. De ontwikkelaar heeft een betaald Apple
Developer-account nodig, moet de alternatieve distributievoorwaarden van Apple accepteren,
en Apple moet elke versie eerst controleren (*notarisatie*). Een onondertekende `.ipa`,
zoals deze, kan dus **niet** via AltStore PAL of een website geïnstalleerd worden. Tot dat
geregeld is, is sideloaden met je eigen Apple ID (hierboven) de manier om de app te
installeren.
