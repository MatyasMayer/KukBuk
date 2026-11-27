# Fotky ukládáme v D1, ne v R2

Aplikace musí běžet zdarma a R2 podle všeho vyžaduje platební kartu. Fotky proto ukládáme jako BLOB do samostatné tabulky v D1. Telefon je před nahráním zmenší zhruba na 1280 px ve formátu WebP, tedy asi 200 kB. Limit D1 je 2 MB na řádek a 500 MB na databázi, takže se vejdou zhruba dva tisíce fotek. Fotky se nikdy nepřepisují (nová fotka dostane nové id) a stahují se jen přes API s klíčem zařízení. Přechod na R2 tak znamená změnit jedno místo v kódu.

## Consequences

- **Export databáze obsahuje i fotky a je proto velký.** Týdenní záloha se ukládá jako artefakt běhu GitHub Actions, ne do repozitáře.
- **Fotky se nedají zobrazit přes prosté `<img src>`.** Prohlížeč u něj nepošle hlavičku s klíčem zařízení. Klient proto fotku stáhne, uloží do IndexedDB a zobrazí přes `URL.createObjectURL`.
