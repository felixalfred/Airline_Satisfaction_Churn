# Airline Satisfaction

Vilka faktorer gör flygpassagerare nöjda eller missnöjda? Vi jämför logistisk regression och Random Forest.

**Författare:** Jiyan Berg, Felix Håkansson, Peter Andersson och Eddie Mellström  
**Kurs:** Statistisk programmering och maskininlärning

## Innehåll

| Fil | Beskrivning |
|---|---|
| `Last_Airline_Supervised.ipynb` | Analysen och modellerna |
| `Airline_data_raw.csv` | Rådata |
| `requirements.txt` | Python-paket med versioner |

## Kör projektet

Du behöver [Python 3.14](https://www.python.org/downloads/) och [VS Code](https://code.visualstudio.com/) med tilläggen **Python** och **Jupyter**.

1. Hämta projektet: klicka på **Code → Download ZIP** och packa upp (eller använd `git clone`).
2. Öppna mappen i VS Code och öppna en terminal (**Terminal → New Terminal**).
3. Skapa en virtuell miljö och installera paketen.

   Windows:

   ```
   py -3.14 -m venv .venv
   .venv\Scripts\python -m pip install -r requirements.txt
   ```

   macOS/Linux:

   ```
   python3.14 -m venv .venv
   .venv/bin/python -m pip install -r requirements.txt
   ```

4. Öppna `Last_Airline_Supervised.ipynb`, välj **Select Kernel → Python Environments → .venv** och klicka på **Run All**.

Vissa celler (korsvalidering och forward selection) kan ta några minuter..
