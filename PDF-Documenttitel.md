# Documenttitel

Onderdeel van [PDF onderzoeken](PDF-onderzoeken).

## EN 301 549
| EN 301 549 V3.2.1 | Titel | WCAG 2.1 |
|---|---|---|
| 10.2.4.2 | Document titled | 2.4.2 |

De indeling naar clausules is een voorstel. Reageer in het issue als je een andere indeling ziet.

## Wat test je
- Staat er een titel in de metadata, bij de eigenschappen van het document?
- Beschrijft die titel het onderwerp of doel?
- Toont de reader die titel in de titelbalk?

## Hoe test je het
- Acrobat: Bestand > Eigenschappen, tabblad Beschrijving voor de titel; tabblad "Weergave bij openen" > Tonen: "Documenttitel".
- PAC: op het tabblad PDF/UA geen fout bij "Titel in XMP-metadata", en op het tabblad WCAG groen bij "2.4.2 Paginatitel".

## Wanneer is het goed
- Een beschrijvende, specifieke titel die in de titelbalk staat.

## Wanneer keur je af
- Geen titel, zodat de bestandsnaam verschijnt.
- "Microsoft Word" of ".docx" in de titel.
- Een te algemene titel, zoals "Raadsinformatie".
- Een titel uit een vorig project.

## Let op
- EN 301 549 zegt in noot 1 bij 10.2.4.2 dat de naam van een document een voldoende titel is als die het onderwerp of doel beschrijft. De bronartikelen vragen een titel in de metadata die in de titelbalk staat. Is een beschrijvende bestandsnaam zonder titel in de metadata een afkeur? Dat is een vraag voor de discussie.

## Bronnen
- [De documenttitel in een pdf](https://documenten-en-toegankelijkheid.nl/pdf-documenttitel/)
- [Pdf's testen met Voorvertoning schermlezer](https://documenten-en-toegankelijkheid.nl/pdf-screenreader-preview/)
- [5 InDesign-tips voor een toegankelijke pdf](https://documenten-en-toegankelijkheid.nl/5-indesign-tips-toegankelijke-pdf/)

## Discussie
- Reageer op deze pagina in issue [#93](https://github.com/WCAG-Audit-Discussions/NL-BE/issues/93).
- Eerdere issues over dit onderwerp:
- [#71](https://github.com/WCAG-Audit-Discussions/NL-BE/issues/71)
