## Konfigurace
### FrontEnd `.env`
```env
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/akcereg?schema=public"

BASE=`http://localhost:3000`
API=`http://localhost:9999` # Depricated

NEXT_PUBLIC_TIME_GAP=8 #Hodiny

# DEV VALUE NEED TO BE CHANGED FOR PRODUCTION
# Dev
STAG_SERVER=`https://stag-demo.zcu.cz/ws`
# Prod
# STAG_SERVER=`https://ws.ujep.cz/ws`
```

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

#### Tmux
`./run.sh dev`

## Seeding
[seeding files](https://github.com/KopyTKG/laborky/tree/Dev/database/dump)

