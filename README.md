# Good evening Europe! 🎤

Ett musikspel för Eurovisionälskare. Lyssna på en låt, placera den rätt på din tidslinje och visa vad du kan om artist, låt, land och placering.

**[Spela här](https://thoreligin.github.io/good-evening-europe/)**

Spelet innehåller alla 1 830 bidrag från 1956 till 2026.

## Så spelar man

1. Alla börjar med ett öppet kort på sin tidslinje.
2. En slumpad låt spelas. Ingen ser vilken det är.
3. Den som har turen väljer var på tidslinjen låten hör hemma och vänder kortet.
4. Rätt plats ger 1 poäng, och kortet stannar på tidslinjen.
5. När någon når målet spelas varvet klart. Flest poäng vinner.

### Easy mode och Hard mode

| | Easy mode | Hard mode |
|---|---|---|
| Svara på | Låt och land | År, placering, artist, låt och land |
| Rätt plats | 1 poäng | 1 poäng |
| Rätt svar | – | ½ utslagspoäng per svar |
| Token | Både låt och land rätt | Alla fem svar rätt |

**Utslagspoäng** räknas för sig och avgör om två spelare har lika många poäng.

**Tokens** byter ut en låt man inte vill ha.

Små stavfel godkänns, och en rättning går att ändra för hand.

### Briljera

I Hard mode får en av de andra lämna in egna svar innan den som har turen vänder kortet. Sedan är det för sent, och det som inte är inlämnat räknas inte.

- Rätt svar ger ½ utslagspoäng, men bara om den som har turen missade samma sak.
- Fel svar ger −1 utslagspoäng.
- Tomma rutor räknas inte.

## Två sätt att spela

- **På en delad telefon:** skicka runt den mellan spelarna.
- **Med egna telefoner:** en enhet spelar musiken och visar en QR-kod. De andra skannar den och svarar i sin egen telefon. Bara enheten som spelar musiken behöver Spotify.

## Kom igång

Det här behövs på enheten som spelar musiken:

1. Ett konto med Spotify Premium.
2. En app på [Spotifys utvecklarsida](https://developer.spotify.com/dashboard), med Web API och Web Playback SDK ikryssade.
3. Spelets adress som Redirect URI i appen, med snedstrecket på slutet.
4. Appens Client ID, som fylls i på spelets startsida. Client Secret ska aldrig användas.

Spelet går att installera på hemskärmen: **Dela → Lägg till på hemskärmen** på iPhone, eller **Installera app** på Android.

## För den som vill titta på koden

Spelet är en statisk webbsida utan byggsteg och ligger på GitHub Pages.

| Fil | Innehåll |
|---|---|
| `index.html` | Hela spelet: låtar, regler och utseende |
| `config.js` | Adressen till databasen för egna telefoner |
| `sw.js` | Gör att spelet kan installeras och hålls uppdaterat |
| `manifest.webmanifest` | Namn, färger och ikoner för appen |
| `icon-*.png` | Appikoner |

När man spelar med egna telefoner delas spelet genom en Firebase Realtime Database. Där sparas rumskod, namn, poäng och svar tills spelledaren stänger rummet.

Databasen använder de här reglerna:

```json
{
  "rules": {
    "rooms": {
      "$rum": {
        ".read": "$rum.length == 5",
        ".write": "$rum.length == 5"
      }
    }
  }
}
```

Utan adress i `config.js` fungerar spelet på en delad telefon, men inte med egna telefoner.

## Om projektet

Det här är ett privat hobbyprojekt för familj och vänner. Det är inte kopplat till eller godkänt av Eurovision Song Contest, EBU, Spotify eller Hitster.

Uppgifterna om bidragen kommer från en öppen datafil för 1956–2023 och från Wikipedia för 2024–2026.

Byggt av Elin tillsammans med Claude.
