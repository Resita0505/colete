# Registru Colete

Aplicație simplă pentru înregistrarea coletelor (expeditor, destinatar, greutate, preț), centralizare într-un registru și tipărire de etichete/avize de expediere. Datele sunt stocate în Supabase, aplicația e un singur fișier static (`index.html`), gata de publicat pe Vercel.

## Ce conține

- `index.html` — toată aplicația (formular + tabel centralizat + etichetă printabilă)
- Baza de date: proiect Supabase dedicat, `registru-colete`, tabela `colete`

## Cum o pui pe GitHub

1. Creează un repo nou pe [github.com/new](https://github.com/new), de ex. `registru-colete`.
2. În folderul acesta, rulează:
   ```bash
   git init
   git add .
   git commit -m "Prima versiune"
   git branch -M main
   git remote add origin https://github.com/NUMELE_TAU/registru-colete.git
   git push -u origin main
   ```

## Cum o publici pe Vercel

1. Intră pe [vercel.com/new](https://vercel.com/new) și alege repo-ul `registru-colete` de pe GitHub (dă-i "Import").
2. Vercel detectează automat că e un site static — nu trebuie setat niciun build command. Apasă **Deploy**.
3. Gata — vei primi un link de forma `registru-colete.vercel.app`, accesibil de pe orice telefon sau calculator.

De fiecare dată când faci `git push`, Vercel republică automat aplicația.

## Baza de date

Aplicația e conectată la un proiect Supabase dedicat, creat special pentru ea (`registru-colete`), cu tabela `colete` (expeditor, destinatar, greutate, preț, status, observații). Cheia folosită în `index.html` este cheia publică ("anon"), sigură de expus într-o aplicație client — accesul e controlat prin regulile Row Level Security din Supabase.

Dacă vrei protejat cu parolă pentru cine adaugă/vede colete, spune-mi și adaug autentificare.

## Funcționalități

- Înregistrare colet: expeditor, destinatar, greutate (kg), preț, observații
- Registru centralizat, cu căutare și filtrare după status (înregistrat / în tranzit / livrat)
- Total colete, kg și valoare, actualizate automat
- Tipărire etichetă/aviz de expediere pentru fiecare colet (buton "🖨 Etichetă")
- Schimbare status colet direct din tabel

## Autentificare & roluri

Aplicația are acum ecran de login. Fiecare agenție are cont propriu și vede **doar** coletele înregistrate de ea. Contul master vede **tot**, centralizat pe agenții.

Conturi create inițial:

| Utilizator | Parolă | Rol |
|---|---|---|
| `administrator` | `Resita0505` | Master — vede tot, centralizat |
| `dortmund` | `Dortmund` | Agenția Dortmund |
| `stuttgart` | `Stuttgart` | Agenția Stuttgart |

Recomandat: schimbă parolele din cont master după prima conectare (din butonul "👤 Utilizatori" poți crea alți useri; ștergerea/schimbarea parolei unui user existent se face din Supabase, spune-mi dacă vrei să adaug și asta direct în aplicație).

### Cum adaugi o agenție/utilizator nou

Loghează-te ca `administrator`, apasă **👤 Utilizatori** (sus, dreapta), completează rol / nume agenție / utilizator / parolă și apasă **Creează utilizator**. Contul e activ imediat, fără să mai vii la mine.
