# Portal participanți (puncte) – instrucțiuni

Adresa portalului: `https://SITE/#/echipa`
(pagina publică cu echipa centrului a fost mutată la `#/oameni`; în meniu rămâne „Echipa”.)

## 1. Activează autentificarea Google (o singură dată)
Firebase Console → Authentication → Sign-in method → Google → Enable → Save.
Apoi Authentication → Settings → Authorized domains: adaugă domeniul site-ului
(ex. `bespalicoa-code.github.io`).

## 2. Pune regulile Firestore
Deschide `firestore.rules.participanti.txt`, copiază blocurile în `firestore.rules`
(în interiorul `match /databases/{database}/documents { ... }`), apoi Publish.
Fără acest pas portalul NU funcționează și datele nu sunt protejate.

## 3. Adaugă participanți (manual, doar din Firebase)
Firestore Database → colecția `participants` (creeaz-o la primul participant) → Add document:
- Document ID: adresa Gmail cu litere mici, ex. `nume.prenume@gmail.com`
- `name` (string): Nume Prenume
- `email` (string): aceeași adresă, litere mici
- `active` (boolean): true

Pentru a opri accesul cuiva: `active` = false (sau ștergi documentul).

## 4. Din panoul de administrare
- Acțiuni cu puncte: creezi lista (ex. „Voluntariat – 10 p”).
- Participanți și puncte: „Acordă puncte” (poți alege mai mulți participanți odată),
  „Istoric” (poți anula puncte acordate greșit).

Participantul vede doar totalul și istoricul lui.
