# UC2 consolidation – proposal for GK and Bjørn (13 Dec 2026)

Prepared for the Teams meeting Bjørn proposed on 13 Dec ("consolidate the UC2 matrix, the division of responsibilities and the priorities"). This is a proposal only; the matrix file has not been edited.
Sources: [RL] UC2_matrix_review_log.md (9 Dec); [V07] v0.7 proposed changes; [NW] HERITWIN_UC2_needs_and_workplan.md; [SR] SharePoint register (v0.4 proposed leads); [BP] Data Silo Blueprint (4 Dec, draft); [DoA] DoA/GA notes; [PhD] PhD application 25 Nov; [SM] UC1–UC2 status map; [E] emails.
Q = question for GK where no source settles it.

## 1. Matrix gaps

### 1a. Activity leads and target dates (all empty today [RL])
| Activity | Proposed lead (support) | Target | Basis |
|---|---|---|---|
| A01 Register 2 Dec outcomes | – | Done | [V07] |
| A02 Existing scans: intake and check | TBC/Stig (NTNU/Gagan) | 28 Feb 2027 | TBC delivered 7 Dec; Blueprint phase "legacy intake" Dec 2026–Feb 2027 [BP] |
| A03 Data quality and new scanning (QC, georeferencing, spec) | NTNU/Gagan (TBC) | Requirements spec 31 Jan 2027 | v0.4 lead NTNU with TBC [SR]; D11 agreed 2 Dec; baseline phase Feb–Jun 2027 [BP] |
| A04 Historical documentation | NTNU/Gagan (TKANAL) | 31 Mar 2027 | INF-013/015/016 mapped [V07]; feeds Paper 1 (Nov 2026–Jun 2027) [PhD] |
| A05 Sensors and environmental data | Open data: NTNU/Gagan, 28 Feb 2027. Sensors: TKANAL | Sensors: Q | PhD excludes sensor design and installation [PhD]; no sensor decision (2 Nov minutes) [NW] |
| A06 Scenarios (inspection, flood) | TKANAL (NTNU facilitates) | 28 Feb 2027 | v0.4 NTNU with TKANAL [SR]; needs must be defined by the users [NW A]; co-creation workshop late Jan/early Feb 2027 [SM] |
| A07 Information requirements and semantic model | NTNU/Gagan | Requirements 30 Jun 2027; model Jun 2028 | v0.4 NTNU alone [SR]; RQ1a/RQ1b timeline [PhD] |
| A08 ECCCH interfaces | NTNU/Gagan (WP5 – INLECOM) | Nov 2027 (M15) | WP5 M4–15; MS2 M15 NTNU-led [DoA] |
| A09 Data ownership, security, storage | NTNU/Bjørn (TKANAL) | 31 Jan 2027 | D10/D13 must be settled before data goes to S3 [NW H]; [RL] |
| A10 Partner contributions | NTNU/Bjørn (Hafenstrom) | Next UC2 meeting (Jan 2027) | Nothing confirmed [RL] |
| A11 AI / FPGA | Parked – NTNU | Revisit Sep 2027 | AI work is RQ3, from Sep 2027 [PhD] |
| A12 Demonstrators and validation criteria | NTNU (UDC) | Nov 2027 (MS2) | v0.4 NTNU with UDC [SR]; MS2 [DoA] |

### 1b. Need owners (column cleared 2 Dec [NW I])
**Decision (GK, 13 Dec): Telemarkskanalen for all 14 needs.**
Why the column exists: it was in Bjørn's matrix template from v0.4 ("Need owner / contact") [SR]. It names who clarifies a need, takes part in its workshop, and accepts whether a solution meets it (validation, T3.2 Q25). One organisation is enough; no named person per need is required. Ingunn remains the contact for needs (26 Oct minutes) [NW C].
Proposal: fill "Telemarkskanalen" in every row. Keep the column (Bjørn asked for no structural changes, 3 Dec [V07]).

### 1c. Other open matrix text
- Need-009 and Need-011 decision text: ask Ingunn [RL].
- Need-013 and Need-014 are not linked to any activity [SR]. Proposal: link 013 to A05 and A06, 014 to A06.

