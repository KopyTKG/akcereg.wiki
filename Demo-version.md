## Configuration
### FrontEnd `.env` file
```env
NEXT_PUBLIC_BASE=`http://localhost:3000` # je potreba zmeni na IP zarizeni
NEXT_PUBLIC_API_URL=`http://localhost:9999`

NEXT_PUBLIC_TIME_GAP=8 #Hodiny

# DEV VALUE NEED TO BE CHANGED
NEXT_PUBLIC_STAG_SERVER=`https://demo-stag.zcu.cz/ws`
```

### BackEnd `.env` file
```env
PORT=9999 
HOST=172.254.5.5
DB_URL=postgresql://postgres:postgres@localhost:5432/railway 
INTERVAL_VYPISU_DNY=14 
STAG_URL=https://stag-demo.zcu.cz/
MIN_TIME_ODZAPIS=8 #Hours
INVERVAL_ZOBRAZENI_HODINY= 4
```
 - `DB_URL` needs to be edited to have same `user:password` as [docker-compose.dev.yml](https://github.com/KopyTKG/laborky/blob/Live/docker-compose.dev.yml) or [docker-compose.fe.yml](https://github.com/KopyTKG/laborky/blob/Live/docker-compose.fe.yml) 
## Running 
### Windows
Run with `git bash`
`./run.sh`

### Linux
Run with `bash` / `zsh` or any other shell
`./run.sh`

### FrontEnd dev
`./run.sh dev` runs with Tmux and dev server for FrontEnd and BackEnd with DB in Docker

## Seeding db
[seeding files](https://github.com/KopyTKG/laborky/tree/Dev/database/dump)

