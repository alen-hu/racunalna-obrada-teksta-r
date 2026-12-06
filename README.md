# Računalna obrada teksta u R-u za društvene znanosti <img src="rotR.svg" align="right" height="139" alt="logo rotR"/>

Ovo je otvorena mrežna knjiga o računalnoj obradi teksta za istraživače i studente društvenih znanosti. Pokazuje kako se tekstovi, od saborskih rasprava i političkih govora do opisa projekata i književnih djela, pretvaraju u podatke i analiziraju u programskom jeziku R. Knjiga počinje pripremom teksta i brojanjem riječi, a završava vektorskim reprezentacijama, velikim jezičnim modelima i generiranjem potpomognutim pretraživanjem.

Knjiga je dostupna na adresi [Računalna obrada teksta u R-u za društvene znanosti](https://alen-hu.github.io/racunalna-obrada-teksta-r/).

## Kome je namijenjena

Priručnik je namijenjen sociolozima, politolozima, komunikolozima, psiholozima i drugim društvenim znanstvenicima koji žele tekst analizirati sustavno i ponovljivo. Za praćenje je dovoljno osnovno znanje R-a i paketa iz skupine *tidyverse*. Metode objašnjavamo bez pretpostavke da čitatelj ima tehničko obrazovanje, a svaku pokazujemo na stvarnim podacima s kodom koji se može pokrenuti i prilagoditi.

## Što knjiga obuhvaća

- priprema i opis teksta, tokenizacija, učestalosti riječi i tf-idf

- rječnici i analiza sentimenta

- tematsko modeliranje, uključujući strukturno tematsko modeliranje i tematsko modeliranje vektorima

- nadzirano strojno učenje za klasifikaciju tekstova

- vektorske reprezentacije riječi i rečenica

- veliki jezični modeli, semantičko pretraživanje i generiranje potpomognuto pretraživanjem (RAG)

- posebnosti hrvatskog jezika, od lematizacije i morfologije do modela za hrvatski

- etika, pravni okvir i istraživačka praksa, uključujući zaštitu osobnih podataka i autorsko pravo

Posebnost knjige je dio posvećen hrvatskom jeziku. Na raspravama u Hrvatskom saboru pokazujemo što se mijenja kad metode razvijene za engleski primijenimo na jezik s bogatom morfologijom.

## Kako pokrenuti kod

Za renderiranje knjige ili pokretanje primjera potrebni su:

- [R](https://cran.r-project.org/) i [Quarto](https://quarto.org/),

- paketi koji se učitavaju na početku svakog poglavlja, među kojima su `tidyverse`, `tidytext`, `topicmodels`, `stm`, `glmnet`, `udpipe`, `uwot` i `dbscan`,

- za poglavlja o jezičnim modelima program [Ollama](https://ollama.com/) i paket `ollamar`. Modele koje koristimo, poput `nomic-embed-text`, `bge-m3` i `qwen2.5:7b`, pokrećemo lokalno, pa tekstovi ne napuštaju računalo.

Knjiga se renderira iz glavne mape repozitorija naredbom

```bash
quarto render
```

## Podaci

Podaci nisu dio repozitorija. Dio njih zaštićen je autorskim pravom ili je objavljen pod licencama koje ne dopuštaju ponovnu objavu, a dio je prevelik za GitHub. Svako poglavlje u okviru s uputama navodi odakle se podaci preuzimaju i u koju ih mapu treba spremiti. Sve preuzete datoteke spremaju se u mapu `data/` koju Git ne prati. Prije preuzimanja podataka u glavnoj mapi repozitorija napravite mapu `data`.

Neki izračuni, poput vektora za tisuće dokumenata ili odgovora jezičnih modela traju dugo. Njihov kod prikazan je u poglavljima, ali se pri renderiranju ne pokreće, nego se učitavaju spremljeni rezultati. Upute za izradu tih rezultata nalaze se u istim poglavljima.

## Struktura repozitorija

```
├── _quarto.yml        postavke knjige
├── index.qmd          naslovnica i predgovor
├── *.qmd              poglavlja
├── references.qmd     popis literature
├── references.bib     bibliografija
├── custom.css         izgled knjige
├── images/            slike i logo
└── docs/              renderirana knjiga
```

## Kako je knjiga nastala

Priručnik je nastao iz bilježaka koje sam vodio dok sam i sam učio računalnu obradu teksta. Bilježio sam objašnjenja iz literature, primjere koda i rješenja problema na koje sam nailazio, a s vremenom su te bilješke prerasle u cjelovit tekst. Kad sam odlučio od njih napraviti knjigu, pri dovršavanju sam koristio jezični model Claude tvrtke Anthropic. Model je na temelju mojih bilježaka i literature koju sam odabrao dopunjavao i proširivao tekst, pisao i testirao kod, provodio analize i pripremao primjere. Dobar dio teksta tako je nastao u toj suradnji.

Temu, strukturu i sadržaj knjige odredio sam sam, kao i literaturu i podatke na kojima se temelji. Tekst, kod i rezultate pregledao sam i provjerio, pa za sav sadržaj knjige, uključujući i eventualne pogreške, odgovaram ja. Svi rezultati dobiveni su stvarnim izvršavanjem koda na navedenim podacima. Ovaj način nastanka navodim zato što je transparentnost o tome kako je neki tekst nastao dio dobre istraživačke prakse, kao što preporučujem i u poglavlju o etici.

## Kako citirati

Husnjak, A. (2026). *Računalna obrada teksta u R-u za društvene znanosti*. [ADRESA KNJIGE]

## Licenca

Kod u ovom repozitoriju objavljen je pod licencom [MIT](LICENSE). Slobodno ga koristite, mijenjajte i dijelite i u vlastitim istraživanjima uz navođenje izvora.

Tekst knjige, slike i logo objavljeni su pod licencom [Creative Commons Imenovanje-Nekomercijalno-Dijeli pod istim uvjetima 4.0 međunarodna (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.hr). Smijete ih dijeliti i prilagođavati uz navođenje autora, ali ne u komercijalne svrhe, a izmijenjene inačice morate dijeliti pod istom licencom.

Podaci koji se koriste u knjizi nisu dio repozitorija i podliježu licencijama svojih izvora, navedenima u poglavljima.

## Pogreške i prijedlozi

Ako pronađete pogrešku, nejasno objašnjenje ili kod koji ne radi, otvorite *issue* u ovom repozitoriju. Prijedlozi za nove primjere i teme također su dobrodošli.

---

## English summary

*Računalna obrada teksta u R-u za društvene znanosti* (Computational Text Processing in R for the Social Sciences) is an open online book in Croatian. It introduces social scientists to computational text analysis in R, from text preparation, word frequencies and dictionaries to topic models, supervised learning, word and sentence embeddings, large language models and retrieval-augmented generation. A dedicated part deals with Croatian, a morphologically rich language, using debates from the Croatian Parliament (ParlaMint) to show how methods developed for English need to be adapted. The final chapter covers research ethics, the EU and Croatian legal framework (GDPR, copyright and text and data mining exceptions, the Digital Services Act and the AI Act) and reproducible research practice. All examples use real data and run locally, including language models via Ollama. Data are not included in the repository; each chapter explains where to download them.
