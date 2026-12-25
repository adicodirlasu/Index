# Indicatorul de Încredere Macroeconomică – CFA România

Site-ul public al indicatorului lunar al Asociației CFA România, în română și engleză, cu paginile Indicatorul, Riscuri, Zona euro, Outlook, Forecast Dinner și Arhivă.

Adresa: https://adicodirlasu.github.io/Index/

## Fișiere

- `index.html` – pagina (codul, stilurile și graficele)
- `data.json` – datele lunare ale indicatorului și seria privind aderarea la zona euro
- `teme.json` – riscurile, edițiile Macroeconomic Outlook și sondajele Forecast Dinner
- `arhiva.json` – lista documentelor din arhivă, cu mărimea lor în KB: `ro` comunicatul de presă, `ext` comunicatul extins, `en` raportul lunar în engleză; o lună în locul mărimii înseamnă că documentul acelei luni o acoperă și pe aceasta
- `arhiva/AAAA/` – comunicatele de presă și rapoartele lunare, din mai 2011, în PDF
- `arhiva/forecast-dinner/` – prezentările cu rezultatele votului de la Forecast Dinner, în PDF
- `logo.png`, `motif.png` – identitatea vizuală CFA Society Romania

## Actualizarea lunară

După trimiterea comunicatului către presă se înlocuiește `data.json`, generat și verificat față de raportul lunar, apoi se adaugă documentele lunii în `arhiva/` și în `arhiva.json`. `teme.json` se schimbă numai când apare un sondaj nou despre riscuri, o ediție nouă a Outlook-ului sau o ediție nouă a Forecast Dinner.

© Asociația CFA România
