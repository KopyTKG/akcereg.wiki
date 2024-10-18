# Setup

## Live version

### Configuration
#### FrontEnd `.env` file
```env
NEXT_PUBLIC_BASE=`http://deviceIP:3000` # je potreba zmeni na IP zarizeni
NEXT_PUBLIC_API_URL=`http://172.254.5.5:9999`

NEXT_PUBLIC_TIME_GAP=8 #Hodiny

# DEV VALUE NEED TO BE CHANGED
NEXT_PUBLIC_STAG_SERVER=`https://ws.ujep.cz/ws`
```
 - `deviceIP` needs to be HOST ip
---

#### BackEnd `.env` file
```env
PORT=9999 
HOST=172.254.5.5
DB_URL=postgresql://postgres:postgres@172.254.5.4:5432/railway 
INTERVAL_VYPISU_DNY=14 
STAG_URL=https://ws.ujep.cz/
MIN_TIME_ODZAPIS=8 #Hours
INVERVAL_ZOBRAZENI_HODINY= 4
```
 - `DB_URL` needs to be edited to have same `user:password` as [docker-compose.yml](https://github.com/KopyTKG/laborky/blob/Live/docker-compose.yml)

#### Running 

`docker compose up --build`

