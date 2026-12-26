# DIY-ECG Hardware & Signal-Handover für p5.js

Diese Datei fasst alle relevanten Hardware-Parameter, Kanalbelegungen, Formeln und Signalverarbeitungs-Hinweise aus der Schaltungsentwicklung zusammen, damit sie direkt im p5.js-Projekt genutzt werden können.

---

## 1. Gemeinsame System-Grundlagen
- **Plattform:** Arduino Uno Q (Betriebsspannung **`V_REF = 3,3 V`**)
- **Virtual Ground (`VG`):** **`1,65 V`** (`3,3 V / 2`) – Nullpunkt aller AC-gekoppelten EKG-Signale
- **Spannungsumrechnung aus ADC-Rohwert:**
  $$U = \frac{\text{adcRaw}}{\text{adcMax}} \cdot 3{,}3\text{ V}$$
  *(z. B. `adcMax = 1023` bei 10 Bit, `4095` bei 12 Bit oder `16383` bei 14 Bit – je nach Arduino-Konfiguration)*
- **Elektrodenbänder:**
  - Zwei Ag/AgCl-Druckknöpfe pro Band (`SIG` + `REF`), mit fest eingebautem **`10 MΩ`-Brückenwiderstand** zwischen `SIG` und `REF`.
  - Bei den neuen **aktiven Elektrodenbändern (v2.0)** gibt es einen **Schiebeschalter (`PASSIV` / `AKTIV`)**:
    - **`PASSIV`:** Direkter Hautkontakt-Check über DC-Spannung an `A2`/`A3` (v4-Shield) bzw. 50-Hz-Pegel (Einthoven-Shield).
    - **`AKTIV`:** Impedanzwandler (`MCP6041`) direkt am Handgelenk reduziert Kabelstörungen drastisch; **Achtung:** Im aktiven Modus entkoppelt der OP den Hautwiderstand von `A2`/`A3`, sodass die DC-Widerstandsmessung dort **nicht** den Hautwiderstand zeigt!

---

## 2. Shield v4 (`diy-ecg-pcb-gnd-plane` – Differenzverstärker + DC-Kontaktmessung)

### ADC-Pinbelegung (`J4`)
| Arduino-Pin | Signal | Beschreibung |
| :---: | :--- | :--- |
| **`A0`** | **EKG (`Out`)** | Analog verstärkte Ableitung I (`LA − RA`), zentriert um `VG = 1,65 V` |
| **`A1`** | **PPG (`J10`)** | Optischer Pulssensor (PPG) |
| **`A2`** | **Kontakt Rechts (`RE`)** | DC-Spannung vor `C1` (gefiltert über `R_EL5 = 3,3 MΩ`, `C3 = 100 nF`, $f_g \approx 0{,}48\text{ Hz}$) |
| **`A3`** | **Kontakt Links (`LE`)** | DC-Spannung vor `C2` (gefiltert über `R_EL6 = 3,3 MΩ`, `C4 = 100 nF`, $f_g \approx 0{,}48\text{ Hz}$) |

### Berechnung der Elektroden-Übergangswiderstände (`R_Elektrode_R` & `R_Elektrode_L`)
**Schaltungsparameter:** `VG = 1,65 V`, `R_VG1 = 100 kΩ`, `R_EL3 = R_EL4 = 10 MΩ`, Brückenwiderstand im Band `R_Br = 10 MΩ`.

1. **Tatsächliche Spannung am `REF`-Knoten:**
   $$U_{\text{REF}} = V_G - 0{,}01 \cdot (U_{\text{A2}} + U_{\text{A3}})$$
   *(typisch `1,62 – 1,63 V`)*

2. **Haut-Übergangswiderstand pro Arm** (der parallele `10 MΩ`-Brückenwiderstand ist bereits herausgerechnet):
   $$R_{\text{Elektrode,R}} = 10\text{ M}\Omega \cdot \frac{U_{\text{REF}} - U_{\text{A2}}}{2\,U_{\text{A2}} - U_{\text{REF}}}$$
   $$R_{\text{Elektrode,L}} = 10\text{ M}\Omega \cdot \frac{U_{\text{REF}} - U_{\text{A3}}}{2\,U_{\text{A3}} - U_{\text{REF}}}$$

### 4-Stufen-Statusdiagnose (für UI-Ampel in p5.js)
| Spannung `U_A2` / `U_A3` | Berechneter Widerstand | Zustand / UI-Anzeige |
| :--- | :---: | :--- |
| **`< 0,20 V`** (`~0,0 V`) | `null` | **Kein Kabel** angeschlossen (oder Kabelbruch) |
| **`0,60 – 0,95 V`** (`~0,82 V`) | `∞` | **Kein Hautkontakt** (Band angesteckt, nur `10 MΩ`-Brücke) |
| **`0,95 – 1,45 V`** | `~1 – 10 MΩ` | **Schlechter / trockener Kontakt** (gelb/orange) |
| **`> 1,45 V`** (ideal `1,55 – 1,62 V`) | `< 1 MΩ` (`< 300 kΩ`) | **Guter Hautkontakt** (grün) |
| **`~1,62 – 1,63 V`** | `≈ 0 Ω` | **Kurzschluss** zwischen beiden Nieten (nützlich als Selbsttest) |

