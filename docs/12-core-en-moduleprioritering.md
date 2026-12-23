# 12 — Core-onderdelen & moduleprioritering ("niet-nu"-lijst)

> Doel: vaststellen wat de **core** van IMS Nexus AI is, welke modules later komen, en wat eventueel een **tweede product** wordt. Dit document is het beslisinstrument naast de oorspronkelijke wensenlijst. Het sluit aan op de MVP-scope in [10](10-mvp-roadmap-validatie.md).

---

## 1. Wat is "core"?

**Core** = het kleinste geheel dat samen de kernbelofte waarmaakt:

> *"Eén keer registreren, telt voor alle normen — en je bent altijd audit-ready."*

Een onderdeel hoort bij de core als het **onmisbaar** is voor één van deze drie dingen:

1. **Bewijs vastleggen:** documenten en records (meldingen, inspecties, audits).
2. **Bewijs koppelen:** aan normen en eisen (ISO 9001/14001/45001, VCA).
3. **Opvolgen:** acties en CAPA tot ze gesloten en effectief zijn.

Alles wat daar niet direct aan bijdraagt is **uitbreiding**: waardevol, maar niet nodig om te bewijzen dat klanten betalen.

### De core-test (per onderdeel)

| # | Vraag | Ja = punt |
|---|---|---|
| 1 | Kan een klant zonder dit onderdeel **geen interne/externe audit** doorlopen in IMS Nexus? | ☐ |
| 2 | Vragen **≥ 3 design partners** er spontaan om (niet na suggestie)? | ☐ |
| 3 | Gebruiken klanten het **wekelijks** (niet jaarlijks)? | ☐ |
| 4 | Levert het **data** waar andere onderdelen of de AI op draaien? | ☐ |
| 5 | Is er **geen goede bestaande tool** die de klant hier gewoon blijft gebruiken? | ☐ |

**4–5 punten → core (MVP)** · **3 punten → fase 3** · **1–2 punten → later / integratie** · **0 punten of hoog risico → nooit / apart product**

De indeling hieronder is mijn inschatting. **Valideer die met de design partners** (zie §6) voordat je hem vastlegt in het PRD.

---

## 2. Drie lagen: zo blijf je uitbreidbaar zonder alles nu te bouwen

```mermaid
flowchart TB
  subgraph L3["Laag 3 — Kernstromen (wat de klant ziet en koopt)"]
    K1[Normen & documenten]
    K2[Melden & opvolgen]
    K3[Audits & inspecties]
    K4[AI-auditvoorbereiding]
  end
  subgraph L2["Laag 2 — Herbruikbare bouwstenen"]
    B1[Formulierbouwer]
    B2[Registers / records]
    B3[Workflow-statusmachine]
    B4[Koppeling aan eisen/clausules]
    B5[Termijnen & notificaties]
  end
  subgraph L1["Laag 1 — Fundament"]
    F1[Tenant / organisatie / sites]
    F2[Gebruikers, rollen, rechten]
    F3[Audit trail & security]
    F4[Datamodel: normen, eisen, bewijs, acties]
  end
  L3 --> L2 --> L1
```

**De kern van de aanpak:**
- **Laag 1 bouw je breed** vanaf dag 1. Achteraf verbouwen is duur.
- **Laag 2 bouw je generiek.** Daarmee worden veel latere "modules" configuratie in plaats van nieuwe code.
- **Laag 3 houd je smal**: 4 kernstromen.

Veel modules uit de wensenlijst zijn technisch **hetzelfde patroon**: *formulier + register + workflow + koppeling aan eisen*. LMRA, TRA/JSA, toolbox, observatie, inspectie en klacht zijn allemaal varianten daarvan. Zijn de bouwstenen goed, dan kost zo'n "module" dagen in plaats van maanden.

---

## 3. Alle modules ingedeeld

Legenda **type**:
- **F** = fundament
- **B** = bouwsteen
- **C** = configuratie op bouwstenen (goedkoop)
- **M** = eigen module (echte bouw)
- **I** = via integratie
- **P2** = kandidaat tweede product

