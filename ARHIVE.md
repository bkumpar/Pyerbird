# ARHIVE.md

**Status:** arhivirano, kod na grani `main` (default).
**Nastalo:** 2012., kao od nule napisan ctypes binding na Firebird C API: DPB, TPB, status vektor i XSQLDA građeni ručno, portano iz `IBHeader.pas`.
**Problem koji je rješavao:** pristup Firebirdu iz Pythona bez kompilacije i bez tada nezrelih drivera.

## Što je
`fbclient.py` (učitavanje funkcija), `PyAPI.py`, `PyStructures.py` (DPB, TPB, status vektor), `XSQLDA.py`, te sloj `fbconnection`, `fbcursor` i `fbexceptions` po uzoru na PEP 249. Oko 1500 linija.

## U kojem je stanju stalo
Radilo je na 32-bitnom Pythonu 2, za DDL i DML bez parametara, jednu vezu i jedan kursor.

## Što ne radi danas
- Python 2 (`StandardError`, `print` naredbe), na Pythonu 3 se ne može ni parsirati
- handleovi su `c_long` (4 bajta) umjesto `c_void_p`, pa na 64-bitu klijent piše 8 bajtova u 4 i korumpira heap
- `XSQLVAR` ima `sqlind` kao `c_short` umjesto `short*`, uz `_pack_ = 1`: stride 154 umjesto 160, pa se ispravno čita samo prva kolona
- `DEFAULT_FIELDS_NUM_ALLOCATED = 10` bez drugog prolaza i realokacije, 11 kolona piše izvan buffera
- dijalekt 1 hardkodiran u `prepare` i `execute_immediate`
- `var.sqlind = addressof(c_short(0))` na četiri mjesta: adresa privremenog objekta, dakle viseći pokazivač
- `error_message()` vraća bajtove kao brojeve, ne tekst
- `fetchall`, `fetchmany` i `executemany` su `pass`, a `description()` i `rowcount()` su metode umjesto atributa
- `create_database` i `drop_database` referenciraju nepostojeći `self.status_vector_ptr`
- Firebird 3+ traži `Legacy_Auth` i `WireCrypt` za `SYSDBA`/`masterkey`, a FB4 i FB5 legacy auth gase po defaultu
- `libfbclient.so` bez verzije postoji samo uz `firebird-dev`

## Za oživljavanje
Nije preporučeno. Danas za isti problem `fdb` (čisti Python) ili službeni `firebird-driver`. Vrijednost ovog repoa je znanje o Firebird C API-ju na razini bajta.

---
Recenzija: 2026-12-15 (Alan)
