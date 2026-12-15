# Customer Churn Prediction

Projekt predviđanja odlaska korisnika (*Customer Churn Prediction*) primjenom metoda strojnog učenja u Pythonu.

## 1. Opis projekta

Cilj ovog projekta je analizirati podatke o korisnicima telekomunikacijskog operatera te razviti klasifikacijski model koji predviđa hoće li korisnik prestati koristiti uslugu.

Predviđanje odlaska korisnika važan je problem u poslovnoj analitici jer pravovremeno prepoznavanje korisnika koji imaju povećanu vjerojatnost odlaska može pomoći tvrtkama u planiranju strategija zadržavanja korisnika (*customer retention*).

Projekt obuhvaća istraživačku analizu podataka (EDA), čišćenje i pripremu podataka, izgradnju klasifikacijskih modela te evaluaciju njihovih performansi.

## 2. Korišteni skup podataka

Za projekt se koristi **IBM Telco Customer Churn** skup podataka.

- Izvor: [Telco Customer Churn – Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- Broj zapisa: 7.043 korisnika
- Broj stupaca: 21
- Ciljna varijabla: `Churn`

Skup podataka sadrži informacije o korisnicima, njihovim ugovorima, korištenim uslugama, načinu plaćanja i troškovima.

Ciljna varijabla `Churn` označava je li korisnik napustio uslugu:
- `Yes` – korisnik je napustio uslugu.
- `No` – korisnik je ostao korisnik operatera.

## 3. Tehnologije i biblioteke

Projekt se razvija u Pythonu, koristeći Google Colab i Jupyter Notebook okruženje.

Korištene biblioteke:

| Biblioteka | Namjena |
|---|---|
| NumPy | Numerički izračuni |
| Pandas | Obrada i analiza podataka |
| Matplotlib | Vizualizacija podataka |
| Seaborn | Statistička vizualizacija |
| Scikit-learn | Predobrada podataka, izgradnja i evaluacija modela |

## 4. Istraživačka analiza podataka (EDA)

U početnoj fazi provedena je analiza strukture i kvalitete podataka.

Obuhvaćene su sljedeće aktivnosti:

- Pregled dimenzija i strukture skupa podataka.
- Analiza tipova podataka i deskriptivne statistike.
- Provjera nedostajućih vrijednosti i dupliciranih zapisa.
- Analiza distribucije ciljne varijable `Churn`.
- Analiza povezanosti pojedinih značajki s odlaskom korisnika.
- Analiza korelacija između numeričkih varijabli.

### Izdvojeni rezultati EDA analize

Analiza je pokazala nekoliko zanimljivih obrazaca:

- **Trajanje korištenja usluge (`tenure`):** korisnici koji su napustili uslugu imali su prosječno trajanje korištenja od približno 18 mjeseci, dok je kod korisnika koji su ostali prosjek iznosio približno 37,6 mjeseci.
- **Vrsta ugovora (`Contract`):** stopa odlaska iznosila je 42,71% za mjesečne ugovore, 11,27% za jednogodišnje ugovore i 2,83% za dvogodišnje ugovore.
- **Mjesečna naknada (`MonthlyCharges`):** korisnici koji su napustili uslugu imali su prosječnu mjesečnu naknadu od približno 74,44, dok je kod ostalih iznosila približno 61,27.
- **Internetska usluga (`InternetService`):** stopa odlaska korisnika s optičkim internetom (*Fiber optic*) iznosila je 41,89%.
- **Tehnička podrška (`TechSupport`):** stopa odlaska korisnika bez tehničke podrške iznosila je 41,64%.
- **Online sigurnost (`OnlineSecurity`):** stopa odlaska korisnika bez ove usluge iznosila je 41,77%, dok je kod korisnika koji su je imali iznosila 14,61%.

Navedeni rezultati predstavljaju opisne povezanosti u promatranom skupu podataka i ne podrazumijevaju uzročno-posljedične odnose.

## 5. Čišćenje i priprema podataka

U fazi pripreme podataka provode se sljedeće aktivnosti:

- Pretvorba varijable `TotalCharges` u numerički format.
- Obrada nedostajućih vrijednosti.
- Provjera dupliciranih zapisa.
- Uklanjanje identifikatora `customerID` iz skupa značajki.
- Kodiranje ciljne varijable `Churn` u binarni format:
  - `No` → `0`
  - `Yes` → `1`
- Razdvajanje ulaznih značajki (`X`) i ciljne varijable (`y`).
- Identifikacija numeričkih i kategorijskih značajki.

Za pripremu podataka planirana je primjena sljedećih postupaka:

- `StandardScaler` za standardizaciju numeričkih značajki.
- `OneHotEncoder` za kodiranje kategorijskih značajki.
- `ColumnTransformer` za objedinjavanje postupaka predobrade.

Predobrada će se implementirati unutar `Pipeline` objekta kako bi se spriječilo curenje informacija (*data leakage*) između trening i testnog skupa.

## 6. Planirani modeli strojnog učenja

Za rješavanje problema binarne klasifikacije planirana je implementacija i usporedba sljedećih algoritama:

1. **Logistic Regression** – početni interpretabilni klasifikacijski model (*baseline*).
2. **Decision Tree Classifier** – model temeljen na pravilima odlučivanja i rekurzivnoj particiji prostora značajki.
3. **Random Forest Classifier** – ansambl metoda koja kombinira veći broj stabala odlučivanja.

## 7. Evaluacija modela

Performanse modela usporedit će se pomoću sljedećih klasifikacijskih metrika:

- **Accuracy** – udio ispravno klasificiranih primjera.
- **Precision** – udio stvarnih odlazaka među korisnicima koje je model klasificirao kao korisnike koji odlaze.
- **Recall** – udio ispravno identificiranih odlazaka među svim stvarnim odlascima.
- **F1-score** – harmonijska sredina precision i recall metrike.
- **ROC-AUC** – mjera sposobnosti modela da razlikuje dvije ciljne klase.

Posebna pozornost posvetit će se metriki Recall jer je u kontekstu predviđanja odlaska korisnika važno identificirati što veći udio korisnika koji će napustiti uslugu.

## 8. Struktura projekta

```text
Customer_churn/
│
├── Customer_Churn_Prediction.ipynb
│
├── README.md
│
└── data/
    └── WA_Fn-UseC_-Telco-Customer-Churn.csv
```

*Napomena: CSV datoteka s podacima nije nužno uključena u repozitorij. Struktura direktorija prikazuje predloženu organizaciju projekta.*

## 9. Status projekta

Projekt je trenutno u fazi istraživačke analize podataka i pripreme podataka za modeliranje.

Planirani sljedeći koraci:

- [x] Učitavanje skupa podataka.
- [x] Početni pregled i analiza podataka.
- [x] Istraživačka analiza odabranih značajki.
- [x] Analiza korelacija numeričkih varijabli.
- [x] Provjera dupliciranih zapisa i identifikatora.
- [ ] Završetak čišćenja i pripreme podataka.
- [ ] Podjela podataka na trening i testni skup.
- [ ] Izgradnja klasifikacijskih modela.
- [ ] Evaluacija i usporedba modela.
- [ ] Analiza važnosti značajki i interpretacija rezultata.
- [ ] Završni zaključci.

## 10. Cilj projekta

Konačni cilj je razviti i evaluirati klasifikacijske modele za predviđanje odlaska korisnika te analizirati koje značajke najviše doprinose njihovim predikcijama.

Projekt služi kao praktična primjena metoda analize podataka, statistike i strojnog učenja na problemu iz poslovnog okruženja.
