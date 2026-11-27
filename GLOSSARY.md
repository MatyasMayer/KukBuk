# KukBuk

Sdílený receptář pro domácnost, přístupný ze spárovaných zařízení. Termíny jsou česky, v závorce je název používaný v kódu.

## Recepty

**Receptář** (`cookbook`):
Jediná společná sbírka receptů, kterou vidí a upravují všechna spárovaná zařízení. Neexistuje více receptářů ani jejich vlastníci.
_Avoid_: knihovna, účet, domácnost

**Recept** (`recipe`):
Popis jednoho jídla: název, porce, čas přípravy, zdroj, ingredience, postup, štítky a nejvýše jedna fotka.
_Avoid_: jídlo, položka

**Složka** (`folder`):
Pojmenované místo v receptáři, které obsahuje recepty a další složky, např. Pečení › Koláče. Recept leží v nejvýše jedné složce; recept bez složky leží v kořeni receptáře. Smazat lze jen prázdnou složku.
_Avoid_: kategorie, sekce, adresář

**Ingredience** (`ingredient`):
Jedna surovina v receptu, se strukturovaným množstvím a jednotkou (obojí nepovinné), názvem a poznámkou.
_Avoid_: surovina, položka

**Jednotka** (`unit`):
Míra množství ingredience z pevného seznamu (g, ml, ks, lžíce…), případně žádná. Volně psané jednotky neexistují.
_Avoid_: míra

**Skupina ingrediencí** (`ingredient group`):
Pojmenovaná část seznamu ingrediencí jednoho receptu, např. „Na těsto“.
_Avoid_: sekce, kategorie

**Krok** (`step`):
Jeden očíslovaný krok postupu receptu.
_Avoid_: instrukce

**Porce** (`servings`):
Počet porcí, pro který jsou uvedena množství ingrediencí. Přepočet porcí mění zobrazená množství, ne uložený recept.
_Avoid_: dávka, počet osob

**Štítek** (`tag`):
Volný textový popisek vlastnosti receptu, nezávislý na složce, např. „vegetariánské“, „rychlé“.
_Avoid_: kategorie, label

**Koš** (`trash`):
Místo, kde smazaný recept 30 dní čeká na obnovení, než je trvale smazán.
_Avoid_: archiv

## Zařízení

**Zařízení** (`device`):
Jeden prohlížeč nebo nainstalovaná aplikace s vlastním klíčem. Je to jediná identita v systému; uživatelé se nemodelují. Všechna zařízení mají stejná práva.
_Avoid_: uživatel, účet, klient

**Klíč zařízení** (`device key`):
Dlouhodobé tajemství, kterým se zařízení prokazuje. Server zná jen jeho otisk.
_Avoid_: token, heslo, API klíč

**Párovací kód** (`pairing code`):
Krátký jednorázový kód s omezenou platností, kterým už spárované zařízení pozve nové.
_Avoid_: pozvánka, OTP

**Párování** (`pairing`):
Uplatnění párovacího kódu novým zařízením, jehož výsledkem je nový klíč zařízení.
_Avoid_: registrace, přihlášení

**Zneplatnění** (`revocation`):
Trvalé odebrání přístupu jednomu zařízení.
_Avoid_: odhlášení, smazání zařízení
