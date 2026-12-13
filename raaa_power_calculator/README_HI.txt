RAAA POWER CALCULATOR — PATCHED UNIVERSAL BUILD

CHANGES IN THIS REVISION
- Removed fixed 30 MW branding; the app is not restricted to a 30 MW unit.
- Added a heat-rate display selector (kcal/kWh, Btu/kWh, or both); main operating-entry units remain metric.
- Dashboard results refresh live while inputs are typed and after saved data is restored.
- Boiler indirect-efficiency estimate now derives dry flue-gas mass from as-received fuel ultimate/proximate analysis and dry flue-gas O2.
- Added fuel blend name and clearly separated advanced estimated allowances.
- Added offline IAPWS-IF97 enthalpy lookup for Region 1 and Region 2 plus saturation quality calculations within the supported Region 4 pressure range.
- Added explicit refusal messages for unsupported Region 3 / supercritical states instead of returning invented values.
- Kept local history, date/shift snapshots, CSV export and print/PDF.

BOILER INPUT BASIS
Required: GCV (as received), stack gas temperature, dry O2, and as-received ultimate/proximate analysis C/H/O/S/N/moisture/ash. The seven percentages should total approximately 100% (accepted validation window 95–105%). Ambient temperature defaults to 30 C and can be changed.

The current boiler estimator uses: theoretical O2 = 2.667*C + 8*H + S - O (mass fractions); excess-air estimate from dry O2; estimated dry flue-gas mass; dry gas sensible heat loss; fuel moisture loss; hydrogen-to-water loss; radiation allowance; and unburnt allowance (or an ash-LOI based estimate when both fly-ash and bottom-ash LOI are entered). Radiation and unburnt allowances are defaults/configurable values, not measured results. This is a screening estimate, not a certified ASME PTC 4 / IS 8753 test. Air humidity, CO correction, ash sensible heat and other detailed corrections are not fully implemented. Validate the balance and loss assumptions with an authorized plant performance engineer before operational use.

ENTHALPY ENGINE
The offline steam-property routine implements IAPWS-IF97 Region 1 and Region 2 Gibbs equations and Region 4 saturation pressure/temperature relation for quality calculations up to 16.529 MPa. Region 3 is not implemented and the app refuses those states. P is entered as absolute pressure in bar(a), T in C. A PT point on saturation requires quality x. Use official steam tables / IAPWS data to cross-check before plant use.

REFERENCES / ATTRIBUTION
IAPWS, Revised Release on the IAPWS Industrial Formulation 1997 for the Thermodynamic Properties of Water and Steam (R7-97(2012)): https://iapws.org/technical-guidance/release/IF97-Rev
The IF97 equations and coefficients are implemented from the published IAPWS industrial formulation.

ANDROID BUILD
Open android/ in Android Studio, allow Gradle sync, then Build > Build APK(s). The debug APK is normally produced at android/app/build/outputs/apk/debug/app-debug.apk. This environment may not have Android SDK/Gradle installed; check build tools in Android Studio.

STORAGE / SAFETY
Data stays in local WebView/browser storage on the device. Export CSV backups regularly; clearing app data/uninstalling may remove history. The app is not connected to DCS/PLC and cannot control plant equipment. Results require independent validation and must not be used as sole basis for operating decisions.

LATEST REVISION — BEE PROXIMATE AUTO-ESTIMATE WITH IM / SM BASIS CONVERSION
- Auto mode now accepts Fixed Carbon (FC), Volatile Matter (VM), Inherent / residual Moisture (IM), and Surface / free Moisture (SM).
- FC, VM, IM and optional Ash are entered on Air-Dried Basis (ADB). FC + VM + IM + Ash must total 100% (±0.5%). If Ash is not supplied, Ash is calculated as 100 − FC − VM − IM.
- SM is the first-stage mass loss during air-drying, expressed as percent of the original as-sampled coal. BIS IS 1350 Part 1 gives total moisture as TM = X + Y(1 − X/100), where X is first-stage air-drying loss (SM) and Y is residual moisture in the air-dried sample (IM).
- ADB-to-as-received conversion factor is (100 − TM)/(100 − IM). The app converts FC, VM, Ash and (when selected) Sulphur from ADB to as-received basis before applying the BEE correlations. Sulphur basis can be selected as ADB, dry basis or as-received.
- BEE Energy Performance Assessment of Boilers, §1.7.4, p.8 correlations used:
  C(ultimate estimate) = 0.97×FC + 0.7×(VM + 0.1×Ash) − TM×(0.6 − 0.01×TM)
  H₂ = 0.036×FC + 0.086×(VM − 0.1×Ash) − 0.0035×TM²×(1 − 0.02×TM)
  N₂ = 2.10 − 0.020×VM
  O is calculated by difference after C, H₂, N₂, S, TM and Ash.
- Note that BEE's symbol C inside the correlation means proximate Fixed Carbon, not the resulting ultimate Carbon. The displayed estimated C is the calculated elemental-carbon result.
- These correlations are empirical estimates, not laboratory ultimate-analysis values. BEE recommends periodic ultimate analysis by a reputed laboratory. For blended coal, use a representative sample of the actual blend and ensure all analysis entries match the selected reporting basis.

REFERENCES / ATTRIBUTION (COAL ANALYSIS)
Bureau of Energy Efficiency, “Energy Performance Assessment of Boilers”, §1.7.4, p.8 (proximate-to-ultimate correlations):
https://www.beeindia.gov.in/sites/default/files/4Ch1.pdf
Bureau of Indian Standards, IS 1350 (Part 1):1984, Proximate Analysis, clauses 5.1.2, 6.1 and 6.4.3.1–6.4.3.2 (air-dried reporting basis and two-stage total-moisture formula):
https://www.coalcontroller.gov.in/files/guidelines-acts-documents/bis_is_1350_1_1984.pdf

