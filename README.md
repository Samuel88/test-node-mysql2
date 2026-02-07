# Test Node MySQL2

Progetto semplice per testare la connessione a un database MySQL usando `mysql2`.

## Installazione

```bash
npm install
```

## Configurazione

Crea un file `.env` con le seguenti variabili:

```
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=tuo_utente
DB_PASSWORD=tua_password
DB_NAME=tuo_database
```

## Esecuzione

```bash
npm test
```

Se la connessione ha successo, vedrai il messaggio: `Connected to the MySQL database.`
