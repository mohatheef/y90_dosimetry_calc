# Open Y-90 Dosimetry Suite (`y90_dosimetry_calc`)

> ⚠️ **DISCLAIMER: FOR RESEARCH AND EDUCATIONAL PURPOSES ONLY**  
> *This software is an open-source educational and research toolkit. It is **NOT** a certified medical device and has not been cleared by the FDA, CE, or any regulatory agency for clinical use. It is **NOT** validated for primary clinical decision-making, diagnosis, or patient treatment. Radioembolization treatment planning must always be independently computed, verified, and administered using manufacturer-approved clinical methods and supervised by an authorized medical physicist, nuclear medicine physician, or interventional radiologist.*

An open-source calculation suite and interactive web workbench for **Yttrium-90 ($^{90}\text{Y}$) Selective Internal Radiation Therapy (SIRT) / Transarterial Radioembolization (TARE)**.

This project implements standardized mathematical methods for resin and glass microspheres based on published peer-reviewed medical physics literature and manufacturer package inserts.

---

## 🌟 Key Features

1. **Partition Multi-Compartment Model (Personalized Dosimetry)**:
   - Solves simultaneous 3-compartment linear dose equations for **Tumor Target**, **Normal Liver Parenchyma**, and **Lungs**.
   - Computes safe prescribed activity bounded by normal liver dose limit ($D_{\text{NL}} \le 40 - 70\text{ Gy}$) and lung limit ($D_{\text{lung}} \le 30\text{ Gy}$).
   - Accommodates Tumor-to-Normal uptake ratio ($\text{TNR}$) from SPECT/PET counts or direct input.

2. **MIRD Single-Compartment Model (Glass Microspheres)**:
   - Target mass-based planning implementing standard MIRD formulations (as used with TheraSpheres).
   - Accounts for nominal target dose, vial activity adjustment for residual delivery waste, and lung absorbed dose checks.

3. **BSA Model (Resin Microspheres)**:
   - Empirical activity planning based on Du Bois or Mosteller Body Surface Area and percent tumor involvement ($\% \text{TI}$) for SIR-Spheres.
   - Supports whole liver vs. lobar/segmental scaling.
   - Automated Lung Shunt Fraction ($\text{LSF}$) activity reduction tiers ($<10\%$, $10-15\%$, $15-20\%$, $>20\%$).

4. **Lung Shunt Fraction ($\text{LSF}$) Workup**:
   - 2D Planar conjugate view geometric mean method: $\sqrt{\text{Ant} \times \text{Post}}$.
   - 3D SPECT/CT total volume count summation.
   - Automated clinical contraindication threshold checking ($>20\%$).

5. **Local Deposition Model (LDM) Voxel Dosimetry**:
   - Voxel-level dose maps normalized to known administered activity.
   - Computes cumulative Dose-Volume Histograms (DVH) with key metrics ($D_{50}, D_{70}, D_{90}, V_{30}, V_{50}, V_{100}, V_{120}$).
   - Includes a 3D synthetic liver-tumor phantom generator for simulation and testing.

6. **Structured Report Generator**:
   - Formats dosimetric calculations into standardized clinical summaries in Markdown, JSON, and printable HTML/PDF formats.

---

## 📦 Dependencies & Architecture

* **Backend / Core Engine**: **Zero Python package dependencies**. Runs entirely on Python 3.10+ standard library (`math`, `dataclasses`, `http.server`, `json`, `urllib`).
* **Frontend UI**: Standalone single-page web application using modern HTML5, with **Tailwind CSS**, **Chart.js** (for real-time DVH curves), and **Lucide Icons** loaded via CDN (requires internet access for styling and chart rendering).

---

## 📐 Mathematical Formulations

### 1. Partition Multi-Compartment Model
$$\text{Tumor Involvement [\%]} = \frac{V_{\text{tumor}}}{V_{\text{tumor}} + V_{\text{normal}}} \times 100 = \frac{V_{\text{tumor}}}{V_{\text{target}}} \times 100$$

