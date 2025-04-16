# 📊 Performance Audit voor [[my-portfolio-red-tau-27.vercel.app](https://my-portfolio-red-tau-27.vercel.app/)](https://my-portfolio-red-tau-27.vercel.app)

## 🧠 Doel van deze audit
In deze audit onderzoeken ik de prestaties van mijn portfolio website, met name gericht op laadtijd, Core Web Vitals en optimalisatiepunten. De resultaten zijn verkregen via Lighthouse (Mobile test) in Google Chrome.

---

## 📱 Lighthouse (Mobile) Resultaten

**Performance Score:** 42 / 100 🔴

| Metric | Waarde | Richtlijn | Status |
|--------|--------|-----------|--------|
| First Contentful Paint (FCP) | 4.6 s | < 1.8 s | ❌ |
| Largest Contentful Paint (LCP) | 15.5 s | < 2.5 s | ❌ |
| Total Blocking Time (TBT) | 680 ms | < 200 ms | ❌ |
| Speed Index | 7.9 s | < 3.4 s | ❌ |
| Cumulative Layout Shift (CLS) | 0 | < 0.1 | ✅ |

> ⚠️ Chrome extensions beïnvloedden de meting — test opnieuw in incognito voor een zuiverder resultaat.

---

## 🔍 Belangrijkste Probleemgebieden

### 1. 🐘 **LCP (Largest Contentful Paint) is extreem hoog (15.5s)**
- Grootste element: paragraaf `.about-me__info--para`
- Render delay: 14.7 seconden
- Vertraging door zware JS en trage rendering

📌 **Oplossing:**
- Laad zware content (zoals tekstblokken of afbeeldingen) pas later
- Gebruik `font-display: swap` voor sneller tekst-rendering
- Verdeel content over meerdere delen

---

### 2. ⚙️ **Te veel JavaScript blokkeert interactie**
- JavaScript parsing/execution: 8.3 s
- Main-thread work: 10.6 s

📌 **Oplossing:**
- Split je JavaScript bundles
- Gebruik lazy loading voor modules
---
### 3. 🖼️ **Afbeeldingen zijn te zwaar en niet geoptimaliseerd**
- Totale besparing mogelijk: > **3 MB**
- PNG’s in plaats van WebP
- Geen expliciete `width` en `height`, die moet ik toevoegen.

📌 **Oplossing:**
- Gebruik WebP of AVIF formaat voor de laadtijd, zo maak je afbeldingen veel minder zwaar.
- Voeg `width` en `height` toe aan `<img>` tags.
- Gebruik `loading="lazy"` voor offscreen afbeeldingen

---
📌 **Oplossing:**
- Laad scripts **na** de belangrijkste content (via `defer` of `async`)
- Verwijder overbodige scripts of test in incognito voor betere audit, vaak komt dit ook door extenties.

---
 
### 5. 🗃️ **Caching & compressie ontbreken op sommige assets (dit is een complexe concept te snappen, verdiep daar in)**
- Geen text compression op sommige bestanden
- Cache policy mist op 2 resources

📌 **Oplossing:**
- Activeer gzip of brotli compressie via je Vercel-config
- Voeg cache headers toe via `vercel.json` of `_headers` bestand

---

## ✅ Aanbevelingen & Actiepunten

| Actie | Waarom |
|-------|--------|
| 🔧 Optimaliseer en comprimeer afbeeldingen | Laadtijd verbeteren |
| 🔥 Split JavaScript bundles | Minder blocking, snellere interactie |
| ⏳ Lazy-load offscreen content | Snellere First Paint |
| 📦 Zet caching aan voor assets | Sneller bij herladen |
| 🧼 Verwijder overbodige externe scripts | Minder main-thread werk |
| 🧪 Test opnieuw in Incognito Mode | Zuiverder resultaat zonder extensies |

---
## Screenshots van de audit:


