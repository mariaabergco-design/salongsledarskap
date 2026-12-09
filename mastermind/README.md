# Mastermind

Programsidan för Mastermind-gruppen: Mastermind, Rådgivningstimme,
Gruppcoaching och Boot Camp. En fristående html-sida, `index.html`.

Mappen publiceras av ett eget Vercel-projekt med `mastermind` som rotmapp.
Varje push till `main` som rör mappen publicerar en ny version. Mappen ingår
inte i sajtbygget för salongsledarskap.se och inte i Salongskalkylen.

## Ny termin

Byt datum och teman i tabellerna i `index.html`. Sidan markerar själv nästa
tillfälle, gråar ut passerade datum och bygger kalenderfilerna från tabellerna,
så inget annat behöver ändras på sidan.

Kör sedan `python3 scripts/bygg-mastermind-kalender.py`. Det bygger om
kalenderfilerna i `kalender/`, som deltagarna prenumererar på via knapparna
"Lägg i kalendern" (Google Kalender, iPhone och Outlook). När filerna är
pushade uppdateras datumen i deltagarnas kalendrar av sig själva, oftast inom
några timmar.

## Kalenderväljaren

Under "Lägg in datumen i din kalender" kryssar deltagaren i vilka delar hon vill
ha (Mastermind, Gruppcoaching, Rådgivningstimme, Boot Camp, Gruppcoaching Advanced, Save the date Boot Camp i oktober).
Skriptet bygger en färdig fil per kombination i `kalender/val/`, där filnamnet är
bokstäverna för de valda delarna (m, g, r, b, a, o), till exempel `mgr.ics`.
