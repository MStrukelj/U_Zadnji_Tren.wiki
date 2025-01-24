# 1. Instalacija

## Preduvjeti

* Java 17 
* Node.js 18
* PostgreSQL 16
* Docker 20.10
* Git 2.25

## Preuzimanje izvornog koda

### Kloniranje repozitorija

`git clone https://github.com/MStrukelj/U_Zadnji_Tren.git`
`cd U_Zadnji_Tren`

### Instalacija ovisnosti

Backend:
`cd IzvorniKod/eSkolskaKomunikacija`
`./mvnw clean install`

Frontend:
`cd IzvorniKod/eSkolskaKomunikacija/App/frontend`
`npm install`

# 2. Postavke

## application.properties:

### PostgreSQL konfiguracija
`spring.datasource.url=jdbc:postgresql://dpg-ctvfbii3esus73a2gp6g-a.frankfurt-postgres.render.com/eskolskakomunikacijadb_pijo`
`spring.datasource.username=postgresrender`
`spring.datasource.password=ArVVSMPksr3MSgSvT3M7I6jFURIHAi33`
`spring.datasource.driver-class-name=org.postgresql.Driver`

### JPA konfiguracija
`spring.jpa.show-sql=true`
`spring.jpa.properties.hibernate.format_sql=true`
`spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect`

### Flyway konfiguracija
`spring.flyway.enabled=true`
`spring.flyway.clean-disabled=false`
`spring.flyway.baseline-on-migrate=true`
`spring.flyway.locations=classpath:db/migration`

### oAuth konfiguracija
`spring.security.oauth2.client.registration.google.client-id=401923248656-a1rtvefu1e506923r7kjvfmqnq1a84i6.apps.googleusercontent.com`
`spring.security.oauth2.client.registration.google.client-secret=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`
`spring.security.oauth2.client.registration.google.redirect-uri=https://frontend-latest-1126.onrender.com/oauth/callback`
`spring.security.oauth2.client.registration.google.scope=email,profile`

### CORS konfiguracija
`spring.security.cors.allowed-origins=https://frontend-latest-1126.onrender.com,http://localhost:5173, http://localhost:5174, http://localhost:5175, http://localhost:5176, http://localhost:5177, http://localhost:5178`
`spring.security.cors.allowed-methods=GET,POST,PUT,DELETE,OPTIONS`
`spring.security.cors.allowed-headers=*`

### Cloud storage konfiguracija
`google.cloud.storage.bucket-name=materijali_eskolskakomunikacija2`

### Mail konfiguracija
`spring.mail.host=smtp.gmail.com`
`spring.mail.port=587`
`spring.mail.username=eskolskakomunikacijamail@gmail.com`
`spring.mail.password=bkry bbya fren gviv`
`spring.mail.protocol=smtp`
`spring.mail.properties.mail.smtp.auth=true`
`spring.mail.properties.mail.smtp.starttls.enable=true`
`spring.mail.default-encoding=UTF-8`

### Chat konfiguracija
`io.getstream.chat.apiKey=m6uex4shv7zw`
`io.getstream.chat.secretKey =5uae9krykp2pmn28asbspduxusqwv6eqgh37wbnht7eg9uzb4z79scu23gj9jjnz`

`Za inicijalizaciju baze, uključujući migracije i postavljanje inicijalnih podataka se koristi Flyway.`
`Potrebno je u src/main/resources/db.migration/ ažurirati odgovarajuće .sql datoteke.`

## Postavljanje Google Cloud usluga:

### Storage:
-Potrebno je napraviti bucket na Google Cloud Console i napraviti ovakvu strukturu i imenovanje foldera: /root/sifPredmet
-Potrebno je generirati servisni ključ i postaviti ga kao varijablu okruženja u backendu.

### Maps:
-Potrebno je omogućiti Maps API u Google Cloud Console te dodati API ključ u /frontend/index.html


# 3. Pokretanje aplikacije

## Razvojno okruženje

### Backend:
cd IzvorniKod/eSkolskaKomunikacija
./mvnw spring-boot:run

### Frontend:
cd IzvorniKod/eSkolskaKomunikacija/App/frontend
npm run dev

### Provjera rada aplikacije:
Frontend: http://localhost:5173
Backend:  http://localhost:8080

## Produkcijsko okruženje

### Backend:
cd IzvorniKod/eSkolskaKomunikacija
java -jar target/<naziv-jar>.jar

### Frontend:
cd IzvorniKod/eSkolskaKomunikacija/App/frontend
npm run build