$$\text{TNR} = \frac{\text{TotalCounts}_{\text{tumor}} / M_{\text{tumor}}}{\text{TotalCounts}_{\text{normal}} / M_{\text{normal}}}$$

$$\text{Activity based on Normal Liver Limit } (D_{\text{NL}}): \quad A = \frac{D_{\text{NL}} \times [(\text{TNR} \times M_{\text{tumor}}) + M_{\text{normal}}]}{49.67 \times (1 - \text{LSF})}$$

$$\text{Activity based on Desired Tumor Dose } (D_T): \quad A = \frac{D_T \times [(\text{TNR} \times M_{\text{tumor}}) + M_{\text{normal}}]}{49.67 \times \text{TNR} \times (1 - \text{LSF})}$$

$$\text{Absorbed Dose to Tissue}: \quad D_{\text{tissue}} = \frac{49.67 \times A_{\text{tissue}}}{M_{\text{tissue}}}$$

---

### 2. MIRD Single-Compartment Model (Glass Microspheres)
$$M_{\text{target}} [\text{kg}] = \frac{V_{\text{target}} [\text{cc}] \times 1.05\text{ g/cm}^3}{1000}$$

$$A_{\text{calculated}} [\text{GBq}] = \frac{D_{\text{target}} [\text{Gy}] \times M_{\text{target}} [\text{kg}]}{50 \times (1 - \text{LSF})}$$

$$D_{\text{lung}} [\text{Gy}] = \frac{A_{\text{calculated}} \times \text{LSF} \times 50}{M_{\text{lung}} [\text{kg}]}$$

$$A_{\text{vial}} = \frac{A_{\text{calculated}}}{1 - (\text{Waste\%} / 100)}$$

---

### 3. BSA Model (Resin Microspheres)
$$\text{BSA} [\text{m}^2] = 0.20247 \times (\text{Height [m]})^{0.725} \times (\text{Weight [kg]})^{0.425} = 0.007184 \times (\text{Height [cm]})^{0.725} \times (\text{Weight [kg]})^{0.425}$$

$$A_{\text{target}} [\text{GBq}] = \left[\text{BSA} - 0.2 + \frac{V_{\text{tumor}}}{V_{\text{total liver}}}\right] \times \frac{V_{\text{target}}}{V_{\text{total liver}}}$$

**Resin Microsphere (SIR-Spheres) Lung Shunt Activity Adjustment:**
- $\text{LSF} < 10\%$: 0% reduction
- $10\% \le \text{LSF} < 15\%$: 20% activity reduction
- $15\% \le \text{LSF} \le 20\%$: 40% activity reduction
- $\text{LSF} > 20\%$: Contraindicated per resin product monograph *(Note: Glass microspheres use a lung absorbed dose limit $\le 30\text{ Gy}$ single-session / $\le 50\text{ Gy}$ cumulative rather than fixed LSF% tiers.)*

---

### 4. 2D Planar Geometric Mean Lung Shunt
$$G_{\text{lung}} = \sqrt{\text{Lung}_{\text{Ant}} \times \text{Lung}_{\text{Post}}}, \quad G_{\text{liver}} = \sqrt{\text{Liver}_{\text{Ant}} \times \text{Liver}_{\text{Post}}}$$

$$\text{LSF} [\%] = \frac{G_{\text{lung}}}{G_{\text{lung}} + G_{\text{liver}}} \times 100$$

---

---

## 🌐 Live Web Application (Permanent Zero-Server Hosting)

You can use the interactive dosimetry suite directly in your browser with **no installation required**:

