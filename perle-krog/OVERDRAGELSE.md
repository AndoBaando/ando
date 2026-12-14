# Overdragelse: Perle-kroge til Uniq Perler

Dette dokument opsummerer hele forløbet om perle-krogene, så arbejdet kan fortsættes i et andet
værktøj (fx ChatGPT eller Gemini) eller af en anden person. Læs det sammen med `perle_krog.scad`
(selve modellen) og `README.md` (brugsvejledning og printindstillinger).

Seneste stand: december 2026. Alt ligger i repoet `AndoBaando/ando`, branch
`claude/perle-krog-3d-design`, mappen `perle-krog/`.

---

## 1. Formål og forudsætninger

Uniq Perler (perlebutik) skal bruge 3D-printede S-kroge til **perlebundter** (perlestrenge bundet
sammen med snore/løkker). Krogene skal kunne hænge to steder:

| Hvor | Mål | Bemærkning |
|---|---|---|
| **Perlestativet** (rullestativ med forkromet stang) | **Ø 22,2 mm** (målt med skydelære) | Stativet køres rundt; de gamle metalkroge **hoppede af ved små bump**. |
| **Perlevæggen** (rionet / armeringsnet fra Jem & Fix, 1,5 × 2,5 m) | **5 mm tråd**, typisk 150 × 150 mm masker (ikke bekræftet) | Tråden er ribbet. Krogen skal bare kunne hænge der, **uden** klik eller kraft. |

Butikkens nuværende metalkroge måler **12,4–12,6 mm** på tværs af hagen forneden (brugt som reference
for hagens åbning).

**Printer og materiale:** Prusa **MK4S** med 0,4 mm dyse og standard **satin-plade**. Sunlu **PLA**
og (siden) **PETG**. PrusaSlicer.

**Ønsker fra brugeren, i prioriteret rækkefølge:**

1. Må **ikke falde af** stativet, når det køres over bump (meget vigtigt).
2. Skal passe på **både** stativets stang og rionettet.
3. **Billig og hurtig** at printe.
4. **PLA- og PETG-krogene skal ligne hinanden**; eneste forskel er teksten "PLA" eller "PETG"
   præget i krogen.
5. Gerne **lille**.

---

## 2. Forløbet (hvad blev prøvet og hvorfor)

| Version | Design | Hvorfor ændret |
|---|---|---|
| v1 | Klassisk S-krog (IKEA-agtig). Top Ø 24 mm om stangen, lille hage forneden. **Hældnings-kompenseret**: en S-krog hænger skævt (~43°), så hagen bøjes ekstra rundt, så den står som en kop, når krogen hænger. PETG 5 × 6 mm profil; PLA forstærket til 8 × 7 mm + "PLA" præget. | Hagens åbning var kun ~8 mm. |
| v1.1 | Hagens åbning øget til **12–12,5 mm** (som metalkrogene): hage Ø 15 mm indv. | – |
| v1.2 | PETG fik **præcis samme form** som PLA (8 × 7 mm); kun teksten forskellig. | – |
| v2/v3 | **Ny form:** to ens ringe i et glat S. Åbningen ind i ringen (**20,5 mm**) er **smallere end stangen** (22,2 mm) → **klik-lås**. Bunden af ringen er lukket og åbningen vender til siden, så lodrette bump ikke kan få den af. Ringene sidder lodret over hinanden → krogen hænger **lige**. Ens ender → kan hænges begge veje. | Krogene hoppede af stativet; brugeren ville have samme store åbning i begge ender. |
| v3.1 | **Tråd-lomme** (6,5 mm bred, 6 mm dyb) øverst i hver ring til rionet-tråden. Ringen buler lidt ud over lommen for at bevare styrken. Stangen hviler bare hen over lommen. | Krogene skal også bruges på rionettet. |
| – | Afklaret: lommen kræver **ingen kraft** og er ikke en klik-lås. Kun stativets stang har klik. Tilbudt blødere klik (`snap_gap` 21) eller intet klik (~23); brugeren har ikke svaret. | Brugeren ville ikke bruge kraft på rionettet. |
| v3.2 | **0,28 mm lag** i stedet for 0,2 mm: ca. 15 % hurtigere, samme styrke (belastningen går langs perimetrene). | Hurtigere print. |
| v3.3 | **Lille** udgave: ringe Ø 24, gods 6 × 6 mm, ca. 2 kg. | Mindre krog ønsket. |
| v3.4 | **Mini** udgave: top som den lille, men bunden er en lille hage (Ø 13, ca. 9 mm åbning, hak til snorene). Skal hænges én vej. | Endnu mindre ønsket. |

