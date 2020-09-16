# Forskjellige behov utifra scenarioer

Et behov i **bold** er løst, ellers uløst.

## 1. Mottar initielt behov
- [OverføreOmsorgsdager]
  - Alle Gjennomføringer/avslag av overføring vi kan gjøre utelukkende fra innhold i meldingen 
    - [**OverføreOmsorgsdager**, HentOmsorgspengerSaksnummer, FerdigstilJournalføring]
  - Ikke nok dager tilgjengelig, brukeren har oppgitt at den har utvidet rett for ett eller fler barn som kan gi nok dager om det stemmer
    - [HenteRammevedtakFraInfotrygd, OverføreOmsorgsdager]

## 2. Har hentet frem rammevedtak fra infotrygd
- [**HenteRammevedtakFraInfotrygd**, OverføreOmsorgsdager]
  - Om overføringen nå kan overføres
    - [**HenteRammevedtakFraInfotrygd**, **OverføreOmsorgsdager**, HentOmsorgspengerSaksnummer, FerdigstilJournalføring]
  - Om vi ikke kan bekrefte utvidet rett
    - [**HenteRammevedtakFraInfotrygd**, **OverføreOmsorgsdager**, OpprettGosysJournalføringsoppgave]
