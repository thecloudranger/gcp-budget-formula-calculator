# 🧮 GCP Budget Formula Calculator

** Cloud Cost Edition — Budget Confidence in Your Pocket**

A lightweight, single-page **HTML + Tailwind + JavaScript** app designed to help presales engineers and architects quickly estimate **GCP infrastructure costs** for early-stage **budgetary conversations** — before deep TCO or migration assessments.

This tool gives **ballpark monthly and annual costs** based on vCPU, RAM, storage, network, DR, and security buffers — all editable in real time, with PDF export support.

---

## 🚀 Features

* 💻 Compute, Storage, and Network cost breakdown
* 🌐 Network overhead and VPN inclusion
* 🧯 Backup & DR multipliers (Cold, Warm, Active–Active)
* 🛡️ Security buffer for 3rd-party firewalls
* 💸 Optional CUD (Commitment Discount) simulation
* 🧠 Fully client-side, no backend or data collection
* 📤 PDF export of the filled form with results
* ⚙️ Centralized configuration via a single `CONFIG` JSON object

---

## 🧩 How It Works

### 1. Inputs

You provide:

* Total **vCPU**, **RAM (GB)**, and **Storage (GB/month)**
* **Network egress (GB)** and **VPN tunnels**
* **DR strategy** (Cold / Warm / Active–Active) and **Prod percentage**
* **Security buffer** and **Commit Discount (CUD)**

### 2. Outputs

The calculator dynamically estimates:

* Base (Compute + RAM + Storage)
* Network + Overhead
* DR uplift (applied to production portion only)
* Security buffer impact
* Subtotal (pre-CUD) and total after CUD
* Annualized cost

---

## 📐 Formulas Used

### Base Compute + Storage

```
Base = (vCPU × Rate_vCPU × Hours)
     + (RAM × Rate_RAM × Hours)
     + (Storage × Rate_Storage)
```

### Network

```
Network = (Egress_GB × Rate_Egress)
        + (VPN_Count × Rate_VPN × Hours)
        × (1 + Network_Overhead)
```

### DR (Disaster Recovery)

```
DR_Cost = Base × Prod_Portion × (DR_Multiplier - 1)
```

### Security Buffer

```
Security = (Base + Network + DR_Cost) × Security_Percentage
```

### Subtotal & CUD

```
Subtotal = Base + Network + DR_Cost + Security
After_CUD = Subtotal × CUD_Multiplier (if enabled)
Annualized = After_CUD × 12
```

---

## ⚙️ Configuration (Single JSON Source)

All constants and example defaults are stored in one JSON block:

```js
const CONFIG = {
  defaults: {
    example: { vcpu: 32, ram: 128, storage: 500, egressGb: 1000, vpnCount: 2,
               netOver: 0.10, drMult: 1.3, prodPct: 40, securityPct: 0.20, cud: 0.7 },
    prodPct: 40, netOver: 0.10, drMult: 1.3, securityPct: 0.20, cud: 1
  },
  rates: {
    hoursPerMonth: 730,
    vcpuPerHour: 0.045,
    ramGbPerHour: 0.006,
    storageGbPerMonth: 0.08,
    egressPerGb: 0.09,
    vpnPerHour: 0.05
  }
};
```

Change any values here to adjust rates or presets — all formulas and UI update automatically.

---

## 🧾 Export

Click **“Export PDF”** to save your calculation view (including all entered values and computed totals) as a printable PDF summary.

---

## 🧱 Tech Stack

* **HTML5 + TailwindCSS (via CDN)** for layout
* **Vanilla JavaScript** (no frameworks)
* **html2pdf.js** for PDF generation

---

## 💡 Usage

1. Clone or download the `index.html` file.
2. Open it locally in any browser (no build step needed).
3. Fill in inputs or click **Load Example**.
4. Review results, tweak constants if needed.
5. Click **Export PDF** to share or save.

---

## 📜 License

MIT — free to use and modify for customer demos and internal presales use.