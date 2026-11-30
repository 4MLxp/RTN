# Generator RTN — ONPCSB

Completează mai ușor un raport RTN și salvează-l în format XLSX, pentru o încărcare mai simplă pe platforma ONPCSB.

**Doar pentru raportori de tip casă de schimb valutar.**

## Aplicația

👉 **[Deschide generatorul](https://4mlxp.github.io/RTN/)**

Rulează întreagă în browser, fără server. Nu trimite și nu stochează nimic online — toate datele rămân pe dispozitivul tău.

## Ce face

- Construiește fișierul XLSX de raportare RTN, în formatul cerut de ONPCSB
- Calculează automat echivalentul în EUR după cursul BNR
- Validează CNP-ul și marchează pragul de 10.000 EUR
- Ține opțional o bază de clienți raportați (fișier `settings.json` local)

## Cum face

- Totul rulează în browserul tău, dintr-un singur fișier HTML — fără server, fără instalare.
- Fișierul XLSX e construit cu biblioteca [SheetJS](https://sheetjs.com), în formatul cerut de ONPCSB.
- Cursul BNR e preluat automat (API public cursbnr.ro / fișierele oficiale BNR); dacă nu e disponibil, îl introduci manual.
- Datele firmei și clienții se păstrează în fișierul `settings.json`, local pe dispozitivul tău.

## Butoane și opțiuni

- **Temă închisă/deschisă** — schimbă culorile de fond ale paginii de completare.
- **Salvează setări** (opțional) — salvează un fișier cu setările firmei pe dispozitivul pe care completezi raportul.
- **Încarcă setări** — încarcă de pe dispozitiv (PC/telefon/tabletă) setările firmei și eventualii clienți salvați din alte rapoarte.
- **Descarcă XLSX** — descarcă excelul cu raportul pentru tranzacțiile salvate până acum. Dacă ai un fișier de setări încărcat, odată cu excelul se descarcă și versiunea cu ultimii clienți adăugați din tranzacțiile raportului curent.
- **Calculează EUR (curs BNR)** — calculează echivalentul sumei depuse de client în euro, la cursul BNR din ziua tranzacției (sursa cursBNR.ro).
- **Curs BNR manual** — dacă nu se poate prelua cursul automat, îl completezi aici manual, pentru valuta tranzacționată și pentru euro.
- **Salvează tranzacția** — adaugă tranzacția curentă la raport și începe una nouă.
- **Golește** — șterge toate datele completate în tranzacția curentă.

### Bife

- **Tranzacție legată de precedenta (același client)** — copiază automat din tranzacția anterioară datele personale ale clientului.
- **Clientul este beneficiarul real al fondurilor** — odată debifată, poți completa datele beneficiarului real al tranzacției, dacă acesta nu se află la ghișeu.

### Observații

Dacă s-au completat toate detaliile tranzacției, câmpul Observații menționează automat „CLIENTUL A DEPUS XXXX RON/VALUTA ȘI A RETRAS XXXXX RON/VALUTA. CURS X.XXX RON/VALUTA". Mențiunea se poate schimba scriind alt text în căsuță.

## Confidențialitate — important

- Pe GitHub se urcă **doar** aplicația (`index.html`). Nu conține date personale.
- Fișierul `settings.json` **NU se urcă niciodată** online — conține CNP-uri și date de clienți. Fiecare îl ține local, pe dispozitivul lui.

## Licență și răspundere

Cod propriu: licență MIT (vezi `LICENSE`). Include biblioteca [SheetJS](https://sheetjs.com) (Apache 2.0) pentru generarea XLSX.

Aplicația este oferită **ca atare** ("AS IS"), fără nicio garanție și fără alte responsabilități. Dacă vă ajută, cu atât mai bine.