Desuden vurderet: Pandahall "Heavy Duty S-hooks 201 Stainless Steel … Secured S-Hook Jeans Hanger"
(fundet med 90 × 32 × 2,8 mm, siden kunne ikke åbnes). Konklusion: passer på rionettet, men passer
**sandsynligvis ikke** på stangen (en ende skal være mindst ca. 23 mm indvendigt). Ikke bekræftet.

---

## 3. De tre nuværende modeller

Alle: printes **fladt**, ingen support. Klik-lås på stangen (åbning 20,5 mm), tråd-lomme til rionet,
teksten "PLA"/"PETG" præget 0,6 mm ned i den lukkede side af top-ringen.

| | **Stor** | **Lille** | **Mini** |
|---|---|---|---|
| Størrelse | 43 × 86 × 7 mm | 36 × 73 × 6 mm | 33 × 59 × 6 mm |
| Ringe | begge Ø 27 indv. | begge Ø 24 indv. | top Ø 24, hage Ø 13 indv. |
| Profil (gods × tykkelse) | 8 × 7 mm | 6 × 6 mm | 6 × 6 mm |
| Tråd-lomme | 6,5 × 6 mm | 6,5 × 5 mm | 6,5 × 5 mm (kun top) |
| Ens ender | ja | ja | nej (stor ring opad) |
| Hæng max (anbefalet) | ca. 4 kg | ca. 2 kg | ca. 2 kg |
| Vægt PLA / PETG | 8,0 / 8,2 g | 4,9 / 5,0 g | 4,0 / 4,1 g |
| Printtid 1 stk PLA / PETG | 14 / 15 min | 8 / 9 min | 7 / 8 min |
| Fuld plade | 16 stk, 3 t 35 / 3 t 55 | 23 stk, 3 t 5 / 3 t 20 | 25 stk, 3 t / 3 t 10 |

### Beregninger (ikke testet fysisk)

- **Bøjning:** Størst moment er F × ringens centerradius på ringens lukkede side. Stor ved 4 kg:
  ca. 11 MPa; lille ved 2 kg: ca. 9–10 MPa (inkl. faktor for krum bjælke). Brud (kortvarigt) stor:
  ca. 15 kg i PLA, 12–15 kg i PETG. Lav spænding er valgt pga. **krybning i PLA** ved konstant last.
- **Klik-lås:** Stangen skal skubbe åbningen 1,7 mm fra hinanden. Tøjning ca. 0,7–0,8 % (OK for PETG
  og PLA). Beregnet åbningskraft: stor ca. 34 N (PETG) / 54 N (PLA); lille ca. 24 / 38 N.
- **Rionet:** Tråden ligger i lommen; krogen skal løftes ca. 5–6 mm og flyttes til siden for at
  komme af.

---

## 4. Printindstillinger (gemt i 3MF-filerne)

| | PLA | PETG |
|---|---|---|
| Printer | Original Prusa MK4S 0.4 nozzle | samme |
| Print | 0.20mm SPEED @MK4S 0.4, men **lag 0,28 mm** | samme |
| Filament | Generic PLA @MK4S: 220 °C (230 °C første lag), bed 60 °C | Generic PETG @MK4S: 240 °C, bed 85 → 90 °C |
| Perimetre / top / bund | **5 / 4 / 4** (også sat på objektet) | samme |
| Infill | 15 % (ligegyldigt, krogen er næsten massiv) | samme |
| Plade | satin-plade, ingen lim | satin-plade, ingen lim (glat PEI kræver lim-stift) |

