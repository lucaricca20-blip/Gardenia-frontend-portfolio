# Gardenia_Frontend
Frontend dell'applicazione **Gardenia**, un e-commerce per la vendita di piante, articoli da giardinaggio e arredo da giardino.

## Tecnologie utilizzate
- Angular 21
- Angular Material
- TypeScript
- RxJS
- Angular SSR (Server Side Rendering)
- Git

## Descrizione
Gardenia è un progetto sviluppato in team da 5 persone nell'ambito di un percorso formativo presso Betacom Group.
Il frontend consuma le API REST esposte dal backend Spring Boot (repository separata).

Le funzionalità principali includono:
- Catalogo prodotti con filtro per categoria e sottocategoria
- Dettaglio prodotto con immagini e prodotti suggeriti
- Registrazione e login utente con conferma via email
- Reset password tramite link email
- Carrello e checkout
- Wishlist
- Gestione profilo, indirizzi e storico ordini
- Pannello amministratore (accesso protetto da guard)

## Avvio del progetto

**Prerequisiti:** Node.js, npm, Angular CLI. Il backend deve essere in esecuzione su `http://localhost:8080`.

```cmd
npm install
ng serve
```

L'applicazione sarà disponibile su `http://localhost:4200`.

## Produzione
Gli URL del backend sono attualmente hardcoded come `http://localhost:8080` nei service.
Prima di un deploy in produzione è necessario sostituirli con l'URL reale del server.

## Backend
Il backend del progetto è disponibile qui: [Gardenia-backend-portfolio](https://github.com/lucaricca20-blip/Gardenia-backend-portfolio.git)
