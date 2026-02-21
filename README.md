# Norske turnusregler

Dette repoet inneholder regelverk og arbeidsflyt for å vurdere og sette opp **turnus**, **arbeidsplan** og **vaktliste** etter norsk lov (AML, Arbeidstilsynet) for stat, kommune og privat sektor.

## Installasjon

Skillen kan installeres med [Skills CLI](https://skills.sh/) (krever Node.js):

```bash
npx skills add gauter/norske-turnusregler
```

For å installere globalt (til `~/.cursor/skills/`) og uten bekreftelse:

```bash
npx skills add gauter/norske-turnusregler -g -y
```

**Alternativ (uten Skills CLI):** Klon repoet og plasser det i Cursor sine skills-mapper, f.eks. `~/.cursor/skills/norske-turnusregler/` (globalt) eller `.cursor/skills/norske-turnusregler/` (prosjekt).

## Innhold

| Fil | Beskrivelse |
| ----- | ------------- |
| [SKILL.md](SKILL.md) | Hovedskill: trigger-scenarioer, kravssammendrag, workflow, Excel-tolkning, rapportmal og eksempler. |
| [reference.md](reference.md) | Lovreferanser og praksis: definisjoner, AML, Arbeidstilsynet, arbeidstid, deltid/heltid, åpne/lukke. |
| [sector-rules.md](sector-rules.md) | Sektorspesifikke regler og tariffavtaler (stat, kommune, privat, bransjer som skole, barnehage, omsorg, helse). |

`.cursor/rules/norske-turnusregler.mdc` aktiverer reglene i Cursor når bruker spør om turnus, vaktliste, arbeidsplan, skift, Excel-turnus, fordeling, deltid, stillingsprosent eller AML.

## Bruk

- **AI-agenter:** Les SKILL.md først; ved sektor/bransje les også sector-rules.md og reference.md. Utfør sjekkene selv (14 dagers varsel, innhold, fordeling, AML) og gi vurdering/fordelingsforslag i chat (markdown-tabell). Ved Excel: tolke .xlsx selv (f.eks. openpyxl/pandas), ikke skrive til fil med mindre bruker ber om det.
- **Utviklere/ledere:** Bruk dokumentene som referanse for krav til arbeidsplan, varsel, tillitsvalgt og tariffavtale.

## Krav i korthet

- **Innhold:** uker, dato, dager, klokkeslett start/slutt.
- **Varsel:** minst 14 dagers varsel før oppstart; plan drøftet med tillitsvalgte. Tariffavtale kan gi andre frister.
- **Fordeling:** forholdsmessig stillingsprosent over perioden; samme person skal ikke både åpne og lukke samme dag.
- **Unntak:** blant annet tilkallings-/ringevikarer (ikke krav på arbeidsplan som varsel), og tariffavtale/uforutsette hendelser ved endring.

Se [SKILL.md](SKILL.md) for full workflow og rapportmal.

## Lisens

[MIT](LICENSE)