| # | Module | Kolom | Type | Waarom hier | Trigger om naar voren te halen |
|---|---|---|---|---|---|
| 1 | Organisatiebeheer | **MVP** | F | Zonder organisatie geen tenant | — |
| 2 | Locaties / sites / projecten | **MVP** | F | Projecten als tijdelijke locatie zijn cruciaal voor bouw/installatie | — |
| 3 | Gebruikers (incl. veld-login zonder e-mail) | **MVP** | F | Veldadoptie staat of valt hiermee | — |
| 4 | Rollen & rechten (vaste rollen + scope) | **MVP** | F | Security en AVG (gezondheidsdata afschermen) | Uitgebreide ABAC: enterprise-klant |
| 5 | ISO-clausules / normkader | **MVP** | F + B | **Hart van het product**: één eis ↔ meerdere normen | — |
| 6 | Documentmanagement (versies, goedkeuring) | **MVP** | M | Grootste deel van het auditbewijs | — |
| 7 | Procedures | **MVP** | C | Is een documenttype, geen aparte module | — |
| 8 | Policies / beleid | **MVP** | C | Idem | — |
| 9 | Incidenten | **MVP** | C + M | Kernstroom melden; levert data voor KPI's en AI | — |
| 10 | Observaties | **MVP** | C | Zelfde flow als incident, lichter | — |
| 11 | Acties | **MVP** | B | Eén actiemodel voor alle bronnen | — |
| 12 | CAPA | **MVP** | M | Elke ISO-norm eist §10.2; vaak bron van major NC's | — |
| 13 | Audits (intern) | **MVP** | M | Kernbelofte audit-ready | — |
| 14 | Inspecties | **MVP** | C | Veldwerk, templates | — |
| 15 | LMRA | **MVP** | C | VCA-kern, hoge veldfrequentie → dagelijkse adoptie | — |
| 16 | Dashboard (3 vaste rol-dashboards) | **MVP** | M | Waarde zichtbaar voor QHSE en directie | Aanpasbare widgets: fase 4 |
| 17 | KPI's (basis: LTIFR, meldingen, doorlooptijd acties) | **MVP** | B | Deterministisch; nodig voor review en directie | Uitgebreide KPI-bibliotheek: fase 3–4 |
| 18 | Rapportages (PDF/Excel-export) | **MVP** | B | Auditrapport en export zijn verplicht | Rapportbouwer: nooit → Power BI |
| 19 | Notificaties (e-mail + digest) | **MVP** | B | Zonder herinneringen verlopen acties | Teams/push: fase 3 |
| 20 | Workflows (configureerbare vaste flows) | **MVP** | B | Statusmachine onder alles | Visuele designer: later |
| 21 | AI-assistent: gap-analyse + auditdossier + classificatie | **MVP** | M | Onderscheidend; versnelt onboarding en verkoop | — |
| 22 | Management review (§9.3) | **Fase 3** | C + AI | Sterke AI-use-case, maar 1–2× per jaar gebruikt | ≥ 3 klanten vragen erom vóór hun review |
| 23 | Risicoanalyses (register) | **Fase 3** | C | Eis van alle normen (§6.1), maar vaak al in Excel/RI&E | Klant zonder werkend register |
| 24 | TRA / JSA | **Fase 3** | C | Formulier + register; belangrijk in bouw | Design partners in bouw/infra eisen het |
| 25 | Toolboxen | **Fase 3** | C | VCA-eis; QR-aanwezigheid | VCA-klanten noemen het top-3 |
| 26 | Compliance-registers (wet- en regelgeving) | **Later** | C + I | Register is makkelijk, de **content** is duur → partner | Partnerschap met contentleverancier |
| 27 | Training (registratie certificaten/verloop) | **Later** | C / I | Eenvoudig register; LMS nooit zelf bouwen | Veel vragen over VCA-diploma's die verlopen |
| 28 | Competenties | **Later** | C | Functie-eisen ↔ certificaten; **géén AI-beoordeling** (AI Act) | Na training |
| 29 | Contractors | **Later → P2** | M | Eigen portaal, andere gebruikers (onderaannemers) | Zie §4 |
| 30 | Permits / PTW | **Later → P2 / I** | M | Specialistisch, veiligheidskritisch, offline-zwaar | Zie §4 |
| 31 | Assets (materieel, keuringen) | **Later / I** | C / I | Klant heeft vaak al een asset-/onderhoudssysteem | Koppeling met hun systeem |
| — | AI-agents (zelfstandig audits voorbereiden) | **Later** | M | Pas als basis-AI vertrouwd wordt | AI-acceptatiegraad > 70% |
| — | AI die medewerkers beoordeelt/scoort | **Nooit** | — | EU AI Act high-risk, OR, AVG | — |
| — | Eigen LMS / e-learning | **Nooit** | — | Integreren | — |
| — | Eigen BI-/rapportdesigner | **Nooit** | — | Power BI-koppeling | — |
| — | Native iOS/Android-apps | **Nooit (vóór fase 5)** | — | PWA volstaat; eventueel Capacitor-shell later | — |

