## Konfigurace
### FrontEnd
Nutno změnít nastavení [docker-compose.fe.yml](https://github.com/KopyTKG/laborky/blob/Dev/docker-compose.fe.yml)
 - `NEXT_PUBLIC_BASE` - nutno nastavit **IP** host zařízení + port **3000**
 - `NEXT_PUBLIC_API_URL` - nutno nastavit **IP** host zařízení + port **9999**

### BackEnd `.env`
```env
PORT=9999 
HOST=0.0.0.0
DB_URL=postgresql://postgres:postgres@localhost:5432/railway 
INTERVAL_VYPISU_DNY=14 
STAG_URL=https://stag-demo.zcu.cz/
MIN_TIME_ODZAPIS=8 #Hours
INTERVAL_ZOBRAZENI_HODINY= 4
```

## Spouštění
### Windows
Run with `git bash`
`./run.sh`

### Linux
#### Bash
`./run.sh`

## Seeding
[seeding files](https://github.com/KopyTKG/laborky/tree/Dev/database/dump)

