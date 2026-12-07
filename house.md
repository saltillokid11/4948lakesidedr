# 4948 Lakeside Dr, Langley, WA 98260 — Property Master Dossier

This document is the official records repository, survey analysis, buried utilities locator, and permit ledger for **4948 Lakeside Dr, Langley, WA 98260** (Island County, Whidbey Island).

---

## 1. Quick Reference & Core Property Identifiers

| Attribute | Value / Details |
| :--- | :--- |
| **Site Address** | 4948 Lakeside Dr, Langley, WA 98260 |
| **County** | Island County (Whidbey Island) |
| **Jurisdiction** | **Unincorporated Island County** *(Planning, building permits, health, and road access are handled by Island County, not City of Langley)* |
| **Assessor Parcel Number (APN)** | `S7030-03-00036-2` *(also indexed as `S70300300036`)* |
| **Property ID (PID)** | `262183` |
| **Legal Description** | **All of Lot 36, Plat of Goss Lake Park Division No. 3**, as per plat recorded in Volume 9 of Plats, pages 78 and 79, records of Island County, Washington; **EXCEPT the West 270 feet thereof**, measured along the South line of said lot and measured parallel with the West line of said lot. |
| **Subdivision Plat** | Goss Lake Park - Division 3 (Recorded Jan 22, 1968, Auditor's File No. `205430`, Vol. 9, Pgs. 78-79) |
| **Recorded Boundary Surveys** | • AFN `95004806` (1995 Datum Pacific Survey creating the parcel boundary)<br>• AFN `4451364` (2018 TMI Land Surveying boundary survey of east line) |
| **Zoning** | **Rural Residential (RR)** (Island County Code Title 17) |
| **Zoning Section Map** | Section 465 ([Island_County_Zoning_Atlas_Section_465.pdf](file:///home/tanner/dev/ai_4948/documents/Island_County_Zoning_Atlas_Section_465.pdf)) |
| **Acreage** | **1.63 Acres** (Tax Assessor Legal) / **1.619 Acres** (~70,540 sq. ft. GIS calculated) |
| **Lot Dimensions** | Remainder Lot 36: ~147.51 ft road frontage / south line; East boundary: 558.66 ft; West boundary: 503.10 ft |
| **Year Built** | 2002 (Building permit issued Sept 2000, finaled June 2002) |
| **Structure** | 2-Story Single-Family Residence, 1,395 sq. ft., 3 Bed, 2 Bath |
| **Water Supply** | Goss Lake Park Community Club, Inc. (Group A Water System #28450) |
| **Sewer / Wastewater** | Private On-Site Sewage System (OSS) — 1,000 Gallon Tank + Gravity Gravelless Chamber Drainfield |
| **Power Utility** | Puget Sound Energy (PSE) — Underground electric service within recorded West 50-ft easement |
| **Telecom / Internet** | Whidbey Telephone Co (underground communications easement AFN `3386956` / `20043353`) / Ziply Fiber |
| **Gas / Heating** | Private On-Site Propane (LPG) tank + Heat Pump (Ductless mini-split system permitted 2025) |
| **Fire District** | South Whidbey Fire/EMS (District 3) |
| **School District** | South Whidbey School District #206 |
| **Coordinates (Center)** | `48.03306° N, 122.47961° W` |

---

## 2. Master Document & File Repository

All official county records, recorded deeds, easements, surveys, health permits, and septic inspection reports have been organized into the local repository:

* **[Frontage Garage & Driveway Feasibility Study](file:///home/tanner/dev/ai_4948/garage_and_driveway_feasibility.md)** — Comprehensive engineering, geotechnical, easement, and setback analysis evaluating construction of a garage and driveway near Lakeside Drive.

```
ai_4948/
├── garage_and_driveway_feasibility.md <- Comprehensive study on road-frontage garage/driveway
├── documents/
│   ├── Recorded_Documents/         <- Island County Auditor recorded deeds & easements
│   ├── Surveys_and_CCRs/           <- Recorded boundary surveys & subdivision CC&Rs
│   ├── Water_Septic/               <- Septic as-builts, health permits, and inspection reports
│   ├── 25_0262_PERMIT.pdf          <- Island County Mechanical Permit (Heat Pump)
│   ├── 25_0262_APP.pdf             <- Mechanical permit application
│   ├── 25_0262_HP_AFF_A.pdf        <- Heat pump energy code affidavit
│   ├── 25_0262_SPLAN.pdf           <- Heat pump mechanical site plan
│   ├── assessor_property_record.json <- Assessor GIS attribute export
│   ├── parcel_S7030_03_00036_2.geojson <- Exact parcel polygon GeoJSON
│   └── Goss_Lake_Park_Div_*.pdf    <- Recorded subdivision plat maps
└── maps/                           <- High-res survey scans, as-builts, LIDAR, and aerial imagery
```

### A. Recorded County Deeds & Easements (`documents/Recorded_Documents/`)
* **[Warranty Deed AFN 4570528 (2024)](file:///home/tanner/dev/ai_4948/documents/Recorded_Documents/WarrantyDeed_4570528_Rorex_to_Lancaster_2024.pdf)** — Official Statutory Warranty Deed conveying property from Robert Rorex Trust to Tatiana & Tanner Lancaster; contains **Exhibit "A" Title Exceptions** detailing all encumbrances.
* **[Deed of Trust AFN 4570529 (2024)](file:///home/tanner/dev/ai_4948/documents/Recorded_Documents/DeedOfTrust_4570529_Lancaster_Provident_2024.pdf)** — Deed of trust to Provident Funding Associates LP.
* **[Quit Claim Deed AFN 4478690 (2020)](file:///home/tanner/dev/ai_4948/documents/Recorded_Documents/QuitClaimDeed_4478690_Rorex_Trust_2020.pdf)** — Previous transfer to Rorex Living Trust.
* **[PSE Electric Easement AFN 20030451 / 3374009 (2001)](file:///home/tanner/dev/ai_4948/documents/Recorded_Documents/Easement_20030451_Rorex_PSE_2001.pdf)** — Perpetual underground electric distribution easement granted to Puget Sound Energy; covers the **West 50 feet** of the property. *(Re-recorded correction of AFN 20026967 / 3370514)*.
* **[PSE Electric Easement AFN 3370514 / 20026967 (2001)](file:///home/tanner/dev/ai_4948/documents/Recorded_Documents/Easement_3370514_Rorex_PSE_2001.pdf)** — Original 2001 PSE easement grant across the West 50 feet.
* **[Whidbey Telephone Easement AFN 3386956 / 20043353 (2001)](file:///home/tanner/dev/ai_4948/documents/Recorded_Documents/Easement_3386956_Rorex_WhidbeyTel_2001.pdf)** — Communications cable and equipment easement across Lot 36.
* **[Adjacent PSE Easements AFN 20026965, 20026966, 20030449, 20030450](file:///home/tanner/dev/ai_4948/documents/Recorded_Documents/)** — Mutual utility corridor easements granted by neighboring parcels (Morgan / Harshman).

### B. Recorded Surveys & Subdivision CC&Rs (`documents/Surveys_and_CCRs/`)
* **[1995 Datum Pacific Record of Survey — AFN 95004806](file:///home/tanner/dev/ai_4948/documents/Surveys_and_CCRs/Survey_1995_AFN95004806.pdf)** — Official survey that established the property boundaries by severing the West 270 feet of Lot 36; marks corner rebars, iron pipes, frontage curves, driveway entrance, and rock walls ([High-Res Image Preview](file:///home/tanner/dev/ai_4948/maps/survey_1995_page-1.png)).
* **[2018 TMI Land Surveying Survey — AFN 4451364](file:///home/tanner/dev/ai_4948/documents/Surveys_and_CCRs/Survey_2018_AFN4451364.pdf)** — Boundary survey of the eastern property line; accurately shows house footprint, deck, shed, mow line, and `LS 28414` rebar monuments ([High-Res Image Preview](file:///home/tanner/dev/ai_4948/maps/survey_2018_page-1.png)).
* **[Subdivision Plat Map Goss Lake Park Div 3 — AFN 205430](file:///home/tanner/dev/ai_4948/documents/Goss_Lake_Park_Div_3_Plat_Map_AF205430.pdf)** — Original recorded 1968 plat (Vol. 9, Pgs. 78-79) dedicating road rights-of-way and slope easements ([Dedication Notes](file:///home/tanner/dev/ai_4948/maps/dedication_correct.png), [Lot 36 Map](file:///home/tanner/dev/ai_4948/maps/lot36_correct.png)).
* **[Goss Lake Park Community Club CC&Rs / Bylaws (2002) — AFN 4022947](file:///home/tanner/dev/ai_4948/documents/Surveys_and_CCRs/CCRs_Amend_2002_AFN4022947.pdf)** — Recorded restrictive covenants, single-family zoning rules, 20-ft street setback, and exclusive rights to **Lot 44 community beach & boat launch**.
* **[Goss Lake Park Water Metering Amendment (2008) — AFN 4240951](file:///home/tanner/dev/ai_4948/documents/Surveys_and_CCRs/CCRs_Amend_AFN4240951.pdf)** — Water regulations, quarterly meter readings, connection restrictions under RCW 90.03.015.

### C. Septic As-Builts, Health Permits & Maintenance History (`documents/Water_Septic/`)
* **[Septic As-Built Drawing & Permit PT-094-01 (Clean 2-Page PDF)](file:///home/tanner/dev/ai_4948/documents/Water_Septic/Septic_Asbuilt_PT-094-01.pdf)** — The single most critical underground document for the property:
  * **[Page 1: Approved Health Permit & Specs](file:///home/tanner/dev/ai_4948/documents/Water_Septic/Septic_Asbuilt_PT-094-01_Page1.png)** — 4-Bedroom capacity, 600 GPD peak flow rate, 1,000-gal concrete tank, 504 sq. ft. gravelless chamber drainfield.
  * **[Page 2: Scale Measured Plot Plan](file:///home/tanner/dev/ai_4948/documents/Water_Septic/Septic_Asbuilt_PT-094-01_Page2.png)** — Scaled diagram showing exact positions of the tank, D-box, drainfield laterals, water service line, and 100% reserve area.
* **[2026 OSS Evaluation Inspection Report — IN2026-3633 (Aug 28, 2026)](file:///home/tanner/dev/ai_4948/documents/Water_Septic/Septic_Evaluation_Report_2026-08-28_IN2026-3633.pdf)** — Comprehensive inspection by JSM Dirt and Sanitation; 150-gallon hydraulic stress test passed with no ponding; effluent filter cleaned; system functioning normally.
* **[2026 Septic Pumping Report — PR2026-2971 (Sept 3, 2026)](file:///home/tanner/dev/ai_4948/documents/Water_Septic/Septic_Pumping_Report_2026-09-03_PR2026-2971.pdf)** — South Island Pumping pumped 1,000 gallons from 2-compartment tank; risers to grade; baffles good.
* **[2024 Time-of-Sale OSS Inspection Report — IN2024-0344 (Feb 8, 2024)](file:///home/tanner/dev/ai_4948/documents/Water_Septic/Septic_Evaluation_Report_2024-02-08_IN2024-0344.pdf)** — Full camera inspection of all 5 lateral lines dosed with 250 gallons total.
* **[2019 Septic Pumping Report — PR2019-2130 (Sept 5, 2019)](file:///home/tanner/dev/ai_4948/documents/Water_Septic/Septic_Pumping_Report_2019-09-05_PR2019-2130.pdf)** — Previous pumping record (South Island Pumping).
* **[Historical Soil Evaluations & Registrations](file:///home/tanner/dev/ai_4948/documents/Water_Septic/)**:
  * [Site Registration SR-01-043 (1980/2001)](file:///home/tanner/dev/ai_4948/documents/Water_Septic/Site_Registration_SR-01-043.pdf)
  * [Site Registration SR-99-083 (2001)](file:///home/tanner/dev/ai_4948/documents/Water_Septic/Site_Registration_SR-99-083.pdf)
  * [Site Registration SR-98-392 (1998/2001)](file:///home/tanner/dev/ai_4948/documents/Water_Septic/Site_Registration_SR-98-392.pdf)
  * [OSS Inspection IN2009-604 (2009)](file:///home/tanner/dev/ai_4948/documents/Water_Septic/OSS_Inspection_IN2009-604.pdf)

---

## 3. Easements & Encumbrances Affecting the Property

From recorded instruments filed with the **Island County Auditor** and **Exhibit "A" of Statutory Warranty Deed AFN 4570528**:

```
                       [NORTH / REAR BOUNDARY]
    ┌──────────────────────────────────────────────────────────────┐
    │                                                              │
    │  [PUGET SOUND ENERGY                                         │
    │   EASEMENT CORRIDOR]                                         │
    │  Auditor File #20030451                                      │
    │  "West 50 Feet More                                          │
    │   or Less"                                [HOUSE & DECK]     │
    │                                                 │            │
    │                                           [SEPTIC TANK]      │
    │                                                 │            │
    │                                             [D-BOX]          │
    │                                                 │            │
[WEST]                                           [DRAINFIELD]    [EAST]
    │                                          (5 laterals west)   │
    │                                                              │
    │                                                  ▲           │
    │                                             [DRIVEWAY &      │
    │                                            WATER SERVICE]    │
    │                                                              │
    │  [ROAD RIGHT-OF-WAY DEDICATION & DRAINAGE SLOPES]            │
    │  Lakeside Drive Frontage (Plat AF #205430)                   │
    └──────────────────────────────────────────────────────────────┘
                       [SOUTH / LAKESIDE DRIVE]
```

### 1. Puget Sound Energy (PSE) Underground Power Easement
* **Recording No.:** **AFN `20030451`** (Book 840, Page 961; re-record of `20026967` in Book 835, Page 1250).
* **Grantor:** Robert A. Rorex | **Grantee:** Puget Sound Energy, Inc.
* **Recording Date:** April 25, 2001
* **Specific Location on Lot:** **"AS CONSTRUCTED ON WEST 50 FEET MORE OR LESS OF THE PROPERTY"**.
* **Rights Granted:** Non-exclusive perpetual easement to construct, operate, maintain, repair, and replace underground electric transmission and distribution lines, conduits, cables, vaults, transformers, and appurtenances, plus the right to clear and trim trees and vegetation within this 50-foot corridor.

### 2. Whidbey Telephone Company Communications Easement
* **Recording No.:** **AFN `3386956`** / **Auditor File # `20043353`** (Book 857, Page 2976).
* **Grantor:** Robert A. Rorex | **Grantee:** Whidbey Telephone Company
* **Recording Date:** September 19, 2001
* **Specific Location on Lot:** As staked and mutually agreed upon by the parties; conveys rights for underground telephone and data cables, pedestals, and communication conduits.

### 3. Lakeside Drive Road Right-of-Way & Drainage Slope Easement
* **Recording No.:** Subdivision Plat Dedication **AFN `205430`** (Volume 9 of Plats, Pages 78-79).
* **Grantor:** Tall Firs, Inc. & Whidco Enterprises, Inc. | **Grantee:** Island County / The Public
* **Terms:**
  * Dedicates all road right-of-way fronting Lakeside Drive for public highway use.
  * Grants Island County the perpetual right to make all necessary slopes for cuts and fills on portions of the lot abutting the road during road grading/repaving.
  * Grants the right to drain road stormwater runoff over and across any natural drainage course on the parcel.

### 4. Goss Lake Beach & Boat Launch Access (Community Easement / Tract)
* **Recording No.:** Goss Lake Park Community Club Bylaws **AFN `4022947`** & Plat **AFN `205430`**.
* **Rights:** Division 3 Lot 36 owners hold deeded community membership and access rights to **Lot 44 of R.R. McGinnis Plat of Goss Lake** (the private community beach park, picnic grounds, and boat launch owned by the Goss Lake Park Community Club).

---

## 4. Buried Utilities & Infrastructure ("Where Things Are Buried")

Using the official [Septic As-Built PT-094-01](file:///home/tanner/dev/ai_4948/documents/Water_Septic/Septic_Asbuilt_PT-094-01_Page2.png), survey maps, and utility records:

### A. Septic System Layout (Gravity System — PT-094-01)
* **Septic Tank (1,000 Gallon Concrete, Williams Crane):**
  * **Location:** Directly off the **South-East corner of the house porch**.
  * **Depth/Access:** 2-compartment tank equipped with risers to finished grade for both inspection covers and effluent filter access.
* **Sewer Pipe (4-inch Tightline):**
  * Runs south-southwest from the septic tank outlet to the Distribution Box.
* **Distribution Box (D-Box — Polyurethane):**
  * **Pinpoint Triangulation:** Located **exactly 33 feet from the North-West corner of the front porch**.
* **Drainfield Laterals (Primary Absorption Area):**
  * Consists of **5 parallel trenches**, each **24 feet long by 3 feet wide** (total 120-168 linear feet of trench).
  * Equipped with gravelless infiltration chambers buried at an average trench depth of 20 to 24 inches.
  * Run **westward from the D-Box** across the clearing in the middle of the property.
  * **Observation / Inspection Ports:** Buried vertically at the western end of the laterals (located and verified during 2024 and 2026 inspections).
* **100% Reserve Drainfield Area:**
  * Located immediately adjacent (east) of the D-Box/trenches, with an additional primary reserve area to the south, plus a designated future reserve area for a potential secondary dwelling ~300 ft north of Lakeside Drive.
  > [!CAUTION]
  > **Septic Protection Zone:** Never drive vehicles, build outbuildings/decks, pave over, or plant deep-rooted trees over the area 33 ft south of the porch extending west across the 5 lateral lines and reserve area.

### B. Water Service Line (Group A Community System)
* **Source:** Goss Lake Park Community Club, Inc. water main in Lakeside Drive.
* **Route:** Service line enters the property from the **east side along the driveway** and runs underground towards the **north / rear side of the residence** where it enters the foundation main shutoff valve.
* **Meter:** Metered per GLPCC bylaws and RCW 90.03.015 (read quarterly).

### C. Electrical Service Line (Puget Sound Energy)
* **Route:** Underground power feed enters the property from the road along the **West 50-foot easement corridor** and runs to the PSE electric meter base on the house.

### D. Private Propane Gas Piping (LPG)
* Underground copper or coated steel gas piping runs from the on-site propane storage tank to the house foundation regulators. *(Private line — not marked by 811; locate with an acoustic or electromagnetic tracer before digging between tank and house).*

### E. Telecommunications / Internet
* Underground communication drop running from the Whidbey Telecom pedestal along the agreed service corridor to the home network interface.

---

## 5. Island County Permit Ledger (Open & Closed Permits)

Island County Planning and Community Development ([SmartGov Parcel Portal](https://co-island-wa.smartgovcommunity.com/Parcels/ParcelDetail/Index/e6d53149-1fcb-4a5e-ab68-d3b398419981)) maintains the following permit history for parcel `S7030-03-00036-2` (PID `262183`):

| Permit # | Permit Type / Description | Status | Submitted | Issued | Closed / Expires | Contractor / Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`25-0598`** | **Residential - SFR - Remodel**<br>Replacing exterior doors, replacing patio railing and steps | 🟡 **ISSUED / OPEN** | 03/21/2025 | 05/23/2025 | Expires: 05/23/2027 | Self / Owner-Builder *(Active permit — needs final inspection prior to May 2027)* |
| **`26-0959`** | **Residential - Roof Structural / Replacement**<br>SFR reroof only; no structural changes; tear-off shingles, replace 7 sheets 1/2" CDX, install Owens Corning Duration shingles | 🟢 **Closed** | 05/12/2026 | 05/21/2026 | Closed: 08/05/2026 | Valentine Roofing LLC (License: `VALENRL781RW`) |
| **`25-0262`** | **Residential - Mechanical**<br>Install 1 new ductless heat pump system on SFR | 🟢 **Closed** | 02/07/2025 | 02/11/2025 | Closed: 03/26/2026 | Island Ductless Heat Pumps (`ISLANDS892ND`) — [Permit Docs](file:///home/tanner/dev/ai_4948/documents/25_0262_PERMIT.pdf) |
| **`00-0637`** | **Residential - SFR - New Construction**<br>Original 2-story single family residence build (1,395 sq. ft., 3 bed, 2 bath) | 🟢 **Closed** | 06/14/2000 | 09/05/2000 | Closed: 06/20/2002 | Robert Rorex (Owner-Builder) |
| **`PT-094-01`** | **On-Site Septic Permit — New Construction**<br>Installation of 1,000-gal tank and gravelless chamber gravity drainfield | 🟢 **Closed** | 05/14/2002 | 05/14/2002 | Approved: 02/11/2002 | A.M. Mock (Installer) — [As-Built Drawing](file:///home/tanner/dev/ai_4948/documents/Water_Septic/Septic_Asbuilt_PT-094-01.pdf) |
| **`IN2026-3633`**| **OSS Routine Evaluation (RME)**<br>Full gravity system inspection, 150-gal hydraulic test, filter cleaned, no deficiencies | 🟢 **Closed** | 08/28/2026 | — | Closed: 08/28/2026 | JSM Dirt and Sanitation (Trevor Hein / James Maynard) — [Report PDF](file:///home/tanner/dev/ai_4948/documents/Water_Septic/Septic_Evaluation_Report_2026-08-28_IN2026-3633.pdf) |
| **`PR2026-2971`**| **OSS Pumping Report**<br>Pumped 1,000 gallons from 2-compartment tank | 🟢 **Closed** | 09/03/2026 | — | Closed: 09/03/2026 | South Island Pumping (Ryelan Quade / Bob Aley) — [Report PDF](file:///home/tanner/dev/ai_4948/documents/Water_Septic/Septic_Pumping_Report_2026-09-03_PR2026-2971.pdf) |
| **`IN2024-0344`**| **OSS Time-of-Sale Evaluation (RME)**<br>Camera inspection of all 5 laterals; dosed 250 gallons; filter cleaned; operational | 🟢 **Closed** | 02/08/2024 | — | Closed: 02/08/2024 | JSM Dirt and Sanitation — [Report PDF](file:///home/tanner/dev/ai_4948/documents/Water_Septic/Septic_Evaluation_Report_2024-02-08_IN2024-0344.pdf) |
| **`PR2019-2130`**| **OSS Pumping Report**<br>Tank pumped; baffles good | 🟢 **Closed** | 09/05/2019 | — | Closed: 09/05/2019 | South Island Pumping — [Report PDF](file:///home/tanner/dev/ai_4948/documents/Water_Septic/Septic_Pumping_Report_2019-09-05_PR2019-2130.pdf) |
| **`IN2009-604`** | **OSS System Evaluation**<br>Routine county sanitary inspection | 🟢 **Closed** | 04/29/2009 | 04/29/2009 | Closed: 04/29/2009 | Island County Public Health — [Report PDF](file:///home/tanner/dev/ai_4948/documents/Water_Septic/OSS_Inspection_IN2009-604.pdf) |
| **`SR-01-043`** | **OSS Soil Evaluation (Site Registration)**<br>Soil classification (Class III sandy loam/gravel) | 🟢 **Closed** | 01/01/1980 | — | Closed: 01/01/1980 | Island County Health — [PDF](file:///home/tanner/dev/ai_4948/documents/Water_Septic/Site_Registration_SR-01-043.pdf) |
| **`SR-99-083`** | **OSS Soil Evaluation (Site Registration)** | 🟢 **Closed** | 07/03/2001 | — | Closed: 07/03/2001 | Island County Health — [PDF](file:///home/tanner/dev/ai_4948/documents/Water_Septic/Site_Registration_SR-99-083.pdf) |
| **`SR-98-392`** | **OSS Soil Evaluation (Site Registration)** | 🟢 **Closed** | 07/02/2001 | — | Closed: 07/02/2001 | Island County Health — [PDF](file:///home/tanner/dev/ai_4948/documents/Water_Septic/Site_Registration_SR-98-392.pdf) |
| **`A22723`**    | **Public Works Access / Driveway Permit**<br>Driveway connection approach to Lakeside Dr | ⚪ **Historical** | 10/15/1998 | 11/13/1998 | Expired: 05/12/1999 | Robert Rorex |
| **`A-D98/AU-1302`** | **Legacy Access Review** | ⚪ **Pending** | 10/15/1998 | — | Superseded by A22723 | Historical Island County Public Works file |

---

## 6. Boundary Surveys & Property Corners

Two registered land surveys establish the boundary lines and physical monuments for this lot:

### A. 1995 Datum Pacific Boundary Survey (AFN `95004806`)
* **Surveyor:** L. Shayne Thatcher, PLS 28414 (Datum Pacific, Inc.)
* **Significance:** Created the modern parcel by carving out the West 270 feet from Lot 36.
* **Key Boundary Data:**
  * **South Line (Road Frontage):** 147.51 feet along Lakeside Drive.
  * **West Dividing Line:** Bearing `N 00°51'05" W`, distance **503.10 feet** (separating 4948 Lakeside Dr from the West 270' parcel). Marked by a 1/2" iron pipe at the south corner.
  * **East Boundary Line:** Bearing `S 03°09'09" E`, distance **558.66 feet** (separating Lot 36 from Section 6 NW 1/4 parcel).
  * **Road Curve:** Delta = 31°56'30", Radius = 262.06 ft, Arc Length = 146.10 ft; asphalt driveway entrance with rock retaining walls.

### B. 2018 TMI Land Surveying Survey (AFN `4451364`)
* **Surveyor:** Jerry Gene Morrison, PLS 48382 (TMI Land Surveying)
* **Significance:** Survey of the adjacent eastern acreage (Harrington parcel) along the shared boundary line (`S 03°09'09" E` / `N 03°09'09" W`).
* **Field Evidence Found:**
  * Located the two-story house, outdoor deck, detached shed, mow line, and 1' diameter concrete slab.
  * Found rebar with yellow plastic cap `LS 28414` at grade on the shared boundary line.

---

## 7. Subdivision CC&Rs, Community Club & Lake Privileges

### A. Goss Lake Park Community Club (GLPCC)
* **Membership:** Property ownership in Division 3 includes mandatory membership in the Goss Lake Park Community Club.
* **Lake Beach & Boat Launch:** Exclusive access to **Lot 44, R.R. McGinnis Plat of Goss Lake** (private community park and dock).
* **Lake Rules:** Preserves Goss Lake water quality; electric trolling motors, kayaks, canoes, and swimming allowed (no high-speed internal combustion watercraft).

### B. Recorded CC&Rs & Building Restrictions (AFN `4022947`, `4240951`)
* **Use:** Strictly limited to single-family residential dwellings.
* **Street Setback:** Minimum **20-foot building setback** from any road or street right-of-way margin.
* **Water Connection:** Limited to one active single-family connection per platted lot; connection of additional dwellings requires formal application to and approval from the GLPCC Board of Trustees.

---

## 8. Zoning & Building Guidelines (Island County Rural Residential)

* **Zoning Code:** [Island County Code Title 17 (ICC 17.03.070 — Rural Residential)](https://www.islandcountywa.gov/Planning)
* **Standard Setbacks:**
  * **Front Yard (Street):** Minimum 20 to 30 feet from the Lakeside Dr right-of-way margin.
  * **Side Yards:** Minimum 5 to 10 feet from side boundaries (greater for structures exceeding 15 ft in height).
  * **Rear Yard:** Minimum 10 to 20 feet from the northern property line.
* **Permit Exemptions:** Detached, single-story accessory tool sheds or playhouses **200 sq. ft. or less** without plumbing or electrical, provided they observe property line setbacks.
* **Permit Required:** Any addition, deck over 30 inches above ground level, structural alteration, building over 200 sq. ft., new heat pump/mechanical equipment, or septic repair.

---

## 9. Key Online Portals & County Contacts

| Department / Entity | Purpose | Contact / URL |
| :--- | :--- | :--- |
| **Island County SmartGov** | View all active and closed building/mechanical/OSS permits | [SmartGov Parcel S7030-03-00036-2](https://co-island-wa.smartgovcommunity.com/Parcels/ParcelDetail/Index/e6d53149-1fcb-4a5e-ab68-d3b398419981) |
| **Island County Auditor (EagleWeb)** | Search and download recorded deeds, surveys, easements, and plats | [Island County EagleWeb Portal](https://auditor.islandcountywa.gov/recorder/web/loginPOST.jsp) *(Log in as Public)* |
| **Island County Assessor** | Property appraisal, tax assessments, GIS boundary data | (360) 679-7303 / [Assessor Page](https://www.islandcountywa.gov/Assessor) |
| **OnlineRME Database** | View past septic pumping and sanitary inspection reports | [OnlineRME Portal](https://www.onlinerme.com/) *(Search Island County -> `S7030-03-00036-2`)* |
| **Island County Public Health (OSS)** | Septic as-built records, health permits, transfer inspections | (360) 679-7350 / `eh@islandcountywa.gov` |
| **Island County Planning Dept** | Zoning compliance, building permits, setbacks | (360) 679-7339 / [Planning Dept](https://www.islandcountywa.gov/Planning) |
| **Washington 811** | Underground utility locates (PSE power, phone, water to meter) | Call `811` or visit [Washington 811](https://www.washington811.com/) *(Request 48 hrs prior to digging)* |
| **Puget Sound Energy (PSE)** | Electric service and outages | 1-888-225-5773 / [PSE.com](https://www.pse.com/) |
| **South Island Pumping** | Septic tank pumping contractor of record | (360) 321-1820 |
| **JSM Dirt and Sanitation** | Certified septic evaluation and maintenance specialist | (360) 316-1062 |
| **Goss Lake Park Community Club** | Community water association & private boat launch | Langley, WA 98260 |

---

*Compiled from official Island County Auditor recordings, Island County Community Development & Public Health records, Washington State DOH, and registered land surveys.*
