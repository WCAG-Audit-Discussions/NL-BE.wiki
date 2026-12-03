# PDF onderzoeken

**Dit is een opzet.** Eén testpunt is uitgewerkt: Documenttitel. De andere pagina's volgen.

Deze pagina's beschrijven per testpunt hoe je een pdf onderzoekt: wat je test, hoe, wanneer het goed is en wanneer je afkeurt. Bij elk testpunt staan de clausules van EN 301 549.

Elke pagina heeft een eigen issue voor reacties. Afspraken die daar ontstaan, verwerken we op de pagina.

## Welke norm
- Een pdf die je downloadt, valt onder **hoofdstuk 10** van EN 301 549, Non-web documents. Hoofdstuk 9 geldt alleen voor documenten die in een webpagina zijn ingebed en samen met die pagina worden getoond. Bron: EN 301 549 V3.2.1, clausule 10.0.
- Juridisch geldt nu **EN 301 549 V3.2.1** uit 2021. Die verwijst naar WCAG 2.1.
- **V4.1.1** is in september 2026 verschenen en verwijst naar WCAG 2.2, maar is nog niet aangewezen in het Publicatieblad van de EU. De clausulenummers in deze wiki zijn in beide versies gelijk. Twee titels veranderen: 10.2.4.2 heet in V4.1.1 "Non-web document titled" en 10.3.1.1 "Language of non-web document".
- PDF/UA is geen eis in EN 301 549. Het helpt wel bij het onderzoek: PAC test op PDF/UA.

## Testpunten
1. Is de pdf getagd? (volgt)
2. [Documenttitel](PDF-Documenttitel)
3. Taal (volgt)
4. Titel in de inhoud en koppen (volgt)
5. Juiste tags voor elk onderdeel (volgt)
6. Leesvolgorde (volgt)
7. Tabellen (volgt)
8. Afbeeldingen (volgt)
9. Links (volgt)
10. Contrast en kleur (volgt)
11. Bladwijzers en navigatie (volgt)
12. Overige metadata (volgt)
13. Zwartgelakte tekst (volgt)

Daarnaast volgt een checklist voor de voorvertoning schermlezer.

## Tools
| Tool | Wat het doet | Wat het mist |
|---|---|---|
| PAC 2024, gratis, voor Windows | Tabbladen PDF/UA en WCAG, structuurboom, voorvertoning schermlezer | Groene vinkjes bewijzen niets; alt-teksten en tags beoordeel je zelf |
| PAC 2026 | Ook tabbladen Kwaliteit en AI; de AI draait lokaal | Controleert niet of een alt-tekst klopt; de leesvolgorde controleer je zelf |
| Acrobat Pro, Toegankelijkheidscontrole | Startpunt | Test weinig punten; PreFlight test PDF/UA en PDF/A, geen WCAG |
| Controle in Word of PowerPoint | Controleert het brondocument | Zegt weinig over de pdf die eruit komt |
| Colour Contrast Analyser | Contrast meten met een pipet | |

## Open vragen
- **Bladwijzers:** EN 301 549 stelt geen eis, want 10.2.4.5 is Void. Zie Bladwijzers en navigatie (volgt).
- **Documenttitel:** volgens noot 1 bij 10.2.4.2 kan de bestandsnaam volstaan. Zie [Documenttitel](PDF-Documenttitel).
- **Reflow**, clausule 10.1.4.10, en **Tekstafstand**, clausule 10.1.4.12, gelden volgens de norm ook voor documenten. 10.1.4.12 geldt in V3.2.1 voor een document "that does not have a fixed size content layout area that is essential to the information being conveyed". Hoe toets je dat bij een pdf?
- **Welke pdf's horen in de steekproef?** Zie [#66](https://github.com/WCAG-Audit-Discussions/NL-BE/issues/66).

## Bron
De testpunten zijn een samenvatting van artikelen op [documenten-en-toegankelijkheid.nl](https://documenten-en-toegankelijkheid.nl/artikel-overzicht/), gelezen in december 2026. De indeling naar EN 301 549 is toegevoegd en is een voorstel.
