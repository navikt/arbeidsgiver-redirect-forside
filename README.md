# arbeidsgiver-redirect-forside

Appen ble skrudd av 8. desember 2026, og repoet er arkivert.

Appen svarte på alle stier under `https://arbeidsgiver.nav.no/` som ingen annen app eide. Noen gamle adresser fikk 301 til en ny side på www.nav.no. Alt annet fikk 302 til forsida for arbeidsgivere, https://www.nav.no/arbeidsgiver.

## Hvorfor vi la den ned

- Få brukere trengte den. Fra 4. november til 4. desember 2026 ga reglene 1 799 videresendinger når bots, skannere og prober er filtrert bort.
- Det meste av trafikken var kall som ikke var ment for oss: rundt 573 000 forespørsler etter favicon og andre ressurser fra andre apper, og 41 804 kall fra Nais-proben til fritak-agp-frontend.
- Videresendingen skjulte feil. Døde lenker og feil stier i andre apper havnet på en side på nav.no i stedet for å gi 404, så eierne merket ikke at noe var galt. Nais-proben til fritak-agp-frontend traff for eksempel denne appen i stedet for fritak-agp-frontend, og feilet derfor ikke.
- Lenkene som førte brukere hit, lå hos et lite antall team og kunne rettes direkte.
- Vi må holde hver app vi drifter oppdatert. Uten denne har vi én mindre.
