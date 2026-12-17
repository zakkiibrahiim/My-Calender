# Kalender

Personlig kalender for vakter, trening og avtaler. Alt ligger i dette repoet: siden er `index.html`, og kalenderdataene ligger i `data.json`.

## Oppsett

1. Last opp `index.html`, `data.json` og `README.md` til et public repo.
2. *Settings → Pages → Deploy from a branch → main → / (root) → Save*.
3. Siden ligger etter et par minutter på `https://BRUKERNAVN.github.io/REPO/`.

## Redigere

1. Lag en nøkkel på GitHub: *Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token*.
   - Repository access: *Only select repositories* → dette repoet
   - Permissions: *Contents → Read and write*
   - Velg en utløpsdato, for eksempel 1 år
2. Åpne kalenderen, trykk **Rediger** og lim inn nøkkelen. Den lagres bare i nettleseren på den enheten.
3. Hver endring lagres som en commit i `data.json`. Andre ser endringen etter 1–2 minutter.

Trykk **Avslutt redigering** for å fjerne nøkkelen fra enheten. Mister du en enhet, kan du slette nøkkelen på GitHub.

**Eksporter** laster ned hele kalenderen som sikkerhetskopi. Det finnes også en full historikk i commit-loggen.
