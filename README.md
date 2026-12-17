# <h1 align="center">**Projekt na čištění PC**</h1>

## <h1 align="center">Základní informace</h1>
- Když čistíme PC, je potřeba ho vyčistit nejen od prachu, ale také od zbytečností v softwaru, které jen napomáhají k pomalosti našeho počítače. Tudíž je jasné, že základní rozdělení bude na fyzické (hardwarové) a systémové (softwarové)
- Musíme dbát také na bezpečnost, což je velice podstatná složka, ačkoliv se to třeba někomu nezdá jako důležitost
  - Především jde o úraz elektrickým proudem, dále se můžeme poranit o ostré části jednotlivých komponentů
  - Další, spíše psychický, úraz může nastat, když nějaký drahý komponent poničíme, bude to bolet nejen peněženku, ale také naši psychiku
- Do tohoto projektu také zařadím i výměnu pasty na procesoru, což počítám také jako součást údržby

---

## 1. Úvod a proč PC čistit

**Jak správně vyčistit a udržovat počítač?** *Tuto otázku se pokusím nějak rozklíčovat i pro ty (jako já doteď), kteří na tyto aktivity velice spolehlivě kašlou a vědí, že je to potřeba. Půjde hlavně o odstranění prachu, výměnu teplovodivé pasty na procesoru a základní úklid v systému. Pravidelná údržba nevyžaduje složité vybavení, ale výrazně ovlivňuje, jak dobře bude počítač fungovat.*

### Hlavní důvody, proč PC čistit
- **Nižší teploty a lepší výkon:** Prach ucpává chladiče a ventilátory, takže teplo zůstává uvnitř. Při vysokých teplotách si procesor nebo grafická karta snižují výkon (tzv. *thermal throttling*), aby se nepřehřály.
- **Tišší chod:** Zaprášené ventilátory se musí točit na vyšší otáčky, aby počítač uchladily, což způsobuje zbytečný hluk.
- **Delší životnost součástek:** Dlouhodobé přehřívání namáhá elektroniku, ložiska ventilátorů i samotnou teplovodivou pastu, která rychleji vysychá.
- **Přehlednější a svižnější systém:** Občasný úklid nepotřebných souborů a programů uvolní místo na disku a pomůže udržet počítač v dobré kondici.
  
---

## 2. Potřebné pomůcky a nářadí

*Před začátkem práce je dobré připravit si všechny nástroje na jedno místo. Stačí několik základních věcí.*

### Základní výbava na čištění prachu a povrchů
- **Stlačený vzduch ve spreji (nebo elektrický ofukovač):** Slouží k šetrnému vyfoukání prachu z chladičů, ventilátorů a hůře přístupných míst *(v mém případě se bude jednat o kompresor, je to taky možnost jak to udělat)*.
- **Jemný antistatický štětec:** Pomůže uvolnit usazený a přilepený prach z lopatek ventilátorů nebo z žeber pasivu, který samotný vzduch neodfoukne.
- **Utěrky z mikrovlákna:** Nepouštějí vlákna a nepoškrábou povrch – ideální na utření skříně, prachových filtrů i displeje.
- **Křížový šroubovák (PH1 / PH2):** Na povolení šroubků bočnice skříně a případné uvolnění ventilátorů nebo chladiče.

### Pomůcky pro výměnu teplovodivé pasty
- **Nová teplovodivá pasta:** Zajišťuje efektivní přenos tepla mezi procesorem a základnou chladiče (např. *Arctic MX-4* nebo *MX-6*).
- **Isopropylalkohol (IPA) nebo čisticí ubrousky na elektroniku:** Rychle se odpařuje a bez zbytků rozpustí starou, zaschlou teplovodivou pastu.
- **Papírové utěrky nebo vatové tyčinky:** Na opatrné setření rozpuštěné staré pasty z povrchu procesoru (IHS) a chladiče.

---

## 3. Bezpečnost
*Dodržování bezpečnostních zásad chrání nejen tvé zdraví, ale i drahé komponenty a uložená data před nevratným poškozením.*

> [!WARNING]
> **Před otevřením skříně vždy vypni PC a vytáhni napájecí kabel ze zásuvky.**

