## Konfigurace
### Upozornění
Veškeré nastavení docker instance je v [docker-compose.live.yml](https://github.com/KopyTKG/laborky/blob/Live/docker-compose.live.yml). Z tohoto důvodu nelze se přímo připojit na API či Databázi. Pro zvýšení bezpečnosti je nutno upravit uživatele a heslo pro `database` instanci a to samé nastavení dát do `DB_URL` u `backend` instance.

Po veškerých upravách přejmenujte [docker-compose.live.yml](https://github.com/KopyTKG/laborky/blob/Live/docker-compose.live.yml) na `docker-compose.yml`

#### Nutné úpravy

**Databáze**
 - `environment` hodnoty
    - `POSTGRES_PASSWORD` - změnit heslo

**API instance**
 - `args` hodnoty
    - `DB_URL` - změnit heslo pro uživatele postgres => `postgresql://postgres:[heslo]@database:5432/railway`
    - `STAG_URL` - přenastavit na živou instanci *STAG* => `https://ws.ujep.cz/`

**NextJS instance**
 - `args` hodnoty
    - `NEXT_PUBLIC_BASE` - **NUTNO Změnit na vnější url aplikace**
    - `NEXT_PUBLIC_STAG_SERVER`- přenastavit na živou instanci *STAG* => `https://ws.ujep.cz/ws` *nutno dodat /ws nakonci*


#### Instalace na Ubuntu server a spouštění
1. `git clone https://github.com/kopytkg/laborky`
2. `sudo apt install make`
3. `make install`
4. `make start`


#### Aktualizace
1. `make stop`
2. `make update`