IMPORTANT
Moisture + sulphur + ash + GCV alone are not sufficient to determine hydrogen and nitrogen. If VM is unavailable, enter laboratory ultimate-analysis C/H/O/N instead. Do not treat estimated values as certified performance-test inputs.


RAAA POWER CALCULATOR V1.3 – UPDATE
===================================
1. Dashboard par date aur shift selector diya gaya hai. Saved historical reports ko date/shift se read-only dekh sakte hain. Live dashboard par wapas jaane ka button bhi hai.
2. Economizer mein flue-gas flow input hata diya gaya hai. Ab temperature-based effectiveness = (FW outlet - FW inlet) / (FG inlet - FW inlet) x 100. Yeh temperature effectiveness indicator hai, complete heat-balance efficiency nahi. Feedwater flow diya ho to water-side duty MWth estimate hoti hai.
3. Turbine tab mein main steam, feedwater aur reheat inlet/outlet enthalpy pressure (bar absolute) + temperature (C) se automatic calculate hoti hai. Enthalpy input read-only hai.
4. IAPWS-IF97 Region 1/2 supported. Saturation line par quality x zaroori hai. Region 3/high-pressure supercritical state unsupported ho to app warning dega; unsupported states ko guess nahi karta.
5. Historical dashboard mein saved report view hota hai. New report save karne ke liye operating input tab mein date/shift set karke “Calculate all & save report” press karein.
6. App offline data ko isi device/browser ke local storage mein rakhta hai. Browser data clear karne/uninstall karne se pehle CSV export/backup karein.

VALIDATION CHECKS V1.3
=====================
- IAPWS-IF97 Region 1 published checkpoint: P=3 MPa, T=300 K, h=115.331273 kJ/kg.
- IAPWS-IF97 Region 2 published checkpoint: P=0.0035 MPa, T=300 K, h=2549.911451 kJ/kg.
- Turbine sample: 140 bar(a), 540 C -> h=3434.201377 kJ/kg (Region 2).
- Economizer example: FW in=150 C, FW out=220 C, FG in=385 C -> 29.7872% temperature effectiveness.
These are software/reference checks only. Validate plant instruments, pressure basis and site-specific performance procedures before operational decisions.


APP AUTHOR BRANDING UPDATE
==========================
- Header aur footer dono jagah “POWERED BY ROUNAK SINGH” credit dikhaya gaya hai.
- HTML metadata mein app author Rounak Singh set hai.


RAAA POWER CALCULATOR V1.4 — HP/LP SATURATION + DAILY OPERATING KPI DASHBOARD
============================================================================
1. HP aur LP heater shell pressure (bar absolute) enter karne par saturation temperature IAPWS-IF97 Region 4 saturation relation se automatically calculate hoti hai. Saturation temperature pressure se determine hoti hai; feedwater inlet/outlet aur drain outlet temperatures alag measured readings hain. Gauge pressure ko absolute pressure mein convert karein. Supported saturation pressure approximately 0.0612–220.64 bar(a) hai.
2. HP / LP heater TTD = Tsat − feedwater outlet temperature; DCA = drain outlet temperature − feedwater inlet temperature.
3. Dashboard ke bottom mein date/shift selected report ka operating KPI panel add kiya gaya hai: fuel consumption, steam generation to TG, TG load, SSC, SFC, TG auxiliary %, fuel GCV aur fuel-only power cost. Historical dashboard in values ko saved input snapshot se reconstruct karta hai.
4. SSC (kg/kWh) = Steam generation (TPH) / TG gross load (MW). SFC (kg/kWh) = Fuel consumption (TPH) / TG gross load (MW).
5. TG auxiliary (%) = (TG gross MW − net MW) / TG gross MW × 100. Isliye gross aur net generation dono enter karne honge.
6. Fuel-only power cost (₹/kWh) = Fuel consumption (TPH) × fuel price (₹/tonne) / (net generation (MW) × 1000). Fuel price input optional hai; cost excludes O&M, water, chemicals, capital and other non-fuel costs. Fuel cost/hour (₹/h) = TPH × ₹/tonne.
7. Fuel consumption / GCV dashboard calculation mein Turbine tab ke optional fields ko priority di jaati hai; agar blank hon to Boiler tab ke values use hote hain. Steam generation = Turbine tab ka Steam generation to TG (TPH); TG load = Gross generation (MW).
8. Saved report mein date, shift aur all manual inputs store hote hain; historical KPIs saved snapshot se calculate hote hain. New fields purane records mein na hon to dashboard dash (—) dikhata hai, zero assume nahi karta.

V1.4 CHECKS
============
- IAPWS-IF97 saturation pressure inversion: 1.0 bar(a) -> 99.6059 °C; 10 bar(a) -> 179.8856 °C; 100 bar(a) -> 310.9995 °C.
- SSC / SFC unit ratio verified: (TPH)/(MW) numerically equals kg/kWh.
- Fuel-only cost units verified: (TPH × ₹/tonne)/(net MW × 1000) = ₹/kWh.
- Auxiliary fraction verified: (gross MW − net MW)/gross MW × 100.

ONLINE ACCESS / INSTALLABLE PWA
- Public website deploy package: public_site/ folder.
- Hindi publishing guide: README_PUBLISH_HI.txt.
- Upload public_site/ to Netlify Drop (https://app.netlify.com/drop) to obtain a public HTTPS URL.
- The website can be installed as a PWA from Android Chrome / desktop Chrome / Edge; iPhone users use Share > Add to Home Screen.
- Data remains local to each user's browser/device in this release. No central cloud sync, shared database, or user login is included.