Målte hastighedsalternativer (fuld plade, stor krog): 0,6 mm dyse ca. 3 t; High-Flow 0,6 mm dyse ca.
2 t 20 min (PLA). Færre perimetre sparer kun 3–6 % og gør krogen 10–20 % svagere.

Pladerne er placeret med ca. 3 mm luft mellem krogene, alle drejet ens (gitter-placering).

---

## 5. Filer

| Fil | Indhold |
|---|---|
| `perle_krog.scad` | **Den parametriske model (OpenSCAD).** Vælg `variant` = `"PLA"`/`"PETG"` og `size` = `"stor"`/`"lille"`/`"mini"`. Alle mål er parametre øverst. |
| `perle_krog_[lille_/mini_]PLA.stl`, `..._PETG.stl` | Færdige modeller (1 krog, ligger fladt). |
| `print/*.3mf` | PrusaSlicer-projekter til MK4S med alle indstillinger: 1 stk og fuld plade for hver størrelse og materiale. |
| `renders/*.png` | Billeder: 3D-visninger, oversigt (print/hængende), størrelser, pladelayout. |
| `README.md` | Brugsvejledning, printindstillinger, test, justering. |

Gendan en STL fra kommandolinjen:

```
openscad -D 'variant="PETG"' -D 'size="lille"' -o perle_krog_lille_PETG.stl perle_krog.scad
```

Vigtige parametre: `rod_d` 22,2 · `ring_d` (27 / 24) · `snap_gap` 20,5 (for stram → 21, for løs
→ 20) · `wire_slot_w` 6,5 · `wire_slot_d` (6 / 5) · `wall`, `thick` · mini: `hook_d` 13,
`hook_tip_a` 210.

Bemærk: Hjælpescripts til at lave 3MF-filerne og placere krogene på pladen lå i en midlertidig mappe
og er ikke gemt. 3MF-filerne kan laves igen i PrusaSlicer: åbn STL'en, vælg indstillingerne ovenfor,
tryk + for kopier og A for at arrangere.

---

## 6. Status og åbne punkter

**Kontrolleret:** geometrien (klik-åbning 20,5 mm, tråd-lomme, lukket ringbund), at modellerne er
lukkede (watertight), og at alle 3MF-filer slicer i PrusaSlicer 2.7.2 med Prusas nyeste
MK4S-profiler, med alle kroge inden for pladen. (Den ældre PrusaSlicer kunne ikke læse MK4S'
start-G-code, så tiderne er beregnet med en forenklet start-G-code.)

**Ikke testet fysisk:**
- Hvor stramt klikket er på stangen (justér `snap_gap`).
- Belastningstest: 8 kg i et døgn på en test-krog (dobbelt last).
- At rionet-tråden ligger i lommen (tråden er ribbet; måske bredere lomme nødvendig).
- At 3MF-filerne åbner korrekt i brugerens egen PrusaSlicer-version.

**Åbne spørgsmål til brugeren:**
- Skal klikket på stangen være blødere (`snap_gap` 21) eller helt væk (~23)?
- Sidder rionettet op ad en væg? Krogen kræver ca. 22 mm fri plads bag tråden.
- Skal der laves filer til 0,6 mm eller High-Flow-dyse?

---

## 7. Klar-til-brug prompt til en anden AI

> Jeg har en parametrisk OpenSCAD-model af 3D-printede S-kroge til min perlebutik (vedhæftet:
> `perle_krog.scad`, `OVERDRAGELSE.md` og billeder fra `renders/`). Læs `OVERDRAGELSE.md` først:
> den beskriver krav, mål (stang Ø 22,2 mm, rionet-tråd 5 mm), de tre størrelser og printindstillinger
> til en Prusa MK4S. Behold klik-låsen (åbning 20,5 mm), tråd-lommen og at PLA- og PETG-krogene har
> samme form med teksten "PLA"/"PETG". Jeg vil gerne have hjælp til: [skriv hvad du vil ændre].
