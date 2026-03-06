### Conținut pentru pagina „Home” din Wiki

Poți copia tot textul de mai jos ca pagină principală de Wiki în GitHub (ex: `Home`):

```markdown
## Auto Job Applier for LinkedIn – Wiki

Acest Wiki explică, pas cu pas, cum să instalezi, configurezi și folosești botul care aplică automat la joburi **LinkedIn Easy Apply**, folosind datele și preferințele tale.

---

## 1. Ce face acest bot

Botul:

- caută joburi pe LinkedIn după cuvinte cheie și locații alese de tine;
- filtrează joburile după nivel de experiență, tip (full-time, part-time etc.) și alte criterii;
- deschide formularele **Easy Apply** și le completează automat:
  - cu datele tale personale,
  - cu răspunsuri predefinite la întrebări frecvente,
  - cu răspunsuri inteligente generate de modele AI (LLM) când nu există un răspuns predefinit;
- ține evidența joburilor la care a aplicat și a celor la care a eșuat, în fișiere CSV;
- îți oferă o interfață web simplă (Flask) în care poți vedea și filtra joburile la care ai aplicat.

Botul este gândit să ruleze **local**, pe calculatorul tău, folosind contul tău de LinkedIn.

---

## 2. Cerințe minime

- **Sistem de operare**: Windows 10/11 (funcționează și pe Linux/Mac, dar pașii pot diferi ușor)
- **Python**: versiunea 3.10+ (ideal 3.11)
- **Google Chrome** instalat
- Un cont de **LinkedIn** activ
- (Opțional) Chei / token-uri pentru furnizorii de LLM (OpenAI, etc.), dacă vrei răspunsuri generate automat

---

## 3. Descărcarea și instalarea

### 3.1. Clonare repo

Deschide un terminal (PowerShell / CMD) și rulează:

```bash
git clone https://github.com/GlangherStudent/auto-job-applier-linkedin-bot.git
cd auto-job-applier-linkedin-bot
```

### 3.2. Creare și activare mediu virtual

```bash
python -m venv venv
venv\Scripts\activate      # pe Windows
# sau: source venv/bin/activate  # pe Linux/Mac
```

### 3.3. Instalarea dependențelor

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

---

## 4. Structura proiectului (pe scurt)

- `app.py` – aplicația web (Flask UI) pentru vizualizarea joburilor aplicate.
- `runAiBot.py` – scriptul principal care pornește botul de aplicare.
- `config/`
  - `personals.py` – datele tale personale (nume, telefon, email, oraș etc.).
  - `search.py` – cuvinte cheie, locații și filtre pentru căutarea joburilor.
  - `questions.py` – întrebări/răspunsuri predefinite pentru formulare.
  - `settings.py` – setări generale (limite zilnice, timpi de pauză, etc.).
  - `constants.py`, `secrets.py` (dacă există) – constante și eventuale secrete locale.
- `modules/` – logica internă: Selenium, AI, selectare CV, fișiere CSV, anti-detectare etc.
- `templates/`
  - `index.html` – interfața web pentru istoricul aplicațiilor.
- `docs/` – documentație mai detaliată (overview, setup, usage, arhitectură).

---

## 5. Configurarea inițială

### 5.1. Configurarea datelor personale (`config/personals.py`)

În acest fișier setezi:

- numele complet;
- email-ul de contact;
- numărul de telefon;
- orașul / locația;
- link către profilul tău de LinkedIn;
- alte câteva câmpuri folosite des în formulare.

**Recomandare:** folosește date reale și actualizate, pentru că botul le va copia în formulare.

### 5.2. Configurarea căutării de joburi (`config/search.py`)

Aici setezi:

- lista de `search_terms` (ex: „Python Developer”, „Data Analyst”);
- `search_location` (ex: „Romania”, „Germany (Remote)”);
- filtre de experiență (junior / mid / senior);
- filtre de tip job (full-time, part-time, remote, hybrid etc.);
- liste de cuvinte / companii de **exclus** (joburi la care nu vrei să aplice).

Botul va folosi aceste setări pentru a filtra rezultatele de pe LinkedIn.

### 5.3. Întrebări și răspunsuri predefinite (`config/questions.py`)

Aici introduci întrebările des întâlnite în formularele Easy Apply și răspunsurile tale standard, de exemplu:

- „What is your salary expectation?” – răspunsul tău preferat;
- „How many years of experience do you have in X?” – răspuns numeric;
- întrebări tip „Yes/No”.

Când botul recunoaște o întrebare, va folosi automat răspunsul tău.

Dacă nu găsește o potrivire suficient de bună, poate apela la un **LLM** (model AI) pentru a genera un răspuns, în funcție de setările tale.

### 5.4. Setări generale (`config/settings.py`)

Exemple de setări:

- câte aplicații maxime pe zi;
- pauze și timpi de „citire” între acțiuni (pentru a nu părea robot);
- limba interfeței, logare, comportament UI;
- modul în care sunt alese CV-urile deja încărcate în LinkedIn.

---

## 6. Cum pornești botul de aplicare

### 6.1. Activarea mediului virtual

Dacă nu este deja activ:

```bash
cd auto-job-applier-linkedin-bot
venv\Scripts\activate
```

### 6.2. Pornirea botului

```bash
python runAiBot.py
```

Ce se întâmplă:

- se deschide Chrome și se navighează pe LinkedIn;
- dacă nu ești autentificat, loghează-te manual;
- botul începe să caute joburi și să aplice, conform setărilor;
- progresul și eventualele erori sunt afișate în terminal.

---

## 7. Interfața web (Flask UI) pentru istoricul aplicațiilor

### 7.1. Pornirea UI-ului

Într-un terminal cu mediul virtual activ:

```bash
python app.py
```

Apoi deschizi în browser:

```text
http://localhost:5000
```

### 7.2. Ce poți face în UI

- vezi lista joburilor la care s-a aplicat (din fișierele CSV);
- filtrezi și sortezi după:
  - titlu job,
  - companie,
  - dată aplicare,
  - status (aplicat, eșuat etc.);
- poți marca manual anumite joburi sau poți deschide anunțul în tab nou.

UI-ul este doar local, nu expune nimic public.

---

## 8. Fișierele CSV și istoricul aplicațiilor

Botul salvează aplicațiile în fișiere CSV (de exemplu în directoare gen `all_excels/`):

- fiecare rând reprezintă o aplicație;
- coloane tipice:
  - titlul jobului,
  - numele companiei,
  - link către job,
  - data aplicării,
  - status (success / fail / skipped),
  - motivul eșecului (dacă e disponibil).

Le poți deschide cu Excel, Google Sheets sau alt editor de tabele.

---

## 9. Siguranță, limitări și bune practici

- Folosește botul **numai pe contul tău** de LinkedIn.
- Respectă limitele de utilizare LinkedIn – nu crește prea mult numărul de aplicații/zi.
- Păstrează timpii de pauză (anti-detectare) activați pentru a imita comportamentul uman.
- Nu distribui fișierele `config/personals.py`, `secrets.py` sau cheile de API.
- Botul nu promite rezultate de angajare – doar te ajută să aplici mai repede.

---

## 10. Erori frecvente și soluții

### Browserul nu pornește / Selenium dă eroare

- verifică să ai **Google Chrome** actualizat;
- verifică dacă dependențele sunt instalate corect:
  - `pip install -r requirements.txt`.

### Botul se blochează în timpul aplicării

- pagina LinkedIn s-a schimbat (update UI);
- conexiune internet instabilă;
- ferestre pop-up / dialoguri suplimentare.

În aceste cazuri:

1. oprește botul din terminal (Ctrl + C),
2. re-pornește `runAiBot.py`,
3. verifică logurile și CSV-urile pentru a vedea unde s-a oprit.

### Răspunsurile AI nu apar

- verifică dacă ai setat corect cheile / providerul de LLM în fișierele de config;
- verifică dacă nu ai dezactivat fallback-ul LLM în `settings.py`.

---

## 11. Întrebări frecvente (FAQ)

**Î: Pot folosi botul pe mai multe conturi de LinkedIn?**  
R: Tehnic, da, dar se recomandă **un singur cont personal**, pentru a reduce riscul de blocare.

**Î: Botul poate încărca automat CV-uri noi pe LinkedIn?**  
R: Nu. Botul doar **selectează** dintre CV-urile deja urcate în profilul tău.

**Î: Pot rula botul pe server / în cloud?**  
R: Tehnic este posibil, dar proiectul este gândit pentru rulare locală, pe calculatorul tău.

---

## 12. Contribuții și raportare probleme

- Pentru bug-uri sau sugestii: folosește secțiunea **Issues** din GitHub:
  - `https://github.com/GlangherStudent/auto-job-applier-linkedin-bot/issues`
- Dacă vrei să contribui:
  - fă un fork,
  - creează un branch,
  - trimite un Pull Request cu descriere clară a modificărilor.

---

## 13. Licență

Proiectul este licențiat sub **GNU Affero General Public License v3 (AGPLv3)**.  
Vezi fișierul `LICENSE` din repository pentru detalii complete.
```
