<html><head></head><body><h1>📊 Performance Audit voor <a href="https://my-portfolio-red-tau-27.vercel.app/">my-portfolio-red-tau-27.vercel.app</a></h1>
<h2>🧠 Doel van deze audit</h2>
<p>In deze audit onderzoeken we de prestaties van mijn portfolio website, met name gericht op laadtijd, Core Web Vitals en optimalisatiepunten. De resultaten zijn verkregen via Lighthouse (Mobile test) in Google Chrome.</p>
<hr>
<h2>📱 Lighthouse (Mobile) Resultaten</h2>
<p><strong>Performance Score:</strong> 42 / 100 🔴</p>

Metric | Waarde | Richtlijn | Status
-- | -- | -- | --
First Contentful Paint (FCP) | 4.6 s | < 1.8 s | ❌
Largest Contentful Paint (LCP) | 15.5 s | < 2.5 s | ❌
Total Blocking Time (TBT) | 680 ms | < 200 ms | ❌
Speed Index | 7.9 s | < 3.4 s | ❌
Cumulative Layout Shift (CLS) | 0 | < 0.1 | ✅


<hr></body></html># 📊 Performance Audit voor [[my-portfolio-red-tau-27.vercel.app](https://my-portfolio-red-tau-27.vercel.app/)](https://my-portfolio-red-tau-27.vercel.app)

## 🧠 Doel van deze audit
In deze audit onderzoeken we de prestaties van mijn portfolio website, met name gericht op laadtijd, Core Web Vitals en optimalisatiepunten. De resultaten zijn verkregen via Lighthouse (Mobile test) in Google Chrome.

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
- Verwijder onnodige dependencies (zoals TronLink of Klarna scripts als je die niet nodig hebt)

---

### 3. 🖼️ **Afbeeldingen zijn te zwaar en niet geoptimaliseerd**
- Totale besparing mogelijk: > **3 MB**
- PNG’s ipv WebP
- Geen expliciete `width` en `height`

📌 **Oplossing:**
- Gebruik WebP of AVIF formaat
- Voeg `width` en `height` toe aan `<img>` tags
- Gebruik `loading="lazy"` voor offscreen afbeeldingen

---

### 4. 🌍 **Externe scripts blokkeren de hoofdthread**
- TronLink, Klarna, GitHub avatars etc.
- Niet kritisch voor de eerste weergave

📌 **Oplossing:**
- Laad scripts **na** de belangrijkste content (via `defer` of `async`)
- Verwijder overbodige scripts of test in incognito voor zuivere audit

---

### 5. 🗃️ **Caching & compressie ontbreken op sommige assets**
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