### Fertige JavaScript / p5.js-Funktion
```javascript
/**
 * Berechnet Elektroden-Übergangswiderstand und Status aus gemittelten DC-Spannungen (in Volt).
 * Empfehlung: uA2 und uA3 vorher über 0,5 - 1,0 s mitteln (Vielfaches von 20 ms gegen 50-Hz-Restbrummen).
 */
function evaluateElectrodeContact(uA2, uA3, vg = 1.65) {
  const uRef = vg - 0.01 * (uA2 + uA3);

  function evalSide(u) {
    if (u < 0.20) {
      return { rOhm: null, status: "NO_CABLE", label: "Kein Kabel" };
    }
    const denom = 2.0 * u - uRef;
    if (denom <= 0.02) {
      return { rOhm: Infinity, status: "NO_CONTACT", label: "Kein Hautkontakt" };
    }
    const rOhm = 10e6 * Math.max(0, uRef - u) / denom;
    if (rOhm < 500e3) {
      return { rOhm, status: "GOOD", label: "Gut" };
    } else if (rOhm < 2e6) {
      return { rOhm, status: "MEDIUM", label: "Mittel" };
    } else {
      return { rOhm, status: "POOR", label: "Schlecht" };
    }
  }

  return {
    uRef,
    right: evalSide(uA2), // A2 = Rechter Arm (RE)
    left:  evalSide(uA3), // A3 = Linker Arm (LE)
  };
}
```

> **Hinweis zur Anzeige:** Bei sehr gutem Kontakt (`U > 1,58 V`, also `< 250 kΩ`) wird der Zähler `uRef - u` sehr klein, sodass wenige Millivolt ADC-Rauschen den berechneten Ohm-Wert stark schwanken lassen. Dort am besten einfach **`< 250 kΩ`** oder die Ampelstufe anzeigen.

---

## 3. Shield 3-Kanal-Einthoven (`diy-ecg-einthoven-3ch` v1.0 – Direct-to-Digital)

### ADC-Pinbelegung (`J4`)
| Arduino-Pin | Signal | Hardware-Stufe |
| :---: | :--- | :--- |
| **`A0`** | **`RA`** (Rechter Arm) | Hochpass `0,48 Hz` (`33 nF / 10 MΩ`), Gain `101` (`100 kΩ / 1 kΩ`), Tiefpass `48 Hz` (`33 nF`) + `1,6 kHz` (`1 kΩ / 100 nF`) |
| **`A1`** | **`LA`** (Linker Arm) | identisch zu `RA` |
| **`A2`** | **`LL`** (Linkes Bein) | identisch zu `RA` |
| **`A3`** | **`PPG`** (`J10`) | Optischer Pulssensor (PPG) |
| **`A4`** | **`VG`** | Virtual Ground (`1,65 V`, Kontroll-/Referenzkanal) |

### Ableitungen in Software berechnen (p5.js)
```javascript
// Einthoven-Ableitungen (in Volt oder ADC-Counts; VG kürzt sich automatisch heraus):
const leadI   = la - ra; // A1 - A0
const leadII  = ll - ra; // A2 - A0
const leadIII = ll - la; // A2 - A1  (Prüfsumme: leadII === leadI + leadIII)

// Optional: Goldberger-Ableitungen (augmented limb leads):
const aVR = ra - 0.5 * (la + ll);
const aVL = la - 0.5 * (ra + ll);
const aVF = ll - 0.5 * (ra + la);
```

### Kontaktprüfung beim 3-Kanal-Einthoven-Shield
- **Kein DC-Kontaktcheck über Mittelwert möglich**, da alle drei Kanäle `A0`, `A1`, `A2` hinter den Koppelkondensatoren `C_HP1..3` (`33 nF`) liegen (DC-Mittelwert ist immer `≈ VG = 1,65 V`).
- **Software-Kontaktcheck pro Elektrode:**
  1. **50-Hz-Amplitude pro Kanal (`RA`, `LA`, `LL`):** z. B. per Goertzel-Filter bei `50 Hz` auf den Einzelkanälen (besonders empfindlich im `PASSIV`-Modus der Elektroden).
  2. **Clipping-/Rail-Detektion:** Prüfen, ob ein Kanal dauerhaft nahe `0 V` oder `3,3 V` anschlägt (abgefallene Elektrode).

---

## 4. Empfehlungen für die Datenverarbeitung in p5.js
- **Mittelungsfenster für DC-Kontaktmessung (`A2`/`A3`):** Immer ein ganzzahliges Vielfaches von **`20 ms`** wählen (z. B. `500 ms` oder `1000 ms`), damit sich `50-Hz`-Netzbrummen perfekt herausmittelt.
- **EKG-Filterung in Software:**
  - `50-Hz`-Notch-Filter (IIR Biquad, `Q ≈ 10–30`) gegen Netzbrummen (*power-line interference*).
  - Optional leichter Hochpass (`0,5 Hz`) gegen Baseline-Drift und Tiefpass (`35–40 Hz`) gegen Muskelrauschen (EMG).
- **Kalibrierung auf Millivolt am Körper (optional):**
  - Beim 3-Kanal-Einthoven-Shield entspricht `1 mV` am Körper exakt **`101 mV`** am ADC (`Gain = 101`).
  - Formel: `mV_body = (u_diff_V / 101.0) * 1000.0`.