### Zásady před začátkem
- **Odpojení od elektřiny:** Vypni počítač, přepni vypínač na zdroji do polohy `0` (OFF), odpoj napájecí kabel i všechny periferie a zmáčkni tlačítko zapnutí na skříni (vybiješ tím zbytkový proud).
- **Ochrana proti statické elektřině (ESD):** Statický výboj z ruky může zničit základní desku nebo RAM. Nečisti PC na koberci a před dotykem komponent se dotkni uzemněného kovu (např. nenatřené části radiátoru nebo kovové kostry skříně).
- **Vhodné prostředí a ochrana zdraví:** Pracuj v dobře větrané místnosti nebo venku, ať nevdechuješ zvířený prach. Dej pozor na ostré hrany plechů uvnitř skříně.

### Na co si dát pozor během čištění
- **Přidržování ventilátorů:** Při foukání stlačeným vzduchem ventilátor jemně přidrž prstem. Prudké roztočení může zničit ložiska nebo vygenerovat zpětný proud do desky.
- **Žádný běžný vysavač uvnitř PC:** Plastová hubice vytváří silnou statickou elektřinu a hrozí ulomení drobných součástek.
- **Bez vody a agresivní chemie:** Na elektroniku nikdy nepoužívej vodu ani čističe s alkoholem či rozpouštědly (hrozí zkrat a poškození povrchu monitoru). Používej pouze stlačený vzduch, suchý jemný štětec a mikrovláknovou utěrku.
- **Správná poloha nádoby se vzduchem:** Sprej se stlačeným vzduchem drž vždy svisle – při naklonění může vystříknout tekutý plyn, který součástky namrazí a poškodí.

---

## 4. Čištění vnitřku PC a výměna teplovodivé pasty

*Uvnitř počítačové skříně se hromadí nejvíce prachu, který zhoršuje chlazení. Po vyčištění prachu následuje výměna teplovodivé pasty, která zlepšuje přenos tepla mezi procesorem a chladičem.*

### Odstranění prachu z vnitřku PC
- **Prachové filtry a mřížky:** Vyjmi prachové filtry, vysaj nebo vyfoukej z nich prach a případně je otři vlhkou utěrkou z mikrovlákna (před vrácením musí být dokonale suché).
- **Ventilátory a chladiče (CPU, GPU, skříň):** Jemně přidrž lopatky ventilátoru, aby se neroztočily, a vyfoukej prach stlačeným vzduchem. Zaschlý prach na lopatkách nebo žebrech chladiče uvolni jemným štětcem.
- **Zdroj a okolí komponent:** Vyfoukej prach z mřížek zdroje (neotvírej jeho kryt) a lehce ofoukni základní desku i okolí grafické karty bez přímého kontaktu nádoby se součástkami.

### Výměna teplovodivé pasty na procesoru (CPU)
1. **Sundání chladiče:** Odpoj kabel ventilátoru chladiče od základní desky, povol upevňovací šrouby nebo spony a chladič opatrně sejmout z procesoru. Pokud drží pevně kvůli zaschlé pastě, lehce jím zakývej do stran – netahej za něj silou.
2. **Odstranění staré pasty:** Starou pastu z horního rozvaděče tepla procesoru i ze základny chladiče setři papírovou utěrkou. Zbytky rozpusť malým množstvím isopropylalkoholu (IPA) na vatové tyčince nebo utěrce a nech povrch zaschnout.
3. **Nanesení nové pasty:** Doprostřed procesoru nanes tenkou vrstvu nové teplovodivé pasty (např. malé zrnko hrášku nebo tenký křížek). Pastu nemusíš roztírat prstem – rovnoměrně se rozprostře po přitlačení chladiče.
4. **Zpětná montáž:** Nasaď chladič zpět na procesor, rovnoměrně a s citem dotáhni upevnění a zapoj zpět kabel ventilátoru do správného konektoru (obvykle `CPU_FAN`) na základní desce.

<img width="640" height="479" alt="images" src="https://github.com/user-attachments/assets/3ea3f33f-e82c-42ca-b17b-ecc6c4ab75eb" />

---

## 5. Čištění vnějšku PC skříně

*Na vnějším povrchu počítačové skříně, v průduších a kolem portů se rychle usazuje prach, který může omezovat nasávání vzduchu dovnitř. Pravidelným otřením zlepšíš proudění vzduchu i celkový vzhled sestavy.*

