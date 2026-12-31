# Átnézés – 2026. december 31.

- **Branch:** `claude/atnezes-2026-12-31`, a `main` `51e50eb` commitjára épül. Nem készült PR, és semmi nincs beolvasztva.
- **Verzió:** 7.21.0 → 7.22.0. Az eszközre ezt a verziót neked kell feltöltened.
- **Röviden:** Tíz firmware-hibát javítottam. A legfontosabb kettő: a görgő órákkal később magától elindulhatott, és a ventilátor állva maradhatott, amikor a görgő elindult. A teljes vázlat most PC-n is futtatható, így minden hibát először a régi verzión idéztem elő. A PC-s eszközökben is voltak hibák. Valódi eszközön semmi nem futott.

[Minden változás a GitHubon](https://github.com/manszabi/FanController_OTA_debug/compare/main...claude/atnezes-2026-12-31)

## 1. Javított hibák

### Biztonság és vezérlés

| # | Mi volt a baj | Mikor jön elő | Javítás |
|---|---|---|---|
| 1 | A görgő magától elindulhatott, órákkal azután, hogy leállt. | Sorozatos vagy programhiba miatti újraindulás után a „görgő járt" jelzés megmaradt. A következő feszültségesés ebből visszakapcsolta. | Minden olyan indulás törli a jelzést, amely nem állít vissza (`FIX-ESP-70`). |
| 2 | A görgő elindult, a ventilátor állva maradt. Ugyanazt a fokozatot újra kérve sem történt semmi. | Ha a fokozatot még álló görgőnél kérted, az appból vagy dupla kattintással. | A görgő indulásakor a kért fokozat is bekapcsol (`FIX-ESP-69`). |
| 3 | Beragadt relénél a görgő és a ventilátor még ment, amíg a napló a flashbe íródott. | Minden relé-hibánál. | Előbb minden kimenet lekapcsol, utána jön a napló (`FIX-ESP-73`). |
| 4 | Az ébresztő gombnyomás a görgőt is elindította. | Ha a gombot nagyjából 1,5–3 másodpercig tartottad nyomva. | Az ébresztő nyomás csak ébreszt (`FIX-ESP-75`). |
| 5 | Egy PIN nélkül csatlakozó telefon kizárta az appot, amíg csatlakozva maradt. | Egyszerre csak egy kliens csatlakozhat, és nem volt időkorlát. | 60 másodperc után a vezérlő bontja a kapcsolatot (`FIX-ESP-76`). |
| 6 | Három kattintás (automata mód) után elveszett az app fokozata. | Ha az app két másodpercen belül visszacsatlakozott. Az app csak változáskor küldi újra a fokozatot. | Automata módra váltáskor megszűnik a gomb elsőbbsége (`FIX-ESP-78`). |

### Mentés és hibanapló

| # | Mi volt a baj | Mikor jön elő | Javítás |
|---|---|---|---|
| 7 | A fokozat épp a relé kapcsolásakor íródott a flashbe, amit a firmware el akart kerülni. | 5 perc egyenletes tekerés után minden fokozatváltásnál. | Az 5 perces határidő az első nem mentett váltástól számít (`FIX-ESP-72`). |
| 8 | Tápfeszültség-tüske után nem állt vissza a görgő és a fokozat. | A chip ezt külön okként jelzi, és ez kimaradt a listából. | Úgy viselkedik, mint feszültségesés után (`FIX-ESP-71`). |
| 9 | Hálózatkimaradásnál a napló egy hibátlan relét nevezett meg (`1 STUCK`). | Ha járó görgőnél kiesik a hálózat, a biztosíték vagy a fő relé. | Új sor: `[relay] no AC (mains/main relay)` (`FIX-ESP-74`). |
| 10 | A be nem húzó relé sosem került a naplóba, bár a leírás szerint igen. | Mindig. | `[relay] N NOAC`, relénként és indulásonként egyszer (`FIX-ESP-77`). |

### PC-s eszközök

| # | Mi volt a baj | Mikor jön elő | Javítás |
|---|---|---|---|
| 11 | A `serial_monitor.py` az USB kihúzása után nem csatlakozott vissza, másodpercenként tíz hibasort írt. | Az eszköz minden kihúzásakor vagy újraindulásakor. | Lezárja a régi portot, és magától visszacsatlakozik. A darabokban érkező sorokat egyben írja ki. |
| 12 | Az `ota_diagnostic.py` a bootloader-, a merged- és a sérült fájlra is azt írta, hogy OTA-ra alkalmas. | Csak az első bájtot nézte. A kilépési kód mindig 0 volt. | A fejlécet, a lap típusát, az ellenőrzőösszeget és a méretet is nézi. |
| 13 | A `sender/ota.py` a bootloader- és a sérült fájlt is elkezdte feltölteni, hibánál pedig csak a hiba típusát írta ki. | Rossz fájl vagy bármilyen feltöltési hiba. | Csatlakozás előtt ellenőriz, kiírja a lap nevét és a hiba okát. |
| 14 | A `fan_stress.py --reconnect` rossz PIN-nel végtelenül próbálkozott, ami a vezérlőt is zárolja. | Hibás `--pin`. | Rossz PIN-nél megáll. |
| 15 | A `fan_stress.py` ciklusszáma és időkorlátja minden újracsatlakozáskor elölről indult. | Megszakadó kapcsolatnál sosem ért véget. | Az egész futásra számol, és hiba esetén nem 0 a kilépési kód. |
| 16 | A `fan_stress.py` nem vette észre az újraindulást, ha a napló megtelt. | Az 512 bájtos naplóból a legrégebbi sor kiesik, így a sorok száma nem nőtt. | A naplósorokat hasonlítja össze. |

## 2. Viselkedésváltozások – ezekre figyelj

- **Álló görgőnél kért fokozat:** a görgő indításakor a ventilátor is elindul. Eddig állva maradt.
- **PIN nélküli kapcsolat:** ha telefonos BLE-programmal kísérletezel, 60 másodperced van az `AUTH:` elküldésére.
- **A `sender/ota.py` szigorúbb:** ami nem ép C3- vagy C6-alkalmazás, azt nem küldi el.
- **A `fan_stress.py` kapcsolatszakadásnál 1-es kóddal lép ki.** Eddig mindig 0 volt.

## 3. Modernizálás, rendbetétel

- **Szimulátor a teljes vázlathoz** (`tests/firmware_sim.cpp`). Utánozza a lapot, a reléket, a hálózatot, a gombot, a telefont és az újraindulásokat, C3- és C6-kiosztással. 25 forgatókönyve néhány másodperc alatt lefut, és a CI is futtatja.
- Tesztek a PC-s eszközökhöz (`tests/test_tools.py`), Windowson is.
- OneButton 2.6.2 és `actions/checkout@v7`. A CI a `claude/` ágakra is lefut.
- A `loop()` 1 ms szünetet tart. Eddig a processzor folyamatosan teljes terheléssel futott.
- A README, a TOOLS_README és az OTA_TROUBLESHOOTING a kódhoz igazítva. Hibás volt például a bootteszt ideje, a villogás üteme, a soros kimenet alapállása és a `BROWNOUT` kódja, és szerepelt egy nem létező `ota_diagnostic.bat`.
- A munkamenet-hook tartalék útvonala sosem lépett életbe, ezt javítottam.
- A `todo` pontjai már mind elkészültek, a fájl most ezt mutatja.

## 4. Amit nem változtattam meg, de érdemes eldöntened

1. **A PIN gyárilag `123456`, és nyilvánosan olvasható.** Aki a közelben ismeri, új firmware-t is feltölthet. Ezt javaslom elsőként: írd át a `BLE_AUTH_PIN` értékét, és ugyanazt állítsd be az appban és a `sender/run.bat` fájlban.
2. **Ha a Bluetooth nem indul el, a gomb sem használható.** Az eszköz 10 másodperc hibajelzés után elalszik. Elképzelhető lenne, hogy ilyenkor kézi módban maradjon.
3. **Csak görgővel, app nélkül 1 óra után leáll,** akkor is, ha éppen tekersz. A leírás szerint szándékos, mert a görgő önmagában nem számít használatnak.
4. **A kézi módnak nincs időkorlátja.** Ha bekapcsolva felejted, a ventilátor és a görgő addig jár, amíg le nem állítod.
5. **Gombnyomás után 2 másodpercig az app fokozata elvész.** A gomb elsőbbsége szándékos, de az app ezt nem tudja, és csak a következő zónaváltáskor küld újra.
6. **Programösszeomlás (`PANIC`) után nincs visszaállítás.** Biztonságos döntés, de edzés közben leáll a görgő.
7. **A repóban 51 MB régi, 7.16.2-es fordítás van** (`build/esp32.esp32.*`). Törölhető, a friss fájlokat a `build.sh` állítja elő.

## 5. Ellenőrzés

| Mit | Eredmény |
|---|---|
| Szimulátor, eredeti 7.21.0 | 25 forgatókönyvből 15 elbukik |
| Szimulátor, 7.22.0, C3 és C6 | mind a 25 átmegy mindkét lapon |
| Ugyanez a valódi OneButton 2.6.2 könyvtárral | azonos eredmény |
| Ugyanez memória- és számolási hibák keresésével (C3) | a firmware-ben nincs találat |
| Valódi fordítás Arduino-ESP32 4.0.0-val, C3 és C6, hibakereséssel és anélkül | sikeres, figyelmeztetés nélkül (C3: 58%, C6: 66%) |
| A PC-s eszközök új tesztjei a régi eszközökön | mind a 16 elbukik |
| Ugyanezek a javított eszközökön | mind átmegy |
| `serial_monitor.py` virtuális soros porttal, kihúzás és visszadugás | visszacsatlakozik |

**Amit nem tudtam kipróbálni:** valódi ESP32-C3 vagy C6, valódi relék és 230 V, valódi Bluetooth-kapcsolat, OTA-feltöltés élő eszközre, soros port Windowson. Az első feltöltés után terhelés nélkül próbáld végig a gombot, a fokozatokat és az alvást.
