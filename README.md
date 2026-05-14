# Rândul la vorbit

Aplicație simplă pentru gestionarea ordinii de vorbit într-un meeting.  
Utilizatorii pot adăuga participanți, pot schimba ordinea prin drag & drop și pot porni un timer pentru fiecare persoană.

## Cum se accesează

Proiectul este o pagină HTML statică.  
Pentru rulare, deschide fișierul `index.html` direct în browser.

Nu este necesară instalare sau configurare suplimentară.

## Funcționalități

- Adăugare participant individual
- Adăugare listă rapidă de participanți, câte un nume pe linie
- Schimbarea ordinii participanților prin drag & drop
- Timer configurabil per persoană: 1 min, 1:30, 2 min sau 3 min
- Start / Stop / Continuă pentru timer
- Marcarea unei persoane ca „A vorbit”
- Redeschiderea unei persoane marcate ca finalizată
- Ștergerea unui participant
- Resetarea statusului pentru ziua curentă
- Ștergerea completă a listei
- Salvarea listei în browser prin `localStorage`
- Suport pentru limba română și engleză

## Tehnologii folosite

- HTML
- Tailwind CSS
- JavaScript
- SortableJS
- LocalStorage pentru salvare locală

## Observații

Datele sunt salvate local în browserul utilizatorului.  
Nu există backend, bază de date sau autentificare.

**N-JOY!**
