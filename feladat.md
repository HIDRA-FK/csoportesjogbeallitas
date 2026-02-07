

# Iskolai Linux jogosultsági rendszer

## Alaphelyzet

Egy iskola belső Linux szerverén felhasználói jogosultsági rendszert kell kialakítani.  
A rendszer több szerepkört kezel, eltérő hozzáférési szabályokkal.

---

## 1️ Felhasználói csoportok (KÖTELEZŐEN EZEK A NEVEK)

|Szerepkör|Csoport neve|
|---|---|
|Igazgatóság|`igazgatosag`|
|Tanárok|`tanarok`|
|Informatika|`informatika`|
|Diákok|`diakok`|
|Vendégek|`vendegek`|

---

## 2️ Felhasználók (KÖTELEZŐ NEVEK ÉS JELSZAVAK)

### Igazgatóság

|Felhasználónév|Csoport|Jelszó|
|---|---|---|
|`igazgato`|igazgatosag|`Igazgato2024`|

---

### Tanárok

|Felhasználónév|Csoport|Jelszó|
|---|---|---|
|`tanar1`|tanarok|`Tanar123`|
|`tanar2`|tanarok|`Tanar123`|

---

### Informatika

|Felhasználónév|Csoport|Jelszó|
|---|---|---|
|`adminit`|informatika|`AdminIT!23`|

---

### Diákok

|Felhasználónév|Csoport|Jelszó|
|---|---|---|
|`diak1`|diakok|`Diak2024`|
|`diak2`|diakok|`Diak2024`|

---

### Vendégek

|Felhasználónév|Csoport|Jelszó|
|---|---|---|
|`vendeg`|vendegek|`Vendeg123`|

---

## 3️ Mappastruktúra (KÖTELEZŐ ELNEVEZÉSEK)

A szerveren az alábbi mappák találhatók:

|Mappa neve|Rendeltetés|
|---|---|
|`igazgatosag`|vezetői dokumentumok|
|`tanarok`|tanári anyagok|
|`informatika`|informatikai adminisztráció|
|`tananyagok`|diákok számára elérhető tananyag|
|`nyilvanos`|mindenki által megtekinthető információ|

---

## 4️ Fájlok (KÖTELEZŐEN LÉTREHOZANDÓ)

### igazgatosag mappa

- `koltsegvetes.txt`
    
- `strategia.doc`
    

---

### tanarok mappa

- `orarend.txt`
    
- `dolgozatok.txt`
    

---

### informatika mappa

- `szerver_jegyzet.txt`
    
- `halozat.txt`
    

---

### tananyagok mappa

- `matek.pdf`
    
- `informatika.pdf`
    

---

### nyilvanos mappa

- `iskola_rendje.txt`
    
- `elerhetoseg.txt`
    

---

## 5️ Jogosultsági szabályok (SZÓ SZERINT EZEK)

### Igazgatóság (`igazgato`)

- MINDEN mappát lát
    
- MINDEN fájlt megnyithat és módosíthat
    
- Új fájlokat hozhat létre bárhol
    

---

### Tanárok (`tanar1`, `tanar2`)

- Hozzáférnek a `tanarok` mappához (olvasás + írás)
    
- Megtekinthetik a `tananyagok` mappa tartalmát
    
- NEM férhetnek hozzá az `igazgatosag` és `informatika` mappákhoz
    

---

### Informatika (`adminit`)

- MINDEN mappához hozzáfér
    
- Karbantartási és adminisztrációs célból fájlokat módosíthat
    

---

### Diákok (`diak1`, `diak2`)

- Csak a `tananyagok` mappát érhetik el
    
- Fájlokat NEM hozhatnak létre
    
- Fájlokat NEM módosíthatnak
    

---

### Vendég (`vendeg`)

- Csak a `nyilvanos` mappát láthatja
    
- Fájlokat kizárólag megtekinthet
    
- Más mappákhoz nem férhet hozzá
    

---

## 6️ Ellenőrzési követelmények

A rendszer akkor megfelelően működik, ha:

- minden felhasználó be tud jelentkezni a saját jelszavával
    
- tiltott mappák esetén a hozzáférés megtagadásra kerül
    
- a fájlok csak az engedélyezett felhasználók számára elérhetők
    
- az informatikai és igazgatósági felhasználó teljes hozzáféréssel rendelkezik
    

---

## Leadási állapot

A feladat akkor tekinthető befejezettnek, ha az összes fenti **név**, **mappa**, **felhasználó**, **fájl** és **jogosultság** pontosan a leírás szerint működik.
