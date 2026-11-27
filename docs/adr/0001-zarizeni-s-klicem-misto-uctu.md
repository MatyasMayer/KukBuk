# Identitou je zařízení s klíčem, ne uživatelský účet

KukBuk používají dva lidé a nechceme hesla ani přihlašování. Každé zařízení proto dostane vlastní náhodný 256bitový klíč zařízení. Server ukládá jen jeho otisk SHA-512, ne samotný klíč. Nové zařízení se přidá párovacím kódem z už spárovaného zařízení a každé zařízení jde samostatně zneplatnit. Uživatelé se nemodelují a všechna zařízení mají stejná práva.

## Consequences

- **Rychlý otisk stačí.** Klíč má plnou entropii, takže pomalé hashování určené pro hesla (bcrypt, Argon2) není potřeba. Do limitu 10 ms CPU ve Workers by se ani nevešlo.
- **Párování musí proběhnout uvnitř nainstalované PWA.** Na iOS má nainstalovaná PWA vlastní úložiště, oddělené od Safari.
- **První zařízení a obnovení po ztrátě všech zařízení řeší skript mimo aplikaci.** Párovací kód zapíše přímo do D1 přes `wrangler`.
- **Ukradené zařízení může zneplatnit ostatní.** Obrana je stejný skript.
