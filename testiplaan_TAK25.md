# Testiplaan – Juuksuri Broneerimissüsteem (salon-booking)
**Grupp:** TAK25  
**Kuupäev:** 21.05.2026  
**Koostaja:** TAK25

---

## 1. Rakenduse kirjeldus

**Rakenduse nimi:** Juuksuri Broneerimissüsteem (salon-booking)

**Eesmärk:** Veebipõhine rakendus, mis võimaldab klientidel broneerida juuksuri vastuvõtuaegu ning administraatoritel hallata teenuseid, töötajaid ja broneeringuid. Rakendus on ehitatud React (frontend) ja Node.js/Express (backend) tehnoloogiatel koos PostgreSQL andmebaasiga.

**Kolm olulisemat funktsiooni:**

1. **Broneering** – klient saab valida teenuse, töötaja, kuupäeva ja kellaaja ning esitada broneeringu.
2. **Admin sisselogimine** – administraator saab JWT-põhiselt sisse logida, et pääseda ligi haldusliidesele.
3. **Topeltbroneeringu vältimine** – süsteem ei luba sama töötaja juurde sama ajal kahte broneeringut teha.

---

## 2. Testimise eesmärk

Testimisega kontrollitakse, kas rakenduse põhifunktsioonid töötavad õigesti nii tavalises kasutuses kui ka vigaste sisendite ja äärmuslike olukordade korral.

**Miks on neid funktsioone vaja testida?**

- **Broneering** on rakenduse peamine kasutuseesmärk – selle viga muudab rakenduse kasutuskõlbmatuks.
- **Admin sisselogimine** on turvakriitiline – viga võib lubada volitamata isikutel hallata salongiteenuseid ja broneeringuid.
- **Topeltbroneeringu vältimine** tagab andmete tervikluse – ilma selleta võib salongi töökorraldus häiruda.

---

## 3. Testjuhtumid

| Nr | Testi nimetus | Testimise sammud | Oodatav tulemus | Tegelik tulemus | Märkused |
|----|---------------|-----------------|-----------------|-----------------|----------|
| T01 | Broneering – edukas loomine | 1. Ava rakendus avakuval (`http://localhost:3000`). <br>2. Klõpsa nuppu „Broneeri kohe". <br>3. **Samm 1:** Vali teenus nimekirjast (nt „Juukselõikus"). <br>4. **Samm 2:** Vali töötaja nimekirjast. <br>5. **Samm 3:** Vali kuupäev ja klõpsa vabal kellaajal. <br>6. **Samm 4:** Sisesta eesnimi, e-posti aadress ja telefoninumber. Klõpsa „Saada". <br>7. **Samm 5:** Vaata üle broneeringu kokkuvõte ja klõpsa „Kinnita broneering". | Kuvatakse roheline kinnitusteade „Broneering kinnitati edukalt!" koos töötaja nime, kuupäeva ja kellaajaga. Broneering salvestatakse andmebaasi. | | |
| T02 | Broneering – kontaktandmed täitmata | 1. Ava broneerimisleht ja läbi sammud 1–3 (teenus, töötaja, kuupäev ja kellaaeg). <br>2. **Samm 4:** Jäta eesnimi tühjaks, sisesta e-post ja telefon. <br>3. Proovi klõpsata „Saada". | Nupp „Saada" on keelatud (hall) ja ei reageeri klõpsule. Broneeringusse sammu 5 ei pääse. | | |
| T03 | Admin sisselogimine – õigete andmetega | 1. Ava admin-sisselogimisleht (`http://localhost:3000/admin/login`). <br>2. Sisesta õige admini **e-posti aadress** väljale „E-post". <br>3. Sisesta õige parool väljale „Parool". <br>4. Klõpsa „Sisenemine". | Admin suunatakse haldusliidesele (`/admin`). JWT-token salvestatakse, admin juhtpaneel avaneb. | | |
| T04 | Admin sisselogimine – vale parooliga | 1. Ava admin-sisselogimisleht (`http://localhost:3000/admin/login`). <br>2. Sisesta õige e-posti aadress, kuid vale parool. <br>3. Klõpsa „Sisenemine". | Kuvatakse punane veateade **„Kasutajanimi või parool vale"**. Haldusliidese leht ei avane. | | |
| T05 | Topeltbroneering sama ajal | 1. Loo broneering: vali töötaja A, kuupäev X, kellaaeg 10:00, sisesta kontaktandmed ja kinnita. <br>2. Alusta uut broneeringut: vali sama töötaja A, sama kuupäev X, kellaaeg 10:00. | Kellaaeg 10:00 ei ole enam saadaolevate aegade nimekirjas (see on broneeritud). Topeltbroneeringut ei saa teha. | | |
| T06 | Admin – uue teenuse lisamine | 1. Logi adminina sisse (`/admin/login`). <br>2. Ava admin juhtpaneel, leia jaotis „Teenused". <br>3. Klõpsa „Lisa teenus". <br>4. Sisesta teenuse nimi ja hind. <br>5. Klõpsa „Salvesta". | Uus teenus ilmub admin teenuste nimekirja. Uue broneeringu alustamisel (samm 1) on teenus kliendile nähtav valikute hulgas. | | |
| T07 | Mineviku kuupäeva blokeerimine (piirjuhtum) | 1. Ava broneerimisleht ja läbi sammud 1–2 (teenus ja töötaja). <br>2. **Samm 3:** Proovi kuupäevaväljal valida eilne kuupäev (nt `2026-05-20`). | Kuupäevaväli ei luba mineviku kuupäeva valida — eilne ja varasemad kuupäevad on kalenderis hallid ja mittevalitavad. Ainult tänane ja tuleviku kuupäevad on valitavad. | | |

---

## 4. Testitud olukorrad

| Olukorra tüüp | Testjuhtum |
|---------------|------------|
| Tavaline kasutusolukord | T01 – edukas broneering |
| Tavaline kasutusolukord | T03 – admin sisselogimine |
| Tavaline kasutusolukord | T06 – uue teenuse lisamine |
| Veaolukord | T02 – kohustuslik väli tühi |
| Veaolukord | T04 – vale parool |
| Veaolukord | T05 – topeltbroneering |
| Piiri-/erijuhtum | T07 – broneerimine mineviku kuupäevale |

---

## 5. Õnnestumise kriteeriumid

Test loetakse **õnnestunuks**, kui:
- tegelik tulemus vastab oodatavale tulemusele täielikult;
- andmed salvestatakse andmebaasi õigesti (või ei salvestata, kui see on oodatav);
- rakendus ei jookse kokku ega kuvata ootamatuid veateateid.

Test loetakse **ebaõnnestunuks**, kui:
- tegelik tulemus erineb oodatavast;
- rakendus lubab salvestada vigaseid andmeid (nt topeltbroneeringut);
- rakendus jookseb kokku või külmub.

---

## 6. Keskkond ja eeldused

- **Brauser:** Google Chrome (viimane versioon)
- **Seade:** lauaarvuti, ekraanilahutus 1920×1080
- **Frontend:** töötab aadressil `http://localhost:3000`
- **Backend:** töötab aadressil `http://localhost:5000`
- **Eeldused:** andmebaas on käivitatud, testikasutaja admin-konto on eelnevalt loodud, vähemalt üks teenus ja töötaja on andmebaasis olemas.