<img width="1400" alt="Screenshot 2025-04-16 at 10 23 14" src="https://github.com/user-attachments/assets/867b90a7-2b39-4b50-8db6-cacc7930f4c4" />
<img width="1400" alt="Screenshot 2025-04-16 at 10 23 24" src="https://github.com/user-attachments/assets/622491af-045d-4c7d-946b-92f9b8bbc69a" />
<img width="1400" alt="Screenshot 2025-04-16 at 10 23 45" src="https://github.com/user-attachments/assets/e8318c91-35c3-45c2-9a5b-cd6eef4fb510" />

<img width="1400" alt="Screenshot 2025-04-16 at 10 23 59" src="https://github.com/user-attachments/assets/3ebafe2c-cd49-45d1-bc67-e1c27dda4526" />



<img width="1400" alt="Screenshot 2025-04-16 at 10 24 09" src="https://github.com/user-attachments/assets/ba540618-6123-4f6c-8dce-19f575588614" />

<img width="1400" alt="Screenshot 2025-04-16 at 10 24 19" src="https://github.com/user-attachments/assets/ed965b4a-b754-4a2e-a184-c1aba964aa19" />


<img width="1400" alt="Screenshot 2025-04-16 at 10 24 32" src="https://github.com/user-attachments/assets/9f9c7757-eb0f-4133-8677-3f078aab27f0" />
<img width="1400" alt="Screenshot 2025-04-16 at 10 24 38" src="https://github.com/user-attachments/assets/6221cce6-bbb8-44b7-9272-6b119c81c134" />



<img width="1400" alt="Screenshot 2025-04-16 at 10 25 18" src="https://github.com/user-attachments/assets/fe593dca-21bd-4927-9194-28b856dac7bb" />


<img width="1400" alt="Screenshot 2025-04-16 at 10 25 33" src="https://github.com/user-attachments/assets/4d778eef-1646-472b-9b47-6b2e55da7569" />


<img width="1400" alt="Screenshot 2025-04-16 at 10 25 44" src="https://github.com/user-attachments/assets/55bb6baa-499f-4dbc-b3ab-621b22fede97" />
<img width="1400" alt="Screenshot 2025-04-16 at 10 25 55" src="https://github.com/user-attachments/assets/c9052f9e-e382-455c-97a1-03d68617ba44" />


<img width="1400" alt="Screenshot 2025-04-16 at 10 26 06" src="https://github.com/user-attachments/assets/69265802-7d88-4fbb-a9ae-5368cb3844a2" />




<img width="1400" alt="Screenshot 2025-04-16 at 10 26 21" src="https://github.com/user-attachments/assets/b2d1b319-fc4c-4ebe-967d-01b816c5291a" />

<img width="1400" alt="Screenshot 2025-04-16 at 10 26 31" src="https://github.com/user-attachments/assets/eabd431d-5cf9-4ed5-9966-07b15890ddf5" />




<img width="1400" alt="Screenshot 2025-04-16 at 10 26 44" src="https://github.com/user-attachments/assets/9c6a7f58-e2cc-4ac8-94e1-fe2a0c9fcc12" />
<img width="1400" alt="Screenshot 2025-04-16 at 10 26 57" src="https://github.com/user-attachments/assets/9d66cf07-4281-460b-b26b-65dd58730688" />

<img width="1400" al
<img width="1400" alt="Screenshot 2025-04-16 at 10 27 32" src="https://github.com/user-attachments/assets/fde351a1-63db-457b-9ca3-107add0882aa" />
t="Screenshot 2025-04-16 at 10 27 23" src="https://github.com/user-attachments/assets/273506fe-1776-461f-b32a-0873557e531b" />

<img width="1400" alt="Screenshot 2025-04-16 at 10 27 06"
<img width="1400" alt="Screenshot 2025-04-16 at 10 27 15" src="https://github.com/user-attachments/assets/4224dae6-ca72-4a96-aee9-2eea54bc6f80" />


<img width="1702" alt="Screenshot 2025-04-16 at 10 30 32" src="https://github.com/user-attachments/assets/55959746-5da5-4c09-92db-30a74bf1d1ea" />