### In één oogopslag

| **MVP (core)** | **Fase 3 (eerste uitbreiding)** | **Later** | **Nooit / apart product** |
|---|---|---|---|
| Organisatie, locaties/projecten, gebruikers, rollen | Management review | Compliance-registers (met contentpartner) | AI-beoordeling van medewerkers |
| Normkader (9001/14001/45001 + VCA) | Risicoregister | Training (registratie) | Eigen LMS |
| Documenten, procedures, policies | TRA / JSA | Competenties | Eigen BI-designer |
| Incidenten, observaties | Toolboxen | Assets / keuringen (integratie) | Native apps (vóór fase 5) |
| Acties, CAPA | Teams-notificaties, SharePoint lezen | Visuele workflowdesigner | Eigen LLM / fine-tuning |
| Audits, inspecties, LMRA | RAG-zoeken met citaten | AI-agents | **→ P2:** Contractors-portaal |
| Dashboards, basis-KPI's, export | Partner-omgeving voor adviseurs | API write + webhooks, Power BI | **→ P2:** Permits / PTW |
| Notificaties, vaste workflows | | SCIM, enterprise-opties | |
| AI: gap-analyse, auditdossier, classificatie, spraak | | | |

**Tel je mee:** van de 31 modules in de wensenlijst zitten er **21 in de core**. Dat lijkt veel, maar **10 daarvan zijn fundament of configuratie** (geen echte bouw) en **5 zijn herbruikbare bouwstenen** (acties, KPI's, rapportage, notificaties, workflow) die je één keer bouwt. Echte, zware modules in de MVP zijn er maar **6**: documentbeheer, incidenten, CAPA, audits, dashboard en AI.

---

## 4. Uitbreiden: breder product of tweede product?

Na de core zijn er twee groeirichtingen.

**A. Breder (zelfde product, zelfde koper):** meer normen en meer modules op dezelfde bouwstenen.
- Normen: ISO 50001, CO2-Prestatieladder, ISO 27001, NEN 7510, HKZ.
- Modules: risico, TRA, toolbox, training.
- Goedkoop dankzij laag 1 en 2. Verhoogt de ACV via tiers en add-ons.

**B. Tweede product (andere koper of ander gebruik, wel zelfde platform):** eigen naam, prijs en verkoopverhaal, maar hergebruik van fundament, bouwstenen en datamodel.

### Kandidaten voor een tweede product

| Kandidaat | Koper / gebruiker | Waarom apart | Marktkans | Bouwinspanning (op platform) | Risico | Oordeel |
|---|---|---|---|---|---|---|
| **Field Safety-app** (melden, LMRA, toolbox, inspecties) als losse, laagdrempelige app | Uitvoerders, kleine VCA-bedrijven (< 50 FTE) | Andere doelgroep, self-serve, freemium | Groot volume, lage prijs; **instap naar het IMS** | Laag (bestaat al in core) | Kannibalisatie als prijs niet goed afgebakend | ★★★★ — sterkste kandidaat, ook als acquisitiekanaal |
| **Contractor Management** (onderaannemers: VCA-status, documenten, toegang, beoordeling) | Opdrachtgevers (industrie, petrochemie, infra) | Andere gebruikers (externe partijen), netwerkeffect | Hoog bij industrie/enterprise | Midden–hoog (portaal, onboarding externen) | Concurrenten met netwerk bestaan; let op AVG | ★★★★ — sterk, vanaf fase 5 |
| **Partnerplatform voor ISO-adviseurs** | Adviesbureaus | Andere koper; multi-klantbeheer | Midden; vooral **kanaalwaarde** | Laag–midden | Weinig directe omzet | ★★★ — liever als onderdeel van het kanaal dan als los product |
| **Permit-to-Work** | Industrie, onderhoud, procesindustrie | Veiligheidskritisch, offline, eigen workflow | Midden, specialistisch | Hoog | Aansprakelijkheid, sterke specialisten | ★★ — later, eventueel via partner of overname |
| **ISO 27001 / NIS2-compliance** | CISO/IT | Andere koper en markt (Vanta, Drata) | Groot, maar druk | Midden (normkader past al) | Andere verkoopmotie | ★★ — alleen als upsell naar bestaande klanten |
| **ESG / CO2-Prestatieladder** | Directie, duurzaamheid | Andere koper, wetgeving in beweging | Midden in NL (tenders) | Midden | Regelgeving verandert (CSRD-uitstel) | ★★★ — CO2-Prestatieladder als norm (breder), geen apart ESG-product |

**Advies:**
- Plan **geen tweede product vóór ~€ 1 mln ARR** met het core-product.
- Bouw de architectuur wel zó dat een tweede product mogelijk is: zelfde platform, aparte licentie, eigen ingang en UI.
- Meest logische volgorde: **(1) Field Safety-app** als laagdrempelige instap, rond fase 4–5. Daarna **(2) Contractor Management** voor de industrie-/enterprisebeweging, rond fase 5–6.

---

## 5. Wat je nú moet regelen zodat uitbreiden later goedkoop is

| Beslissing nu | Waarom | Kosten nu |
|---|---|---|
| Normen als **data**, niet als code | Nieuwe norm = content-import | Klein |
| **Generiek recordmodel** (supertype + formulier + workflow) | Nieuwe meld-/registertypen = configuratie | Midden (eenmalig) |
| **Eén actiemodel** voor alle bronnen | Elke nieuwe module krijgt opvolging gratis | Klein |
| **Licentie/feature-flags per tenant** vanaf dag 1 | Tiers, add-ons en een tweede product zonder herbouw | Klein |
| **Modulegrenzen in de code** (modulaire monoliet) | Tweede product of los te knippen module mogelijk | Klein (discipline) |
| **Externe gebruikers** voorzien in het rechtenmodel (rol "extern", scope) | Contractors, auditors en adviseurs later zonder herbouw | Klein |
| **Events** (outbox) bij elke statuswijziging | Integraties, webhooks en AI-agents later | Klein |

---

## 6. Zo kom je samen met klanten achter de echte core

De indeling in §3 is een hypothese. Toets hem in fase 0–1 met deze drie oefeningen.

### 6.1 "Buy a feature" (per design partner, 30 min)

- Geef de QHSE-manager **€ 100 fictief budget** en een kaart per module (alle 31) met een "prijs" naar bouwinspanning: core-configuratie € 5, eigen module € 15–25.
- Vraag: *"Waar besteed je je budget aan als je dit jaar maar dít krijgt?"*
- Vraag daarna: *"Wat zou je nu al direct schrappen?"*
- **Uitkomst:** gewogen prioriteit per module over alle partners.

### 6.2 Audit-walkthrough (60 min)

- Loop met de klant de **laatste externe audit** door, clausule voor clausule.
- Noteer per clausule: welk bewijs werd gevraagd, waar stond het, en hoe lang duurde het om te vinden?
- **Uitkomst:** welke modules echt bewijs leveren. Dat is de harde test voor vraag 1 van de core-test.

### 6.3 "Week in het leven" (veld + kantoor)

- Laat een uitvoerder en een QHSE-manager één week bijhouden welke QHSE-handelingen ze doen, hoe vaak, en in welk systeem.
- **Uitkomst:** gebruiksfrequentie per module (vraag 3 van de core-test) en de echte concurrent per taak (Excel, WhatsApp, papier, bestaande app).

### Scoringstabel (invullen na de interviews)

| Module | Buy-a-feature (gem. €) | Audit-bewijs (aantal clausules) | Frequentie (dag/week/maand/jaar) | Spontaan genoemd (aantal partners) | Bestaande tool die blijft? | Core-test score (0–5) | Besluit |
|---|---|---|---|---|---|---|---|
| Documentmanagement | | | | | | | |
| Incidenten | | | | | | | |
| CAPA | | | | | | | |
| Audits | | | | | | | |
| LMRA | | | | | | | |
| Toolbox | | | | | | | |
| Management review | | | | | | | |
| … (alle 31) | | | | | | | |

**Beslisregel:** een module gaat alleen naar een eerdere kolom als de data dat ondersteunt. Een module zonder bewijs gaat naar "later", hoe graag we hem ook bouwen.
