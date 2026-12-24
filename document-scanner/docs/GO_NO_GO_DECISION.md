# Document Scanner: Go / No-Go & Investment Decision

> **Context:** Pre-build concept for a standalone Android **Document Scanner** app. No code or UI has been built yet.

---

## 1. Go / No-Go Decision

**Verdict: Conditional NO-GO as a generic standalone PDF scanner — Conditional GO ONLY if differentiated around a specific workflow (e.g., 100% offline/no-login privacy + ID/Receipt/PDF-tools bundle) rather than wrapping Google's free ML Kit scanner UI alone.**

- **Why NO-GO as a basic scanner:**
  1. **Zero-Cost Built-In Giant (*Google Drive*):** Every Android phone already ships with Google Drive's built-in ad-free Document Scanner.
  2. **Free Ecosystem Heavyweight (*Adobe Scan*):** *Adobe Scan* (`10M+`) offers core scanning, shadow/finger cleanup, and OCR **for free without intrusive ads** (main complaint is just Adobe sign-in).
  3. **Commodity SDK Saturation:** Google's **ML Kit Document Scanner API** is free and built into Play Services, so hundreds of clone apps wrap the exact same scanning UI—resulting in brutal Play Store keyword competition against *CamScanner* (`100M+`) and *Adobe Scan*.

---

## 2. Pros & Cons

### Pros
- **Very cheap & fast to build:** `play-services-mlkit-document-scanner` provides edge detection, perspective crop, shadow cleanup, and PDF export at **`$0` API cost** and minimal APK bloat, without even requesting `CAMERA` permission.
- **On-device OCR available (`$0`):** ML Kit Text Recognition extracts text offline for searchable PDFs or copy-paste.
- **Clear anti-CamScanner / anti-Adobe niche:** Users hate *CamScanner*'s watermarks, heavy ads, and privacy worries, and dislike *Adobe Scan*'s forced account login.

### Cons
- **Extreme commoditization:** Hard to rank organically or persuade users to pay when *Google Drive*, *Microsoft Lens*, and *Adobe Scan* are free.
- **Low standalone differentiation:** Wrapping ML Kit Document Scanner alone offers zero moat—any developer can build it in a weekend.

---

## 3. Competitor Research Summary

| Competitor | Observed Scale | Model | Strengths & Complaints |
| --- | --- | --- | --- |
| **CamScanner** | `100M+` | Heavy Freemium + Ads | Sharp filters & rich PDF/Word tools, **but** widely criticized for aggressive ads, subscription pop-ups, watermarks, and privacy concerns |
| **Adobe Scan** | `10M+`–`50M+` | Free core + Acrobat Pro upsell | Clean scans, shadow/finger removal, free OCR, no intrusive ads—**complaint:** forces Adobe account sign-in & cloud ties |
| **Google Drive / ML Kit Scanner** | Pre-installed on Android | 100% Free | Zero-install ad-free scanning built into Android |

---

## 4. Investment Decision (Should You Put Time & Money Into It?)

**Short Answer: Do NOT invest time building a standalone basic Document Scanner from scratch.**

- **If you want to enter this space:** Either embed Google's free ML Kit Document Scanner inside an existing productivity/PDF/expense workflow, OR build a razor-sharp **No-Login, Offline-First ID/Receipt/Document Vault + Scanner** (combining scanning + offline OCR + PDF merge/compress/password-lock + zero watermarks) so users have a genuine reason to install over *Google Drive* and *Adobe Scan*.
