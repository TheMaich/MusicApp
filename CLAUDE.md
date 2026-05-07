\# MusicApp — Guitar Chord Identifier



\## Progetto

App React Native / Expo per identificare accordi di chitarra.

Target: iPhone (iOS).



\## Stack

\- React Native + Expo

\- TypeScript

\- React Navigation (stack navigator)



\## Struttura cartelle

\- /app — schermate principali

\- /components — componenti riutilizzabili (Fretboard, ChordCard, ecc.)

\- /data — database accordi in JSON

\- /utils — logica identificazione accordi e calcolo note



\## Feature da costruire

1\. Fretboard interattivo: utente tocca i tasti → app identifica l'accordo in tempo reale

2\. Identificazione: note premute → nome accordo + varianti (inversioni, slash chords)

3\. Accordi correlati: suggerisce accordi nella stessa tonalità

4\. Libreria accordi: sfoglia tutti gli accordi con diagrammi



\## Convenzioni codice

\- TypeScript con tipi espliciti sempre

\- Un componente per file

\- Commenti in italiano

\- Nessun em dash nel testo UI



\## Comandi utili

\- `npx expo start` — avvia dev server

\- `npx expo start --tunnel` — per testare su iPhone fisico con Expo Go

