# Vad gör flygpassagerare nöjda?
 
Grupparbete i Statistisk programmering och maskininlärning. Vi analyserar ca 130 000 enkätsvar från flygpassagerare för att ta reda på vilka delar av resan som betyder mest för om en passagerare blir nöjd. Vi använder logistisk regression och Random Forest.
 
## Resultat i korthet
- Random Forest gissar rätt på 94 % av passagerarna, jämfört med 57 % om man alltid gissar "inte nöjd".
- Online boarding är viktigast för nöjdheten, följt av wifi, underhållning ombord och benutrymme.
 
## Data
Datasetet kommer från Kaggle:
https://www.kaggle.com/datasets/arseniyshutko/binary-aviation-satisfaction-129k/data
 
Ladda ner filen, döp den till `Airline_data_raw.csv` och lägg den i samma mapp som notebooken.
 
## Kör projektet
1. Installera paketen:
   `pip install -r requirements.txt`
2. Öppna notebooken `Last_Airline_Supervised.ipynb` i Jupyter eller VS Code.
3. Kör alla celler (Restart & Run All).
 
## Innehåll
| Fil | Beskrivning |
|---|---|
| `Last_Airline_Supervised.ipynb` | Notebook med EDA, statistiska tester, modeller och slutsatser |
| `requirements.txt` | Paket som behövs för att köra notebooken |
| `README.md` | Den här filen |
 
## Gruppmedlemmar
- Jiyan
- Felix
- Peter
- Eddie