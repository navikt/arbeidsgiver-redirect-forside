# arbeidsgiver-redirect-forside

Appen ble skrudd av 8. desember 2026, og repoet er arkivert.

Appen svarte på alle stier under `https://arbeidsgiver.nav.no/` som ingen annen app eide. Noen gamle adresser fikk 301 til en ny side på www.nav.no. Alt annet fikk 302 til forsida for arbeidsgivere, https://www.nav.no/arbeidsgiver.

## Hvorfor vi la den ned

- Få brukere trengte den. Fra 4. november til 4. desember 2026 ga reglene 1 799 videresendinger når bots, skannere og prober er filtrert bort.
- Det meste av trafikken var kall som ikke var ment for oss: rundt 573 000 forespørsler etter favicon og andre ressurser fra andre apper, og 41 804 kall fra Nais-proben til fritak-agp-frontend.
- Lenkene som førte brukere hit, lå hos et lite antall team og kunne rettes direkte.
- Vi må holde hver app vi drifter oppdatert. Uten denne har vi én mindre.

## Det gjorde vi før nedleggingen

Vi fant lenkene og kallene som havnet hos oss i ingress-loggene (`nais-ingress`) i Loki, og ga beskjed til teamene som eier dem:

| Hvor | Team | Endring | Status |
|---|---|---|---|
| Sider på www.nav.no | Redaktør i Enonic | Lenker til /kontakt-oss/, /veiviserarbeidsgiver, /permittering-og-omstilling, /tiltak og /arbeidsforhold byttet til nye sider på www.nav.no | Rettet |
| dialogmote-frontend | team-esyfo | `KONTAKT_INFO_URL_AG` byttet til https://www.nav.no/arbeidsgiver/kontaktoss | Rettet |
| fritak-agp-frontend | helsearbeidsgiver | Liveness og readiness flyttet under `/fritak-agp`, og kontaktlenken byttet | Rettet |
| k9-inntektsmelding-frontend | k9saksbehandling | Lenken på kvitteringssida byttet til https://arbeidsgiver.nav.no/min-side-arbeidsgiver | Rettet |
| presenterte-kandidater | toi | Kontaktlenken byttet | Rettet |
| crm-community-base og crm-arbeidsgiver-base | Salesforce arbeidsgiver | Lenke til https://arbeidsgiver.nav.no/kontakt-oss/ | Ikke rettet ved nedlegging |

Eksterne lenker og bokmerker kunne vi ikke gjøre noe med.

## Etter nedleggingen

Ingen app eier `https://arbeidsgiver.nav.no/` lenger. Stier som ikke tilhører en annen app, får Nais sin 404-side.

Dette er reglene appen hadde, og sidene de pekte til:

| Gammel sti på arbeidsgiver.nav.no | Ny side |
|---|---|
| /permittering-og-omstilling/permittering | https://www.nav.no/arbeidsgiver/permittere |
| /permittering-og-omstilling/streik | https://www.nav.no/arbeidsgiver/permittere#streik |
| /permittering-og-omstilling (resten) | https://www.nav.no/arbeidsgiver/permittere-nedbemanne |
| /arbeidsgiver-permittering | https://www.nav.no/arbeidsgiver/permittere |
| /inkludering | https://www.nav.no/arbeidsgiver/inkludere |
| /veiviserarbeidsgiver/tema/hvordan-gar-du-frem-for-a-inkludere | https://www.nav.no/arbeidsgiver/inkludere#prosessen |
| /tilrettelegging og /veiviserarbeidsgiver/tilrettelegging | https://www.nav.no/arbeidsgiver/redusere-sykefravar |
| /veiviserarbeidsgiver (resten) | https://www.nav.no/arbeidsgiver/inkludere |
| /kontakt-oss/ | https://www.nav.no/arbeidsgiver/kontaktoss |
| Alt annet | https://www.nav.no/arbeidsgiver |

/kontakt-oss/ hadde ingen egen regel og gikk til forsida. Den nye kontaktsida for arbeidsgivere er https://www.nav.no/arbeidsgiver/kontaktoss.