👉 **[https://mohatheef.github.io/y90_dosimetry_calc/](https://mohatheef.github.io/y90_dosimetry_calc/)**

* **100% Free & Permanent**: Deployed via GitHub Pages from the `docs/` directory.
* **Privacy-First (Zero Data Transfer)**: All clinical dosimetry models (Partition, MIRD, BSA, LSF, and Voxel LDM) execute entirely inside your local browser via client-side JavaScript. No patient parameters or imaging metrics ever leave in machine.
* **Dual Engine Architecture**: Automatically connects to the local Python REST backend when running locally, or falls back to the client-side calculation engine when served statically.

---

## 🚀 Quickstart: Launching Locally with Python Backend

If you prefer to run the full Python standard library backend locally:

```bash
# Default (localhost:port)
python3 web_app/server.py

# Or specify custom host and port:
python3 web_app/server.py localhost port
```

Then open your browser to:
👉 **`http://localhost:8080`** (or your designated host and port)

---

## ☁️ Permanent Hosting Options

This project is architected for zero maintenance and permanent availability:

1. **GitHub Pages (Recommended & Pre-configured)**:
   - Pre-built in the `/docs` folder.
   - Simply enable in your GitHub repository:
     `Settings -> Pages -> Build and deployment -> Source: Deploy from a branch -> Branch: main /docs -> Save`.
   - Your live URL is automatically created at `https://<username>.github.io/<repo-name>/`.
2. **Cloud Containers (Render.com / Hugging Face Spaces / Railway)**:
   - Because `web_app/server.py` uses only Python standard library without external dependencies, it can be deployed on any free container service (e.g., Hugging Face Docker Space or Render Web Service) using `python3 web_app/server.py 0.0.0.0 $PORT`.

---

## 💻 Python SDK Usage

```python
from open_y90_dosimetry import (
    plan_partition_activity,
    plan_mird_activity,
    plan_bsa_activity,
    calculate_lung_shunt_planar
)

# 1. Partition Model Planning (Research / Verification)
res_pm = plan_partition_activity(
    tumor_volume_cc=250.0,
    target_volume_cc=1450.0,
    tnr=3.5,
    lung_shunt_pct=5.0,
    desired_tumor_dose_gy=140.0,
    normal_liver_dose_limit_gy=45.0
)
print(f"Recommended Activity: {res_pm.recommended_activity_gbq} GBq")
print(f"Tumor Dose: {res_pm.recommended_doses.tumor_dose_gy} Gy")
print(f"Normal Liver Dose: {res_pm.recommended_doses.normal_liver_dose_gy} Gy")
print(f"Lung Dose: {res_pm.recommended_doses.lung_dose_gy} Gy")

# 2. MIRD TheraSphere Planning
res_mird = plan_mird_activity(
    desired_dose_gy=120.0,
    target_volume_cc=1200.0,
    lung_shunt_pct=5.0,
    residual_waste_pct=3.0
)
print(f"MIRD Injected Activity: {res_mird.calculated_activity_gbq} GBq")
print(f"Vial Activity to Order: {res_mird.vial_activity_gbq} GBq")

# 3. BSA SIR-Spheres Planning
res_bsa = plan_bsa_activity(
    height_m=1.75,
    weight_kg=78.0,
    tumor_volume_cc=250.0,
    target_volume_cc=1500.0,
    lung_shunt_pct=6.5
)
print(f"BSA Prescribed Activity: {res_bsa.prescribed_activity_gbq} GBq")
```

---

## 🔬 Clinical Physics & Mathematical Validation

The radioembolization physics and mathematical models implemented in the **Open Y-90 Dosimetry Suite** adhere directly to standard MIRD (Medical Internal Radiation Dose) principles, international consensus guidelines (EANM / CIRSE), and manufacturer product monographs:

### 1. Partition Model (3-Compartment Simultaneous Dosimetry)
* **Mathematical Foundation:** Accurately solves the simultaneous linear dose equations relating prescribed activity to absorbed doses across Tumor ($D_t$), Normal Liver Parenchyma ($D_{nl}$), and Lungs ($D_{lung}$).
* **Key Physics Checks:**
  * Uses the standard $^{90}\text{Y}$ absorbed dose constant ($49.67\text{ Gy}\cdot\text{kg/GBq}$ physical exact; $50.0\text{ Gy}\cdot\text{kg/GBq}$ nominal).
  * Accurately factors Lung Shunt Fraction (LSF) removing activity upfront: $A_{\text{liver}} = A_0 \times (1 - \text{LSF})$.
  * Correctly weighs tumor-to-normal uptake ratios (TNR) against respective compartment masses ($M_t$ and $M_{nl}$).

### 2. MIRD Single-Compartment Model (Glass Microspheres / TheraSphere)
* **Mathematical Foundation:** Standard uniform volume dose planning:
  $$\text{Activity (GBq)} = \frac{D_{\text{target}} (\text{Gy}) \times M_{\text{target}} (\text{kg})}{50 \times (1 - \text{LSF})}$$
* **Key Physics Checks:**
  * Standard liver tissue density conversion applied ($1.05\text{ g/cm}^3$) to convert volume ($\text{cm}^3$) to mass ($\text{kg}$).
  * Delivery residual waste percentage correctly scales net injected activity to vial-order activity: $A_{\text{vial}} = A_{\text{calculated}} / (1 - \text{Waste\%})$.

### 3. BSA Model (Resin Microspheres / SIR-Spheres)
* **Mathematical Foundation:** Implements the Du Bois body surface area (meter-equivalent form; $0.20247 = 0.007184 \times 100^{0.725}$) and whole-liver tumor-involvement scaling:
  $$\text{BSA} = 0.20247 \times \text{Height (m)}^{0.725} \times \text{Weight (kg)}^{0.425}$$
  $$\text{Activity (GBq)} = \left( \text{BSA} - 0.2 + \frac{V_{\text{tumor}}}{V_{\text{total liver}}} \right) \times \left(\frac{V_{\text{target}}}{V_{\text{total liver}}}\right)$$
* **Key Physics Checks:**
  * Follows the published formula in the Sirtex Medical package insert.
  * Enforces multi-tier LSF dose reduction rules ($<10\%$: 0%, $10\text{--}15\%$: 20%, $15\text{--}20\%$: 40%, $>20\%$: Contraindicated).

### 4. Lung Shunt Fraction (LSF) Workup
* **Mathematical Foundation:** Dual-method calculation via planar geometric mean ($\sqrt{\text{Ant} \times \text{Post}}$) or volumetric 3D SPECT/CT counts:
  $$\text{LSF} = \frac{\text{Counts}_{\text{lungs}}}{\text{Counts}_{\text{lungs}} + \text{Counts}_{\text{liver}}}$$
* **Safety Thresholds:** Accurately screens against single-infusion lung absorbed dose limits ($\le 30\text{ Gy}$) and cumulative lifetime thresholds ($\le 50\text{ Gy}$).

---

## ⚠️ Model Simplifications, Scope & Limitations

- **Dose Constants (`49.67` vs `50.0 Gy·kg/GBq`):** Partition and Voxel LDM use the exact physical equilibrium constant (`49.67 Gy·kg/GBq`, or `49,670 Gy·g/GBq` when mass is in grams), whereas the MIRD module defaults to `50.0 Gy·kg/GBq` per the TheraSphere package insert (~0.7% difference). Both constants are selectable in the UI.
- **Reference Lung Mass (`1.0 kg`):** Defaults to the ICRP reference mass of `1.0 kg` (editable in Partition & MIRD). Actual patient lung mass varies (~0.6–1.2 kg), and guidelines recommend CT-derived lung mass when available.
- **Tissue Density (`1.05 g/cc`):** Defaults to `1.05 g/cc` (literature range `1.03–1.06 g/cc`) for both liver and tumor (editable in Partition & MIRD).
- **Tumor Dose Reference (`100 Gy`):** Demo report flags use `100 Gy` as an illustrative resin reference; required target doses vary by tumor histology and microsphere type (e.g., higher targets for glass microspheres in HCC).
- **Synthetic Voxel Demo:** The Voxel LDM & DVH Explorer runs on a synthetic 3D spherical phantom for demonstration and does not load patient DICOM or SPECT/CT images.
- **Validation Scope:** Unit tests verify formulas against published textbook and package-insert worked examples. This project has **not** been benchmarked against commercial treatment planning systems or clinical patient cohorts. Bug reports and pull requests are welcome via GitHub Issues.

---

## 🧪 Automated Testing & Validation

The calculation suite includes automated unit tests validating calculations against published worked examples from manufacturer monographs and peer-reviewed literature:

```bash
python3 -m unittest discover -s tests -v
```

**Validated test cases include:**
* **SIR-Spheres Monograph Worked Example**: Validates Du Bois BSA calculation (1.75 m, 70 kg $\to 1.848\text{ m}^2$), 25% tumor involvement, unscaled activity (1.90 GBq), and 20% shunt reduction tier.
* **TheraSpheres User Manual Worked Example**: Validates target mass (1.05 kg), 120 Gy target dose with 5% LSF ($2.653\text{ GBq}$), and lung dose calculation ($6.63\text{ Gy}$).
* **Gulec et al. (2006) Partition Model Example**: Validates simultaneous compartment activity ($1.78\text{ GBq}$), normal liver limit (40 Gy), tumor absorbed dose ($160\text{ Gy}$ with $\text{TNR} = 4.0$), and lung dose ($4.42\text{ Gy}$).
* **2D Planar Conjugate View & 3D SPECT Shunt Tests**: Validates geometric mean equations and safety tier assignments.
* **Local Deposition Model (LDM) & DVH Curve Tests**: Validates 3D voxel dose integration, percentile extractions ($D_{50}, D_{70}, D_{90}$), and volume thresholds ($V_{100}$).

---

## 📚 References & Scientific Literature

1. **Chiesa C, Maccauro M, Romito R, et al.** *Need, feasibility and convenience of dosimetric treatment planning in liver selective internal radiation therapy with $^{90}\text{Y}$ microspheres: the EANM guidelines.* Eur J Nucl Med Mol Imaging. 2021;48(11):3706-3730. doi:10.1007/s00259-021-05441-w.
2. **Garin E, Tselikas L, Guiu B, et al.** *Personalised versus standard dosimetry approach of selective internal radiation therapy in patients with locally advanced hepatocellular carcinoma (DOSISPHERE-01): a randomised, multicentre, open-label phase 2 trial.* Lancet Gastroenterol Hepatol. 2021;6(1):17-29. doi:10.1016/S2468-1253(20)30290-9.
3. **Salem R, Johnson GE, Kim E, et al.** *Yttrium-90 Radioembolization for the Treatment of Solitary, Unresectable HCC: The LEGACY Study.* Hepatology. 2021;74(5):2342-2352. doi:10.1002/hep.31819.
4. **Helmberger T, Golfieri R, Pech M, et al.** *Clinical Practice Guideline on Transarterial Radioembolisation (TARE) in Hepatic Malignancies.* Cardiovasc Intervent Radiol. 2021;44(7):1009-1022. doi:10.1007/s00270-021-02830-7.
5. **Kao YH, Tan AE, Burgmans MC, et al.** *Yttrium-90 radioembolization dosimetry: a review of the state-of-the-art and practical implementation.* Clin Transl Imaging. 2022;10:397-411. doi:10.1007/s40336-022-00497-6.
6. **Salem R, Thurston KG.** *Radioembolization with $^{90}\text{Yttrium}$ microspheres: a state-of-the-art review.* J Vasc Interv Radiol. 2006;17(8):1251-1278. doi:10.1097/01.rvi.0000232023.75372.40.
7. **Gulec SA, Mesoloras G, Dezarn WA, McNeillie P, Kennedy AS.** *Dosimetry for $^{90}\text{Y}$ microsphere therapy with visual and quantitative assessment of target tissue partitioning.* J Nucl Med. 2006;47(11):1858-1865.
8. **Ho S, Lau WY, Leung TW, et al.** *Partition model for estimating radiation doses from yttrium-90 microspheres in treating hepatic tumours.* Eur J Nucl Med. 1996;23(8):947-952. doi:10.1007/bf01084369.
9. **Sirtex Medical.** *SIR-Spheres (Yttrium-90 Microspheres) Product Monograph & Package Insert.* Sirtex Medical Limited.
10. **Boston Scientific.** *TheraSphere (Yttrium-90 Glass Microspheres) User Manual & Package Insert.* Boston Scientific Corporation.
11. **Du Bois D, Du Bois EF.** *A formula to estimate the approximate surface area if height and weight be known.* Arch Intern Med. 1916;17(6):863-871.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
