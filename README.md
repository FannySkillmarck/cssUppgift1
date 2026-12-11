# cssUppgift1
Uppgift 1 i css kurs.
Sidan ska fungera på både mobil, tablet och desktop.

Tillgänlighetsåtgärder:

Sidan har lang="sv", korrekt rubrikordning (h1, h2, h3) och landmärken (header, nav, main, aside, footer).

Bilden har alt-text, och varje formulärfält har en kopplad <label>.

Textfärgerna har god kontrast (länkar och h3 har 5,8:1, brödtext 15:1, kraven är 4,5:1). Jag räknade ut kontrasten med ett skript.

Sidan har prefers-reduced-motion och använder relativa enheter, så text kan förstoras.

Fokusmarkering: den gula ramen syntes dåligt på vit bakgrund (1,8:1, kravet är 3:1). Den är nu marinblå på ljus bakgrund och gul i sidhuvud och sidfot.

Fältkanter: kanterna runt formulärfälten var för ljusa (1,5:1). De är nu mörkare (4,3:1).

Hoppa-länk: jag lade till en länk, "Hoppa till huvudinnehållet", som syns när man trycker Tab. Den hjälper tangentbordsanvändare förbi menyn.

Obligatoriska fält: namn och e-post är markerade med en stjärna, och texten ovanför formuläret förklarar vad den betyder.

Extern länk: skärmläsare får höra "öppnas i ny flik" för MDN-länken.

Landmärken: sektionerna och <aside> är kopplade till sina rubriker med aria-labelledby.

Klickytor: menylänkarna och checkboxen är större och lättare att träffa.

Autofyll: webbplatsfältet har autocomplete="url".

<img width="1301" height="1162" alt="image" src="https://github.com/user-attachments/assets/20b0639c-f7ed-4235-b00d-e6267a143d54" />
