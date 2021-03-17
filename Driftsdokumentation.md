# Installera

Matcha kontraktet driftsätts/installeras genom att en Docker-stack startas på en Linux-server med Docker installerat, i ett medlemsbolags driftsmiljö. 

1. Klona eller kopiera alla filer från detta repository till en installationsmapp på servern (t.ex. /srv/matcha-kontraktet).
2. Skapa mapp på hostmaskinen för nginx-konfiguration (t.ex. /srv/matcha-kontraktet/nginx)
3. Om SSL ska användas, skapa mapp för certifikat på hostmaskinen (t.ex. /srv/matcha-kontraktet/ssl). Kopiera dit certifikatet (.key-fil och .crt-fil). Skapa DNS-pekning till hostmaskinen, som matchar certifikatnamnet.
4. Uppdatera variablerna i .env-filen med parametrar som stämmer med driftsmiljön (bland annat inloggningsuppgifter för olika tjänster, IP till fastAPI m.m.)
5. Skapa mappen för för lagring av databaser och backuper (t.ex. /data, kan ändras till valfri annan sökväg i docker-compose.yml)
6. Skapa en "personal login token" kopplad till ditt github-konto, den behövs för att kunna hämta Docker-avbildningar. Spara i en fil med namnet token.txt i deploymentmappen från punkt 1.
7. Kör deployment-scriptet `sh deployment.sh`. Detta kommer att hämta alla Docker-avbildningar, skapa användare i databaserna och starta alla tjänster.

# Kontrollera

För att se att tjänsterna har startat som de ska, kör kommandot `docker-compose ps`. Sex tjänster ska vara igång:
* **nginx** - proxy som tar hand om användarnas anrop till webbapplikationen och underliggande tjänster, samt hanterar eventuella SSL-certifikat.
* **frontend** - webbgränssnittet, som möter användarna
* **backend** - serverdelen av webbapplikationen, hanterar anrop till fastAPI via Slussen, uppslagning av folkbokföringsuppgifter och matchning av kontrakt och adresser
* **api** - Slussen, det mellanlager som förenklar anrop till och svar från fastAPI
* **postgres** - databasmotorn som har databaser för backend (webbanvändare, kontrakt och folkbokföringsuppgifter som är under granskning) och Slussen (api-användare)
* **postgres-backup** - cron-script som gör backup av databaserna i postgres varje dag 23:00.

# Felsöka

All loggning sker i Docker-containrarna. För att se loggar från alla containrar, kör kommandot `docker-compose logs -ft` (-f uppdaterar visningen löpande, och -t visa tidsstämpel för varje meddelande).

Om du vill undersöka filer i en container eller köra kommandon i den, kan du starta ett kommandoskal i containern. Exempel: `docker-compose exec api /bin/sh` startar ett skal i Slussen-containern. I vissa containers finns bash, i andra bara sh (beroende på vilken basavbildning som använts).

# Uppdatera

För att hämta senaste versionen körs kommandona:
1. `docker-compose pull`
2. `docker-compose up -d`

I ovanliga fall kan man behöva manuellt stänga av tjänsterna med `docker-compose down` innan man startar dem igen med up. Typiska symptom på detta är när vissa tjänster får nya interna IP-nummer och inte kan hitta varandra längre.

# Avinstallation

För att helt avinstallera Matcha kontraktet:
1. `docker-compose rm -v` (rm tar bort tjänsterna, -v tar även bort interna diskvolymer som tjänsterna skapat)
2. Radera /data (eller den mapp du ändrat till i punkt 5 under installera).
