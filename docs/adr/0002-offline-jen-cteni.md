# Offline jde jen číst, upravovat jde jen online

Aplikace drží úplnou kopii receptáře v IndexedDB, takže recepty jdou číst offline. Vytvářet, upravovat a mazat jde ale jen online. Úpravy offline by vyžadovaly frontu neodeslaných změn a dočasné fotky a konflikty by se objevovaly až dlouho po úpravě. iOS navíc nemá Background Sync. Mobilní data máme, takže nás to omezení nic nestojí.

## Consequences

- **Konflikty se řeší okamžitě.** Klient ke každému uložení pošle `base_revision`. Pokud recept mezitím změnilo jiné zařízení, server zápis odmítne a aplikace se hned zeptá, kterou verzi ponechat.
- **Synchronizace jde podle serverového čísla revize, ne podle času** (`GET /api/changes?after=N`).
- **Smazaný recept nezmizí úplně.** V databázi po něm navždy zůstane prázdný záznam, aby se o smazání dozvěděla i zařízení, která byla dlouho offline.
- **Id receptu generuje klient (UUID)** a recept se ukládá přes `PUT`. Opakovaný požadavek po výpadku spojení tak nevytvoří duplikát. Zároveň to nechává otevřenou cestu k pozdějším úpravám offline.