## 2. Roles
| Partner | Proposed UC2 role | Basis |
|---|---|---|
| NTNU – Bjørn | UC2 lead (pilot leader); owns partner contributions and agreements; approves anything UC2 sends outside UC2 | NTNU is UC2 technical/academic lead [DoA]; Bjørn's 9–13 Dec emails |
| NTNU – Gagan | Technical lead and technical contact; keeps the matrix; requirements, data management, storage, semantic architecture | Agreed with Bjørn 10 Dec [E]; PhD scope [PhD] |
| Telemarkskanalen | Asset owner and need owner; owns existing scans; approves sharing and publication of its data; provides archive and operational information; users in workshops and validation; decides on sensors | D09 (existing scans TKANAL, 2 Dec); Ingunn contact [NW]; operator as main user [PhD] |
| Telemark fylkeskommune | Heritage authority: approves markers or sensors on protected structures; heritage input | INF-016 [V07]; PhD ethics section [PhD] |
| TBC | Scanning contractor: delivers and reprocesses scans with QC report and georeferencing to NTNU's spec; BIM | [TBC]; D11; rescan procurement must be tendered (30 Nov) |
| Hafenstrom | Pilot access and link to Norwegian pilot needs in WP6; consortium coordination (chairs GA/EB). No UC2 data or matrix shared outside UC2 without NTNU and TKANAL | DoA "Telemark Canal pilot access" [DoA]; Bjørn's 9 Dec concern about the matrix [SM] |
Q2: what Flemming/Hafenstrom should do in UC2 day to day (beyond access and coordination).
Q3: is Bjørn's role "pilot leader" as in the list for Miguel (10 Dec)?

## 3. Priorities
**Confirmed (GK, 13 Dec):** the High and Medium ratings agreed with TKANAL on 2 Dec stay exactly as decided [NW I]. Only the order of work for the next six months changes.
1. **008 3D baseline** – first; everything else builds on the QC'd, georeferenced baseline (D11).
2. **012 Lock walls** and **002 Condition over time** – geometric change detection on the baseline (RQ2); sensors only if TKANAL installs them.
3. **013 Water flow at Strengen** – NVE station 16.40 data is open; low effort (HydAPI key).
4. **001 Documentation access and 006 Heritage–history link** (Medium) – brought forward. **Approved by GK, 13 Dec.**

### What "moving 001 and 006 up" means in practice
- **Need-001 Documentation access:** staff can find historical and technical documentation (drawings, reports, archive records) for each structure.
- **Need-006 Heritage–history link:** each physical structure is linked to its history and heritage knowledge.
**Starts earlier (Dec 2026 – Mar 2027), Gagan's own work:**
- A04 Historical documentation, now instead of after the scan baseline: order the archive copies (Tb/0029, check Td/Te), read the 1950 construction history and Riksantikvaren's 82-page appendix, pull Askeladden records, ask TKANAL for inspection and maintenance records (INF-013 to 016) [V07]. Target 31 Mar 2027.
- A07 starts with 001/006 as the first worked cases: a first object register (VRF-LCK-C1…, VRF-DAM) linking each structure to its sources [BP], and the first information requirements for Paper 1. Jan–Jun 2027.
**Moves later as a result:** no High need is delayed. 008/012/002 work (A02, A03) runs in parallel, because it mostly waits on TBC, the QC report and costing. What gives way is Gagan's own time: the Strengen HydAPI download (013) to February, and 003, 004, 005, 009, 011, 014 after spring.

### Why 001 and 006 move up
1. **They can start now; the High scan needs cannot.** 008/012/002 wait for re-registration with a QC report, georeferencing, costing (D12) and a tendered rescan (procurement rule, 30 Nov) [NW H; RL]. The 001/006 sources are already mapped and open: National Archives series, the 1950 construction history, Riksantikvaren's 2017 protection decision and the Askeladden API (INF-013, 015, 016) [V07]. No budget or partner delivery is needed.
2. **They are the core of Paper 1 (RQ1a, Nov 2026–Jun 2027).** RQ1a turns operator activities and decisions into information requirements, including incomplete knowledge [PhD]. Documentation access (001) is where those requirements show up first.
3. **They are what makes the twin "knowledge-based".** RQ1b links heritage knowledge (CIDOC-CRM/HDTO) with BIM, GIS and monitoring [PhD]. 006 is exactly that link between the physical structure and its history.
4. **They help the High needs.** The operator's needs concern "existing documentation, hidden construction and structural movement" [PhD §1]. Historical drawings are the only evidence of hidden construction behind the lock walls (012) and of how the dam is built (011); TKANAL does not hold complete dam drawings [V07 INF-013]. INF-013 is already linked to 001, 006, 009 and 011.
5. **Low risk.** The sources are public or TKANAL's own, so there is no sensitive-data issue (D10/D13).
Later: 003 (needs dewatering windows), 004 (broad; after 013), 005, 009, 011, 014. 007 and 010 (visitor/paddler): outside the PhD scope [PhD]; TKANAL/3DI to decide if delivered in the pilot.

