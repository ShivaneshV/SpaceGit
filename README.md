<div align="center">

# 🛰️ SpaceGit

### `git diff` for the physical world

**An offline-first Android spatial handover ledger · on-device AI contract auditor · instant UPI settlement engine**

*Built for how India actually transacts.*

![Track](https://img.shields.io/badge/Track-FinTech%20%26%20Commerce-0ea5e9)
![Platform](https://img.shields.io/badge/Platform-Android-3ddc84)
![AI](https://img.shields.io/badge/AI-On--Device%20LiteRT--LM-a855f7)
![Offline](https://img.shields.io/badge/Mode-100%25%20Offline-22c55e)
![Payments](https://img.shields.io/badge/Settlement-UPI%20Intent%20%2B%20QR-f97316)

**[▶ Interactive Prototype & Pitch Deck](https://shivaneshv.github.io/SpaceGit/)** · Solo build by **SHIVANESH**

</div>

---

## 🧩 The Problem

Every month, millions of high-value handovers in India happen on trust and WhatsApp photos:

| Scenario | Typical money at stake | What goes wrong today |
|---|---|---|
| 🏠 Rented flats | 2–10 months' rent as deposit | "That crack was already there" — arbitrary deductions, months-long refund delays |
| 🚗 Self-drive cars / two-wheelers | ₹5k–₹25k security hold | Pre-existing scratches billed to the next renter |
| 📷 P2P camera & gear rentals | ₹2k–₹50k | No proof of condition at pickup |
| 🛠️ Contractors & interiors | Milestone payments | "Work completed?" is disputed; payment delayed |
| 📦 Packers & movers | Claim value of goods | No verifiable before/after |

**Root cause:** photos have no verifiable *when*, *where*, or *from-what-angle*, can be swapped from the gallery, and nobody objectively separates **normal wear** from **billable damage** against the **contract**.

## 💡 The Solution — `commit → diff → merge` for physical assets

```mermaid
flowchart LR
    A["📄 Setup<br/>Contract + Deposit + UPI ID"] --> B["📸 git commit v1.0<br/>AR scan · pose · Keystore signature"]
    B --> C["🔍 git diff v2.0<br/>Ghost overlay · OpenCV homography"]
    C -->|"Real change detected"| D["🧠 On-Device AI Audit<br/>Clause citation · ₹ range"]
    C -->|"No change"| E
    D --> E["✅ git merge<br/>Signed PDF · UPI Intent / QR"]
```

1. **Setup** — Create a handover (Rental / Vehicle / Contractor), deposit ₹, counterparty VPA. Attach a PDF agreement or pick one of 3 bundled Indian templates (Flat Lease, Self-Drive Rental, Interior BOQ). Clauses are chunked locally.
2. **`git commit v1.0`** — 15-second guided walk-through, 3–5 checkpoints. Each keyframe stores a 6-DoF ARCore pose `[tx,ty,tz,qx,qy,qz,qw]`, timestamp, and is **SHA-256 hashed + ECDSA-signed by a non-exportable hardware Keystore key** at shoot time. Offline TTS guides hands-free.
3. **`git diff v2.0`** — Months later, a **35% ghost overlay** of v1.0 plus pose-delta arrows (turn green on lock) guarantee the same viewpoint. OpenCV aligns, normalises lighting, and marks **🟥 `-` removed/damaged** and **🟩 `+` added/completed** regions.
4. **AI Contract Audit** — Only when a real diff exists, a quantized on-device model classifies each crop (`NORMAL_WEAR`, `BILLABLE_DAMAGE`, `MISSING_ITEM`, `COMPLETED_WORK`), **cites the matching clause**, and proposes a fair ₹ range from a local city repair-rate table. Both parties toggle/approve.
5. **`git merge`** — Re-verify all signatures (**Tamper-Free Verified** badge), export a **Physical Diff Receipt PDF** to WhatsApp, and settle via **`upi://pay` intent** with a scannable **QR fallback** and UTR log.

---

## 🏆 Round 1 Criteria Mapping

### 1️⃣ Innovation (25)
- **Developer metaphor → consumer trust primitive.** Version-control semantics (`commit/diff/merge`) applied to physical condition, a novel and instantly explainable model.
- **Pose-locked evidence.** ARCore 6-DoF pose + ghost overlay makes before/after shots *geometrically comparable*, not just "two photos".
- **Cryptographic provenance at capture time.** Hardware-backed ECDSA signatures make gallery swaps and retro-edits detectable.
- **Two-stage, event-triggered AI.** Cheap CPU vision runs continuously; heavy on-device LLM wakes **only on real change**, which is thermal-smart by design.
- **Contract-grounded judgement.** The AI cites *your* clause and Indian repair rates instead of producing a generic damage label.

### 2️⃣ Mobile Relevance (25)
Every module needs the phone and can't be done in a browser:

| Hardware / OS capability | Role in SpaceGit |
|---|---|
| CameraX (wide + telephoto) | Room/vehicle sweep + micro-scratch zoom |
| ARCore + IMU (VIO) | 6-DoF pose capture & viewpoint re-alignment; torch for dim garages |
| Qualcomm NPU / Adreno GPU via LiteRT-LM | Offline quantized multimodal audit (works in basements, airplane mode) |
| Android Hardware Keystore | Non-exportable `SHA256withECDSA` signing at shoot time |
| Offline TextToSpeech | Hands-free scanning guidance & spoken summaries |
| Native UPI Intent | `upi://pay` chooser to any installed UPI app |
| `PdfDocument` + Share sheet | Signed receipt straight to WhatsApp |

### 3️⃣ Feasibility (25)
- **Proven, shipping libraries only:** CameraX, ARCore `1.58`, OpenCV 4.x, LiteRT-LM `0.18`, Room, PDFBox-Android, ZXing.
- **Deterministic Stage-1 CV pipeline** (no training needed): 720p → ORB/AKAZE → Lowe 0.75 → RANSAC homography → LAB + CLAHE → `absdiff` → morphology → contours.
- **Ruthless scope:** no login, no backend, no Firebase, no 3D meshes, no fake payment webhooks.
- **Demo-proof:** "Load Demo Preset" runs the full pipeline in one tap; UPI QR fallback if a P2P VPA deep-link is restricted.
- **4-day solo roadmap** below, with manual DI (no Hilt) for velocity.

### 4️⃣ Real-World Impact (25)
- Protects **tenants, renters, and small contractors**, the parties with the least bargaining power in deposit disputes.
- **Privacy by default:** private home interiors never leave the phone.
- **Financial inclusion:** works offline, on mid-range Android, settles on UPI rails people already use.
- **Faster money movement:** dispute → evidence → agreed number → UPI in one session instead of weeks.

---

## 🏗️ Architecture

```mermaid
flowchart TB
    subgraph UI["Jetpack Compose (Material 3)"]
        H[HomeScreen] --> S[SetupContract] --> CC[CommitCapture v1.0] --> DS[DiffScan v2.0] --> AU[Audit] --> RS[ReceiptSettle]
    end
    subgraph Capture
        AR[ArCaptureEngine<br/>ARCore pose + torch]
        VG[VoiceGuide<br/>Offline TTS]
        CS[CryptoSigner<br/>Keystore ECDSA]
    end
    subgraph Vision["Stage-1 · CPU"]
        SD[SpatialDiffEngine<br/>ORB · RANSAC · CLAHE · contours]
    end
    subgraph AI["Stage-2 · NPU/GPU"]
        LA[LocalAuditEngine<br/>LiteRT-LM single-thread]
        CP[ContractParser<br/>PDFBox + clause retrieval]
        CF[CloudAuditFallback<br/>optional, off by default]
    end
    subgraph Settle
        PDF[DiffReceiptPdf]
        UPI[UpiIntentHelper<br/>upi://pay + ZXing QR]
    end
    DB[(Room DB<br/>handovers · spatial_commits · diff_audits)]
    CC --> AR & VG & CS
    DS --> SD
    SD -- "diff > threshold" --> LA
    AU --> LA & CP
    RS --> CS & PDF & UPI
    Capture & Vision & AI & Settle --> DB
```

### Thermal-smart two-stage pipeline

```mermaid
sequenceDiagram
    participant Cam as CameraX/ARCore
    participant CV as Stage-1 OpenCV (CPU)
    participant LLM as Stage-2 LiteRT-LM (NPU/GPU)
    participant User
    Cam->>CV: v2.0 frame @1280x720 + pose
    CV->>CV: Homography align · CLAHE · absdiff · contours
    alt No significant diff
        CV-->>User: ✅ No change, LLM stays asleep
    else Diff above threshold
        CV->>LLM: before/after crops + top-k clauses + repair-rate JSON
        LLM-->>User: Structured JSON audit (2–4 s, thinking off)
    end
```

### Structured audit output
```json
{
  "change_summary": "Missing AC remote on side table",
  "category": "MISSING_ITEM",
  "cited_clause": "Clause 4.2: Tenant is responsible for all listed fixtures and remotes.",
  "recommended_deduction_inr": 650,
  "cost_range_inr": "₹450 - ₹900",
  "reasoning": "Item present in Commit v1.0 is absent in Commit v2.0 and covered under inventory clause."
}
```

### Local data model (Room)
```mermaid
erDiagram
    HANDOVERS ||--o{ SPATIAL_COMMITS : has
    HANDOVERS ||--o{ DIFF_AUDITS : has
    HANDOVERS {
        long id PK
        string title
        string category
        long depositAmountInr
        string counterpartyUpi
        string contractText
        string status
        string utrReference
    }
    SPATIAL_COMMITS {
        long id PK
        long handoverId FK
        string version
        int checkpointIndex
        string imagePath
        string poseMatrixJson
        string sha256Hash
        string keystoreSignatureBase64
    }
    DIFF_AUDITS {
        long id PK
        long handoverId FK
        int checkpointIndex
        string bboxJson
        string category
        string citedClause
        long estimatedCostInr
        boolean approvedByUser
    }
```

## 🧰 Tech Stack
Kotlin 2.3+ · Jetpack Compose M3 · Navigation Compose · Coroutines/StateFlow · Room · CameraX · ARCore 1.58 · OpenCV 4.x · LiteRT-LM 0.18 (`minSdk 24`) · PDFBox-Android · Android `PdfDocument` · ZXing Core · Manual DI `AppContainer`.

**On-device AI hygiene:** model weights loaded from `filesDir` (never in APK), engine on a dedicated single-thread executor, `cancelProcess` before close, MTP on GPU, thinking disabled for 2–4 s JSON responses.

## 🔋 Telemetry Hygiene (HackTracker)
- ARCore `Session` & CameraX released immediately on leaving capture screens.
- CV at 1280×720; full-res JPEG only for evidence crops.
- LiteRT-LM lazy-loaded on Audit screen, released afterwards.
- Stage-2 runs **only on changed crops**, never per frame.

## 💼 Business Model
- **B2C Freemium:** 1 free handover/month; ₹49–₹99 per cryptographically verified ledger.
- **B2B SDK/API:** ₹10–₹25 per inspection at volume for rental platforms, self-drive fleets, packers & movers, co-living operators, and insurers.

## 🗓️ 4-Day Prototype Roadmap (Dec 16–20)
| Day | Deliverable |
|---|---|
| **Day 1** | Gradle setup, Room DB (3 entities), `CryptoSigner` (Keystore ECDSA), ARCore/CameraX Commit v1.0 capture + TTS |
| **Day 2** | `DiffScanScreen` ghost overlay + pose arrows, `SpatialDiffEngine` (ORB/RANSAC/CLAHE/contours), Red/Green slider |
| **Day 3** | `ContractParser` + 3 Indian templates, `LocalAuditEngine` (LiteRT-LM) JSON audit, Audit cards + approvals |
| **Day 4** | Signed PDF receipt, UPI intent + ZXing QR + UTR log, Demo Preset, telemetry tuning, pitch video |

## 📁 Repository
```
SpaceGit/
├── README.md              ← you are here
├── SUBMISSION_COPY.md     ← portal answers
└── docs/index.html        ← interactive pitch deck + 6-screen mobile prototype (GitHub Pages)
```

## 👤 Solo Builder
**SHIVANESH**: Android, on-device AI, computer vision, and product design. Competing solo in the FinTech & Commerce track.

## ⚖️ Compliance & Attribution
All source code is original. Open-source dependencies (ARCore SDK, OpenCV, LiteRT-LM, PDFBox-Android, ZXing, AndroidX) are used under their respective licenses and will be attributed in-app and in `NOTICE`. No third-party phone-maker logos, trademarks, or device renders are used.
