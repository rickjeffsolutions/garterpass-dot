# GarterPass DOT — Compliance Guide

**Version:** 2.1 (updated July 2026 — finally rewrote the BiOp section, was embarrassing)
**Maintainer:** @rsolano-fierro
**Last reviewed by:** Dmitri (he had notes, see TODO below)

> TODO: Dmitri flagged that the Section 10 timeline table is wrong for multi-county projects. Need to fix before the Caltrans demo. TICKET: GP-441

---

## What even is this guide

If you found this doc because you're staring down an ESA consultation letter at 11pm and your project breaks ground in six weeks — hi, same energy. This is supposed to explain the three main ESA compliance mechanisms that GarterPass DOT helps you navigate, and how to use the software to generate documentation that actually satisfies the agencies reviewing your project.

This is not legal advice. Get a lawyer. Get a biologist. Preferably both. But when your biologist asks for "the Section 7 initiation package" and you don't know what that means, read this first.

---

## The Big Three ESA Mechanisms

### 1. Section 7 Consultation (Federal Nexus Projects)

Section 7 of the Endangered Species Act applies any time there's a **federal nexus** — meaning federal money, federal permits, or a federal agency is the lead. FHWA-funded projects almost always trigger this. So do projects needing a 404 permit from the Army Corps.

There are two tiers:

**Informal Consultation**
This is what you want. You submit a Biological Evaluation (BE) to your action agency (FHWA, USACE, whoever), they kick it to USFWS or NOAA Fisheries, and the agency issues a "not likely to adversely affect" (NLAA) determination with a concurrence letter. Typical timeline: 30–60 days if your BE is solid. If your BE is garbage, 6 months. We have seen both.

**Formal Consultation**
Happens when NLAA isn't on the table — i.e., your project *will* affect listed species. The agency issues a **Biological Opinion** (BiOp). A BiOp either says your project jeopardizes the species (bad, project probably dead or heavily modified) or it doesn't (good, you get an Incidental Take Statement). Formal consultation has a 135-day statutory clock, but "the clock doesn't start until the package is complete" is the oldest stall in the book.

GarterPass DOT generates the core inputs for the Biological Evaluation: habitat maps, take estimates by project segment, minimization measure tables, and the species account narrative. See [Generating Section 7 Documentation](#generating-section-7-documentation) below.

---

### 2. Section 10 — Incidental Take Permits and HCPs

Section 10 is for projects without a federal nexus. No FHWA money, no 404 permit, no federal action — but you're still going to kill some snakes. You need a **Habitat Conservation Plan (HCP)** and an **Incidental Take Permit (ITP)** from USFWS directly.

This process is substantially more involved than Section 7. Rough steps:

1. Pre-application meeting with USFWS (optional but do it, seriously)
2. Prepare the HCP — this is the big document. Covers: what species, what impacts, what minimization, what mitigation, what alternatives you considered and why you rejected them
3. Submit ITP application with HCP attached
4. NEPA compliance by USFWS (they have to do their own EA or EIS)
5. Public comment period — 30 days minimum
6. USFWS decision

End-to-end for a simple Low-Effect HCP: 12–18 months if you have your data together. We've seen it take 4 years. No comment.

**Timeline table (single-county projects):**

| Phase | Typical Duration |
|---|---|
| Pre-app to application submission | 3–9 months |
| USFWS completeness review | 30–60 days |
| NEPA + public comment | 60–180 days |
| USFWS internal review + decision | 90–180 days |

> TODO: Dmitri said this table doesn't hold for multi-county. Fix before GP-441 milestone. — R.S.

---

### 3. Biological Opinions (receiving end)

Sometimes you're not the one initiating consultation — you're the project proponent and the federal agency is doing Section 7 on your behalf, and you end up receiving a BiOp. What you do with it matters.

A BiOp has (potentially) three critical outputs:

**Jeopardy / No-Jeopardy Determination**
If it's jeopardy, the project stops or changes substantially. No way to automate around this. Call your attorney.

**Reasonable and Prudent Alternatives (RPAs)**
If USFWS finds jeopardy but provides RPAs, you can modify the project to comply with the RPAs and proceed. These are supposed to be feasible, but "feasible" is doing a lot of work in that sentence. GarterPass DOT can model alignment alternatives to help identify potential RPAs before formal consultation even starts — this is one of the more useful features honestly.

**Incidental Take Statement (ITS)**
The ITS inside a no-jeopardy BiOp is your legal coverage for take. Read it very carefully. It specifies:
- The amount or extent of take that's authorized (sometimes in numbers of individuals, sometimes in acres of habitat — USFWS can't seem to make up their mind which they prefer and it depends on the field office)
- Reasonable and Prudent Measures (RPMs) — mandatory conditions
- Terms and Conditions implementing the RPMs

If you exceed the ITS limits, you're back to unauthorized take, which is a problem. GarterPass DOT's monitoring module tracks take against ITS thresholds in real time during construction. See the monitoring docs.

---

## Species Coverage in GarterPass DOT

Current database covers:

