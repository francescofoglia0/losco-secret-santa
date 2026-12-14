# Il losco Secret Santa

Sito per organizzare un Secret Santa tra amici, senza registrazioni.

- Apri il sito senza parametri per creare un nuovo Secret Santa (nome, foto, frasi).
- Gli amici aprono il link `?g=...`, scrivono il nome e aspettano.
- L'organizzatore usa il link `?g=...&k=...` per aprire il sorteggio.
- Ognuno pesca dallo stesso telefono/browser con cui si è iscritto e vede solo il proprio nome.

I dati stanno su Firebase Realtime Database (progetto `losco-secret-santa`); le regole sono in `database.rules.json`.