## 4. D10 – sharing rules
**The question:** what UC2 data and documents may leave the UC2 group (NTNU, TKANAL, county, TBC), to whom (other HERITWIN partners, UC1/DTSC, ECCCH, the public), and who approves.
**Why it matters now:** the UC2 matrix reached UC1 without agreement (Bjørn, 9 Dec) [SM]; the T3.2 form asks what may be shared via ECCCH; Zenodo publishing (Olga, 7 Oct) is open access.
**Options:**
- A. Case by case: nothing leaves UC2 without TKANAL's written approval. (Current NTNU proposal, from the TBC review; not agreed with TKANAL [RL].)
- B. Tiered rule (recommended): Open material (public sources, cleared derived products, metadata) may be shared freely; Internal material may go to HERITWIN partners under the Consortium Agreement's confidentiality, via Bjørn; Confidential (dam) stays in UC2 and needs TKANAL's written approval each time. Matches the DoA's tiered access and "semantic layer open to ECCCH" [DoA].
- C. Open by default, except dam data. Simplest, but would let the matrix and TKANAL records circulate.
**Basis for B:** CA says another party's unpublished results need prior written approval [GA]; DoA requires tiered access for UC2 [DoA].
**Decision (GK, 13 Dec): option B, tiered rule.** Next: confirm with TKANAL; update D10 in the matrix after approval.

## 5. D13 – dam data classification and storage
**The question:** which NTNU security class each existing dataset gets, and where the dam data is stored.
**Current proposal (GK, 9 Dec, not yet confirmed):** dam scans (INF-001) Confidential; locks, residence and Revit (INF-002–004) Internal. To be confirmed with TKANAL (owner) and Research Data @NTNU [V07].
**The storage problem:** S3 (Brage) is set up, but the diagram notes dam data needs "NICE-2 or encrypted storage until S3 is approved for it" [diagram 9 Dec]. Whether S3 is approved for Confidential data is not confirmed.
**Options:**
- A. Dam data Confidential, stored in a separate restricted bucket on S3, if Research Data @NTNU approves S3 for Confidential.
- B. Dam data Confidential, stored on NTNU storage approved for Confidential data (NICE-2 or encrypted) until S3 is approved.
- C. Everything Internal (the provisional rule of 24 Nov, D08). Simplest, but understates the dam's critical-infrastructure status (Stig and TKANAL, 18 Nov) [NW D].
**DECIDED (GK, 13 Dec 2026) – locked:** dam scans are Confidential and stored on S3, which is approved for Confidential data. Locks, residence and Revit stay Internal.

## 6. What UC2 shares with UC1
**Share (after Bjørn's OK):**
- Needs titles and agreed priorities (already agreed with TKANAL, not sensitive).
- The silo diagram and the method: needs → information requirements → data → solutions; competency questions [NW A].
- Public sources: Askeladden, Riksantikvaren, archive references, NVE/NGU/Kartverket data [V07].
- A joint test of the delivery-description fields on one non-sensitive UC2 delivery, as proposed on 2 Dec [Henric 2 Dec notes].
- Published papers and HERITWIN deliverables.

**Keep inside UC2:**
- The Excel matrix itself (working document; Bjørn's concern 9 Dec [SM]).
- Dam data and anything Confidential; raw scans; TKANAL's internal records.
- Budget, costing and procurement.
- Unpublished PhD drafts and plans.

**Terms:**
- Everything goes through Bjørn; NTNU and TKANAL named as source.
- No UC2 roles, data, compute or commitments in UC1 applications without NTNU's written agreement (UC2 was kept in the UC1 draft after two refusals [SM]).
- UC2 work for UC1 only where it links to Gagan's PhD (Bjørn, 4 Dec [SM]).