- Giant garter snake (*Thamnophis gigas*) — California Central Valley, full coverage
- San Francisco garter snake (*Thamnophis sirtalis tetrataenia*) — San Mateo/Santa Cruz counties
- Narrowheaded garter snake (*Thamnophis rufipunctatus*) — Arizona, New Mexico
- Plains garter snake (*Thamnophis radix*) — midcontinent, partial coverage (BETA, don't use for formal consults yet)

> Note from March 14: we said narrowheaded coverage was production-ready. I am not sure that's true for Catron County NM specifically. If your project is in Catron County, please email me before you submit anything. — rodrigo@garterpass.io

We do not cover sea turtles, manatees, or Pacific salmon. I know, I know. Es lo que hay.

---

## Generating Section 7 Documentation

### Step 1: Project Setup

Create a new project in GarterPass DOT. You'll need:
- Project shapefile or KML (UTM or WGS84, doesn't matter, we reproject)
- Project type (linear transportation, bridge replacement, interchange, etc.)
- Anticipated ground disturbance footprint — *not* the ROW, the actual disturbance
- Start date and phasing information if applicable

If you have existing survey data (eBird, CDFW CNDDB, USFWS IPaC results), upload those too. The system will cross-reference against its own occurrence model but your survey data takes precedence if it's less than 3 years old. More than 5 years old and we flag it for review.

### Step 2: Species Screening

Run the screening module. This does two things:
1. Pulls all federally listed / candidate species with documented or modeled range overlap with your project area
2. Outputs a "may affect" matrix — basically a first cut at which species need full analysis vs. which you can screen out with a brief rationale

The screening output is not a BE. Do not send it to FHWA and call it a BE. This has happened. Don't.

### Step 3: Biological Evaluation Generation

For species that survive screening, run the BE module per species. You'll be prompted to:
- Confirm or modify habitat quality scores for each cover type in the project footprint
- Input any project design features (exclusion fencing, seasonal work windows, etc.) as minimization measures
- Select the appropriate species account template (we have USFWS-region-specific templates for R1, R2, R8)

Output is a Word document (.docx) with your project info pre-populated, a take estimate table, a minimization measure summary, and the species account. You'll need to add your survey results, figures, and the project description — we generate the analytical framework, not the whole document.

### Step 4: Review Before You Submit

Qué vergüenza when we've seen BE packages go out with placeholder text still in them. Do a find for "INSERT" and "[TBD]" before you submit anything. We try to catch these but we're not perfect.

---

## Generating Section 10 / HCP Support Documentation

The HCP module is newer and honestly still a bit rough in places (sorry, CR-2291 is still open). It generates:

- Covered species account with impact analysis table
- Alternatives analysis framework (you fill in the project-specific alternatives, we format the section and provide the regulatory standard language)
- Mitigation ratio calculator — pulls current USFWS mitigation ratios by species and field office where available, flags where ratios are "TBD" or where you'll need to negotiate
- Conservation measures library — searchable database of measures from approved HCPs, filterable by species and project type

The HCP module does **not** generate the NEPA document. That's USFWS's job anyway. It also doesn't generate the monitoring plan — that's in the roadmap for v3.0 but I haven't started it. No ETA.

---

## Monitoring and Reporting

During construction, use the GarterPass DOT mobile app (iOS / Android) to log:
- Individual snake observations (dead, alive, relocated)
- Exclusion fence condition checks
- Any "take events" — meaning construction activities that may have resulted in take

All observations sync to the project dashboard. The dashboard tracks cumulative take against your ITS thresholds and flags when you're within 20% of a limit. If you hit a threshold, the system generates a draft notification letter to the action agency. You still have to send it. We don't have API access to USFWS's email. Yet.

Reporting module generates:
- Monthly construction monitoring reports (format matches USFWS standard for most regions — Region 5 has their own format and we have not gotten to it, JIRA-8827)
- Post-construction summary for ITS closeout
- Annual report for ongoing ITP compliance (Section 10 projects)

---

## Common Mistakes We See

**Submitting IPaC results as a species list without analysis.** IPaC tells you what's in the area. It doesn't tell you whether your project affects them. Not the same thing.

**Confusing project footprint with APE.** The Area of Potential Effects matters for Section 106 (cultural resources). For ESA, you need the biological effects area, which may be larger (noise, hydrology, etc.) or sometimes smaller. Don't conflate them.

**Seasonal work windows that don't match actual breeding phenology.** This is a regional field office preference thing that drives me insane. The standard USFWS guidance says one thing. The local field office says something else. In the giant garter snake context, the "active season" work restriction is typically April 1–October 31, but the Sacramento FO has been requiring survey clearances before ANY ground disturbance regardless of season since about 2024. Check with your field office. Don't assume.

**Not initiating early enough.** Formal Section 7 has a 135-day clock. Informal consultation is supposed to be 60 days. In practice add 30-60% to those numbers. Plan accordingly.

---

## Getting Help

- **Technical issues with GarterPass DOT:** support@garterpass.io or open a ticket in the portal
- **Regulatory questions:** we can't give regulatory advice, but we have a list of ESA compliance consultants we've worked with across USFWS regions — email rodrigo@garterpass.io
- **Found a bug in the BE output:** please please please report it. GP-203 was caught by a user in Fresno and it would have been bad if it had made it into a real submittal. We owe her a beer.

---

*GarterPass DOT is a documentation tool, not a substitute for professional biological and legal judgment. The snakes are real. Take them seriously.*