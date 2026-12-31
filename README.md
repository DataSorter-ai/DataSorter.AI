# DataSorter.AI GOLD

Windows aplikace pro úklid, třídění a AI hledání duplicit fotek, videí a dokumentů.

- **Popelář** – uklidí odpad po Windows, Macu a NASu i prázdné složky
- **Přesné duplicity** – najde bitově stejné soubory a dokumenty Office se stejným obsahem, i napříč více disky
- **Třídění dat** – roztřídí fotky, videa, dokumenty a další podle typu, data a zařízení
- **Foto duplicity** – AI najde kopie, série a „smog“ (screenshoty, miniatury…)
- **Video duplicity** – pozná stejné video v jiném formátu, kvalitě nebo sestřihu

## Stažení

Nejnovější instalátor je v části [**Releases**](https://github.com/DataSorter-ai/DataSorter.AI/releases/latest).
Spusť `DataSorter.AI_Setup_v….exe` – program se nainstaluje do `C:\DataSorter` a na ploše vznikne zástupce.

Windows může u staženého instalátoru ukázat „Neznámý vydavatel“ (instalátor není digitálně podepsaný) – zvol **Další informace → Přesto spustit**.

## Automatické aktualizace

Aplikace si při spuštění (nejvýš jednou denně) zjistí, jestli je k dispozici novější verze. Když ano, nabídne ji, stáhne instalátor, ověří jeho otisk SHA-256 a nainstaluje ho.

- [`aktualizace_gold.json`](aktualizace_gold.json) – čte ho DataSorter GOLD (1.0.00 a novější)
- [`aktualizace.json`](aktualizace.json) – převádí starší verze 5.x na GOLD. Číslo 5.9.99 v něm je záměr.

Tento repozitář obsahuje jen instalátory a informace o verzích, ne zdrojový kód.
