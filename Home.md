# UPS CORP
Projekt který se zaměřuje na sledování užití UPS bytu, pomocí několika jednoduchých nástrojů, jako je RFID čtečka či v budoucnu phybový detektor. Je cílem, aby prostředí mělo možnost dát o “sobě” vědět, jak moc se používá, za účelem zlepšení a řešení. Dát prostředí vidění, sluch a hmat (u tohohle si nejsem jist jsem tím myslel). Možná, pokud bude i možnost v budoucnu přidat chuť a čich.
- nyní sídlíme v Praze, nevíme co bude dál, zda se nám prodlouží smlouva nebo ne. Mění se chování člověka na základě toho kde bydlí?

## K ANÁLY
kanály, kterými lze komunikovat. Vnitřní a Externí.

### UPS CHAT
propojení s telegramem, kde si bude člověk moci vytáhnout jakékoliv data, které se zpracují z UPS ANAL a zeptat se na svoje data, které má zaznamenané v UPS CORP.

### UPS WEB
stránky, které budou obecné informace o užívání bytu. např. kolikrát byl vynesen koš tenhle měsíc. kolik se kumulativně strávilo času na WC. Kolik lidí je nejvíce v kuchyňi? Kdy je chodba nejvíce využívaná? atd.

## DATA
veškeré zpracování dat, které se zaznamenají do jednotlivých modulů.

### UPS ANAL
aka UPS ANALYTICS. Analýza dat, které jsou nasbírané z podpůrných modůlu, které se postupně naimplementují do UPS bytu. grafy
#### UPS IN/OUT pie chart
tenhle graf znázorňuje kolik času stráví člověk venku a uvnitř
#### UPS BAR chart
srovnání všech obyvatelů UPS, větně hostů
#### UPS IN/OUT count
počet zalogovaných IN a OUT od začátku
#### UPS HEATMAP IN
heatmapa, která ukazuje kdy si člověk loguje domů aukazuje nejvyšší aktivitu příchodů
#### UPS PERSONAL HEATMAP IN
personální heatmapa, která ukazuji aktivitu uživatele v dnech a rozdělena na hodinové úseky příchodů

### UPS DATA
databáze, která obahuje veškeré logy, které půjdou z modulu
- toho stále nedokáži nějak uchopit

## MODULY
časy jsou velmi obecné, protože dokáži jen trackovat kdy se člověk pípne a nikoliv už jeho aktivitu v rámci bytu, takže čas, kdy je člověk IN obsahuje velkou část, kdy také spí. Doposud nejsou další moduly aktivní, aby se dalo říci více informací o tom, co člověk dělá v tom bytě.
### UPS IN/OUT
logování příchodu a odchodu člověka

- každý člen má UPS CARD a tou se může pípat u vstupu do bytu. zaznamenává se vstupní či odchozí čas
- později použít lepší řešení než je RFID karta a RFID čtečka. možná RFID brána? :D
- je otravné se pořád logovat kartičkou, je potřeba lepší řešení

### UPS POOP
prvně kumulativní čas použití WC, později bude POOP SCORE. Každý bude mít logovanej čas na sebe a bude se logovat. první místo bude mít titul **POOP LORD**.

- pomocí detekce pohybu a později nějaké řešení, aby se dalo párovat s člověkem

### UPS TRASH
vynášení odpadů je zatím dost old school. přehazujeme si kousek papíru a není to efektivní, jelikož na to zapomínáme. mnohdy, také nevím co vlastně vynášíme. možná bych to chtělo ještě analyzování toho jaký odpoad se vynáší.

- prvotně udělat mechanismus, na přepínání povinnosti vynášet odpad. (tlačítko?)

### UPS HOST
systém pro hosty. za každou návštěvu by mohli dostat nějaké speciální věci. 

- 5návštěva 5-ti vrstvý toaletní papír 
- 9návštěva úklid random části bytu 
- 10návštěva večeře podle přání. 
- 500návštěva stříbný host 
- 1000návštěva zlatý host 
- 2000návštěva platinový host 
- atd.

### UPS CERTIFICATE
certifikát pro lidi co byli flashnuti Andrejem

- Roman
- Linh (nejsem si jist, zda to bylo legit, takže možná znovu…)