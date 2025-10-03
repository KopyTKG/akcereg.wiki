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
### Cookies
- `x-cvt` is admin flag based on data from STAG api
- `x-svt` is encrypted ticket for STAG auth
- `x-svh` is fingerprinf of raw ticket for validation

