Spring Data JPA és forráskód generálás
======================================

Ez a program a JTechLog (<https://www.jtechlog.hu>) blog "Spring Data JPA és forráskód generálás" 
posztjához készült példaprogram. 
Prezentálja a Spring Data JPA és az AOT használatát.

Adatbázis indítható a következő paranccsal:

```shell
docker run -d -e POSTGRES_DB=employees -e POSTGRES_USER=employees -e POSTGRES_PASSWORD=employees -p 5432:5432 --name employees-postgres postgres
```

viczian.istvan a gmail-en