### Plechové a plastové části skříně
- **Vnější plášť a čelní panel:** Otři suchou nebo jen mírně navlhčenou utěrkou z mikrovlákna, aby se na povrchu nedržel prach a otisky prstů.
- **Větrací mřížky a perforace:** Usazený prach v mřížkách opatrně uvolni jemným štětcem a vyfoukej stlačeným vzduchem směrem ven od skříně.

### Průhledná bočnice (temperované sklo / plexisklo)
- **Skleněná bočnice:** Vyčisti utěrkou z mikrovlákna a šetrným přípravkem na sklo nebo displeje (nastříkej ho vždy na utěrku, ne přímo na skříň).
- **Akrylátová (plexisklová) bočnice:** Používej pouze velmi jemnou mikrovláknovou utěrku bez tlaku a bez alkoholu, protože plexisklo se snadno poškrábe nebo zmatní.

### Konektory, tlačítka a spodní část skříně
- **USB, audio a zadní porty:** Prach z konektorů na předním panelu i na zadní straně skříně opatrně vyfoukej stlačeným vzduchem – nikdy do portů nestrkej kovové předměty.
- **Spodní nožičky a prostor pod PC:** Otři spodní část skříně a místo, kde počítač stojí (zvlášť pokud je na zemi), protože právě odtud ventilátory nasávají nejvíce prachu.

---

## 6. Softwarové čištění a optimalizace systému

*Po fyzickém vyčištění se vyplatí udělat pořádek i v operačním systému. Pomůže to uvolnit místo na disku, zrychlit spouštění počítače a udržet systém bezpečný.*

- **Dočasné soubory a koš:** Smaž zbytečné dočasné soubory a vyprázdni koš (např. pomocí vestavěného nástroje *Vyčištění disku* nebo *Úložiště* ve Windows).
- **Programy po spuštění:** Zakaž nepotřebné aplikace, které se automaticky zapínají při startu systému (v *Správci úloh* na kartě *Spouštění*), čímž zkrátíš dobu načítání PC.
- **Odinstalace nepoužívaného softwaru:** Odstraň programy a hry, které už nepoužíváš a zabírají místo.
- **Aktualizace a kontrola zabezpečení:** Nainstaluj důležité aktualizace operačního systému a ovladačů a proveď kontrolu počítače antivirem.

---

## 7. Závěr a doporučený interval údržby

*Pravidelná údržba nevyžaduje mnoho času, ale předchází přehřívání, hlučnosti i zbytečným poruchám. Nejlepší je přizpůsobit interval prostředí, ve kterém počítač stojí (více prachu znamená častější čištění).*

| Činnost | Doporučený interval | Poznámka |
| :--- | :--- | :--- |
| **Prachové filtry a vnější skříň** | Každé 1–3 měsíce | Častěji při domácích mazlíčcích nebo PC na zemi |
| **Vnitřní prach (ventilátory, chladiče)** | Každých 3–6 měsíců | Vždy vyfoukat s přidržením ventilátorů |
| **Softwarový úklid a aktualizace** | 1× za měsíc až čtvrtletí | Dočasné soubory, programy po startu, antivir |
| **Výměna teplovodivé pasty na CPU** | 1× za 1–2 roky (nebo při vysokých teplotách) | Jen pokud teploty znatelně stoupnou |

*Shrnutí:* Krátká a pravidelná péče udrží počítač tichý, chladný a spolehlivý po dlouhou dobu.

TEPLOTY PŘED ČIŠTĚNÍM

<img width="525" height="151" alt="Snímek obrazovky 2026-12-16 160616" src="https://github.com/user-attachments/assets/0f337296-ed54-441a-9261-4838b63d6690" />
<img width="512" height="61" alt="Snímek obrazovky 2026-12-16 160630" src="https://github.com/user-attachments/assets/3c1bdb0d-c3d9-48b5-9dc6-98cbca426a4b" />
<img width="535" height="139" alt="Snímek obrazovky 2026-12-16 160557" src="https://github.com/user-attachments/assets/063bd237-e8b1-4d05-8409-7a9226407120" />
<img width="506" height="59" alt="Snímek obrazovky 2026-12-16 160610" src="https://github.com/user-attachments/assets/1324834c-4c35-4d85-a6c7-f05cec5ad617" />


















