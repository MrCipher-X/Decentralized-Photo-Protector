<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=00FFFF&height=100&section=header&text=Photo%20Protector%20%7C%20Blockchain%20Privacy&fontSize=38&fontColor=000000&animation=glitch" alt="Header">
</div>

> **CLASSIFIED OPERATION:** DECENTRALIZED IMAGE PRIVACY & OWNERSHIP PROTECTION <br>
> **STATUS:** DEPLOYED | **AUTHOR:** MR. CIPHER-X [C|THE]

<br>

### 🛡️ Operation Abstract

**Photo Protector** is an advanced, decentralized photo-sharing framework engineered to enforce absolute privacy and ownership control across heterogeneous Social Network Platforms (SNPs). Moving beyond vulnerable centralized servers, this system leverages **Blockchain Smart Contracts** to maintain immutable consensus on dissemination policies. The architecture integrates a **Two-Stage Separable Deep Learning Engine** fortified with a random noise black-box to prevent adversarial reconstruction, while utilizing **OpenCV (HaarCascades)** for dynamic, policy-driven facial Region of Interest (ROI) blurring and unblurring.

---

### ⚙️ Decentralized Privacy Architecture (Logic Flow)

```mermaid
graph TD;
    A[Original Image Upload] -->|Hash Generation & Ownership Tag| B(Blockchain Smart Contract);
    B --> C{Privacy Policy Engine};
    C -->|HaarCascade Face Detection| D[Identify Human Subjects];
    D --> E{Dynamic Dissemination Protocol};
    E -->|Authorized Viewer| F[Apply Reverse ROI Unblurring];
    E -->|Public/Unauthorized Viewer| G[Enforce ROI Gaussian Blurring];
    G --> H[Two-Stage Deep Learning + Noise Blackbox];
    H --> I[Secure Output Generation];
    F --> I;
    I --> J[Cross-Platform Social Media Sharing];
    
    style A fill:#1a1a1a,stroke:#00FFFF,stroke-width:2px;
    style I fill:#1a1a1a,stroke:#8A2BE2,stroke-width:2px;
```

---

### 🦠 Threat & Mitigation Matrix

| **Threat Vector** | **Detection / Mitigation Modality** | **Automated Tactical Response** |
| :--- | :--- | :--- |
| **Unauthorized Photo Reprints** | Blockchain Ownership Identification | Validates cryptographic hash via Smart Contracts; prevents unauthorized cross-platform sharing. |
| **Facial Privacy Leaks** | OpenCV Dynamic ROI Blurring | Automatically detects and applies `cv2.GaussianBlur` to faces not explicitly cleared by the privacy policy. |
| **Adversarial Image Manipulation** | DL Random Noise Black-Box | Injects randomized noise arrays to disrupt unauthorized reconstruction or deepfake attempts. |

---

### 📸 Digital Evidence & Execution Telemetry

*(Note: Immutable blockchain transaction logs and user PII are restricted. The following displays the facial detection ROI telemetry and policy-driven blurring outputs.)*

<p align="center">
  <img src="https://github.com/MrCipher-X/Decentralized-Photo-Protector/blob/main/Dynamic%20ROI%20Facial%20Blurring.png" width="45%" alt="ROI Blurring Output">
  &nbsp; &nbsp;
  <img src="https://github.com/MrCipher-X/Decentralized-Photo-Protector/blob/main/Smart%20Contract%20Policy%20Log.png" width="45%" alt="Blockchain Policy Log">
</p>

---
<div align="center">
  <code>[ OPERATION TERMINATED - PRIVACY ENFORCED ]</code>
</div>
