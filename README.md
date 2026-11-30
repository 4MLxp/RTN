# Generator RTN — ONPCSB

Completează mai ușor un raport RTN și salvează-l în format XLSX, pentru o încărcare mai simplă pe platforma ONPCSB.

**Doar pentru raportori de tip casă de schimb valutar.**

## Aplicația

👉 **[Deschide generatorul](https://4MLxp.github.io/RTN/)**

Rulează întreagă în browser, fără server. Nu trimite și nu stochează nimic online — toate datele rămân pe calculatorul tău.

## Ce face

- Construiește fișierul XLSX de raportare RTN, în formatul cerut de ONPCSB
- Calculează automat echivalentul în EUR după cursul BNR
- Validează CNP-ul și marchează pragul de 10.000 EUR
- Ține opțional o bază de clienți raportați (fișier `settings.json` local)

## Licență

Cod propriu: licență MIT (vezi `LICENSE`). Include biblioteca [SheetJS](https://sheetjs.com) (Apache 2.0) pentru generarea XLSX.
