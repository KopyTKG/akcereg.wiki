## Konfigurace
### Upozornění
Veškeré nastavení docker instance je nyní v [docker-compose.yml](https://github.com/KopyTKG/laborky/blob/Live/docker-compose.yml). Z tohoto důvodu nelze se přímo připojit na API či Databázi. Pro zvýšení bezpečnosti je nutno upravit uživatele a heslo pro `database` instanci a to samé nastavení dát do `DB_URL` u `backend` instance.

#### Nutné úpravy

**Databáze**
 - `environment`
    - `PGPASSWORD`
    - `POSTGRES_PASSWORD`

**API instance**
 - `args`
    - `DB_URL` - totožné s *database*
    - `STAG_URL` - přenastavit na živou instanci *STAG*

**NextJS instance**
 - `args`
    - `NEXT_PUBLIC_BASE` - nastavit *IP* hostovacího zařízení + vnější port pro kontejner
    - `NEXT_PUBLIC_STAG_SERVER`- přenastavit na živou instanci *STAG*



### Spouštění 
**!!NUTNO MÍT PYTHON A BUN!!**

[python](https://python.org/)
[bun](https://bun.sh/)

`make full`

### Spouštění bez aktualizací
`docker compose up --build`

