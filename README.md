# Aggiornamenti di Meriggio

Deposito da cui Meriggio (dalla versione 6.1) scarica le nuove versioni: Impostazioni, Aggiornamenti.

- `manifesto.json`: versioni disponibili, con dimensioni e impronte SHA-256
- `manifesto.json.firma`: firma Ed25519 del manifesto; senza una firma valida Meriggio non installa nulla
- `app/`: scrivania e app
- `sistema/`: sistema completo, quando pubblicato

I file sono generati da `tools/pubblica.py`: non modificarli a mano, la firma non sarebbe più valida.
