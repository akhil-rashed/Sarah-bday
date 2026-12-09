<div align="center">

<sub>THE HERBARIUM OF UNLIKELY PLACES &nbsp;·&nbsp; FIELD JOURNAL &nbsp;·&nbsp; SPECIMEN № 20261110</sub>

# Happy Birthday Sarah..✿

*Somewhere in the universe, a lotus blooms.*

<a href="https://akhil-rashed.github.io/Sarah-bday/">
  <img src="assets/unzip.svg" width="480" alt="An orange cover unzips to show glowing pink lotuses rising among stars">
</a>

### [✿ &nbsp;Visit the specimen&nbsp; ✿](https://akhil-rashed.github.io/Sarah-bday/)

<sub>Tap the silver zipper pull. Turn your sound on. Stay a while.</sub>

</div>

---

<div align="center"><img src="assets/stardust.svg" width="720" alt=""></div>

## 📖 A note before you read

> I did not find this flower in a garden.
> There is no model file, no sprite sheet, no 3D library.
> Every petal, vein, freckle and root is **grown from arithmetic**, one point of light at a time, inside a single HTML file.
>
> A lotus is the flower that rises clean from muddy water, so it seemed right for a flower made from nothing but numbers.
>
> This journal records what it is, how it lives, and how to care for it.

---

## 🏷️ Specimen label

| | |
|:--|:--|
| **Common name** | Happy Birthday Sarah..✿ (the sacred lotus, grown from code) |
| **Habitat** | A browser tab, against a drifting galaxy |
| **Collector** | [@akhil-rashed](https://github.com/akhil-rashed) |
| **Planted with seed** | `20261110` (the same flower grows every time) |
| **Anatomy** | 3 open blooms (21 petals each) · 1 wilting bloom · 1 bud · 5 round pads · 10 stems |
| **Below ground** | A jointed rhizome, 14 main roots, 70 side branches, rootlets, soil and a pool of warm light |
| **Body** | About 1.6 million points on desktop, about 1.2 million on mobile |
| **Sky** | 195,000 dust particles on desktop, 90,000 on mobile |
| **Diet** | HTML, CSS, vanilla JavaScript, WebGL, Canvas 2D, Web Audio |
| **Libraries** | None. Not one. |

---

## 🌱 Life cycle of a visit

| Moment | What you witness |
|:--|:--|
| **Before the touch** | A curved orange cover with a single silver zipper pull. Silence. |
| **The touch** | The two halves glide apart over 1.35 s and the music begins. |
| **First 8 seconds** | The camera leans in, slowly, like someone trying not to startle it. |
| **From 3 seconds after loading** | The first shooting star. Others follow every 4 to 10 seconds. |
| **Forever after** | Petals sway, hairs tremble, the glow breathes, the stars drift. |

**How to interact**

- 🖱️ **Move your mouse or drag a finger**: the plant turns gently toward you
- ⌨️ **Press `Space`**: hold your breath (pauses the motion, not the music)
- 🤐 **Tap the zipper**: open the universe

---

<div align="center"><img src="assets/stardust.svg" width="720" alt=""></div>

## 🔬 Dissection

*Open each drawer to look closer.*

<details>
<summary><b>I. The petal</b>: how a flat idea becomes a curved living thing</summary>
<br>

`petalSurface()` bends a spine along a changing angle, then wraps width around it. Each bloom stacks three rings of petals (8 wide outer, 7 middle, 6 small upright inner), each ring opening a little less than the last:

- **Cup** curls the sides of each petal
- **Twist** and **bend** make sure no two are alike
- **Ruffle** uses two layered sine waves to crimp the edges
- **Midrib groove** presses a soft channel down the centre

`refine()` then paints branching veins, waxy sheen, colour mottling and light passing through thin edges. Petals are cream at the base, soft pink through the middle and deep magenta at the pointed tip, with a paler rim.

</details>

<details>
<summary><b>II. The heart</b>: the seed pod and its stamens</summary>
<br>

Each open bloom holds a flat-topped, yellow-green seed pod on a short stalk, pitted with thirteen dark seed holes. Around it stand about sixty yellow stamens, each ending in a small bright anther.

</details>

<details>
<summary><b>III. The body</b>: stems, bud, leaves and roots</summary>
<br>

- Stems are tapered, ridged, finely fuzzed and swell where the flower joins
- Five round pads sit on their own stalks, cupped at the edge, with veins fanning out from the centre
- The bud is pink with a green base, overlapping seams and fine veins
- A thick, jointed rhizome lies in the mud, and roots branch downward from it in amber light
- One bloom is **wilting**, in yellow and dusty rose. It was left in on purpose. A pond with no fading is not a pond.

</details>

<details>
<summary><b>IV. The breath</b>: why it never sits still</summary>
<br>

The vertex shader moves every point through a layered flow field: a broad slow sway, a smaller faster ripple, and a tiny individual shiver. Fine hairs lengthen and shorten on their own rhythm.

</details>

<details>
<summary><b>V. The glow</b>: light that comes from the plant itself</summary>
<br>

Only greens and petals are allowed to emit light. They are drawn once as a light source, copied into small canvases, blurred with CSS and screen-blended back. Green parts glow green, petals glow rose, and a second bloom pass softens the whole scene.

</details>

<details>
<summary><b>VI. The sky</b>: a galaxy that drifts</summary>
<br>

Two systems share the night. A GPU dust field forms a faint milky-way band, while a Canvas 2D layer adds twinkling stars in three depths, four-point sparkles and shooting stars. Fine threads of light connect points across the plant.

</details>

---

<div align="center"><img src="assets/stardust.svg" width="720" alt=""></div>

## 🧮 The flower, written as mathematics

*A botanist would draw this petal. I can only write it down.*

**1. Chance, which is not chance.** Every "random" choice comes from one tiny generator:

```math
s_{n+1} = (1664525 \cdot s_n + 1013904223) \bmod 2^{32}, \qquad s_0 = 20261110
```

<details>
<summary><b>See the first five breaths of this seed</b></summary>
<br>

| Breath | Value |
|:--|:--|
| 1 | `0.478425` |
| 2 | `0.241953` |
| 3 | `0.443320` |
| 4 | `0.329369` |
| 5 | `0.543998` |

The same numbers, in the same order, on every device. That is why your flower and mine are twins.

</details>

**2. The spine.** The angle of a petal changes as you walk from its base (u = 0) to its tip (u = 1):

```math
\varphi(u) = \varphi_0 + a_1 u + a_2 u^3
```

**3. The silhouette.** Broad in the middle, closing to a point like a lotus petal:

```math
w(u) = W \cdot \sin\left(\pi u^{0.92}\right)^{0.58}
```

---

## 🌸 Pluck a petal

*Six petals. No "loves me not" here. Open them in any order.*

<details><summary>🌸 First petal</summary><br><i>You stopped scrolling for a flower. That says something gentle about you.</i></details>
<details><summary>🌸 Second petal</summary><br><i>Nothing here was picked, so nothing here had to die.</i></details>
<details><summary>🌸 Third petal</summary><br><i>The roots took work too, even if most eyes go to the bloom.</i></details>
<details><summary>🌸 Fourth petal</summary><br><i>The wilting one still belongs to the bouquet. So do you, on your tired days.</i></details>
<details><summary>🌸 Fifth petal</summary><br><i>The bud is not late. It is simply not finished.</i></details>
<details>
<summary>🌸 Sixth petal</summary>
<br>

<div align="center">

<img src="assets/lotus.jpg" width="360" alt="The full lotus plant with roots against a field of stars">

<i>The last one is not a sentence. It is the whole flower, for you to keep.</i>

</div>

</details>

---

## 🗺️ Cross-section: the layers of light

```mermaid
flowchart TB
    A["🤐 Zipper intro"] --> B["Fade-in and vignette"]
    B --> C["Soft glow: n1, n2"]
    C --> D["Bloom: g1, g2"]
    D --> E["🌸 The lotus: WebGL"]
    E --> F["Breathing halo"]
    F --> G["✨ Stars: Canvas 2D"]
    G --> H["🌌 Star dust: WebGL"]
```

<sub>Read from top (closest to your eye) to bottom (deepest space).</sub>

---

<div align="center"><img src="assets/stardust.svg" width="720" alt=""></div>

## 🪴 Planting instructions

```bash
git clone https://github.com/akhil-rashed/Sarah-bday.git
cd Sarah-bday
python -m http.server 8000
```

Then visit `http://localhost:8000`.

> **One file.** The music is embedded inside `index.html`, so it also works when opened directly, or when uploaded alone to Vercel or Netlify.

**Soil layout**

```text
Sarah-bday/
├── index.html          ← the entire universe, music included
├── README.md           ← this journal
└── assets/
    ├── unzip.svg       ← the opening, in miniature
    ├── stardust.svg    ← the little skies between pages
    └── lotus.jpg       ← a portrait of the specimen
```

**Transplant to GitHub Pages:** open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.

---

## ✂️ The gardener's almanac

*Small cuts, visible changes. All of these live in `index.html`.*

| I wish to… | Look for | Try |
|:--|:--|:--|
| Grow a different flower | `let _s = 20261110` | Any other number |
| Repaint the petals | `const C = {` | Change `crimson`, `pink`, `pale` |
| Change the song | `const SRC` | Your own audio file, or a `data:` link |
| Calm or lift the glow | `@keyframes glowA`, `glowB` | Lower or raise `opacity` |
| Lighten the load | `const DN` | Fewer dust particles |
| Reduce fine detail | `addDetail(...)` | A smaller density, such as `0.35` |
| Repaint the cover | `id="zipOrange"` | New gradient stops |
| Change the share preview | `og:image` | Your own image URL |

---

## 🩺 When the flower is unwell

| Symptom | Likely cause | Remedy |
|:--|:--|:--|
| Black screen after opening | WebGL unavailable | Enable hardware acceleration or try another browser |
| No music | Browser blocked audio or could not decode it | Tap the zipper again, or try another browser |
| Slow or warm phone | Over a million points are a lot of petals | Lower `DN` and the detail density |
| Old preview image when sharing | Social platforms cache previews | Refresh it with Facebook's Sharing Debugger |

---

<div align="center"><img src="assets/stardust.svg" width="720" alt=""></div>

## ✉️ Found among the roots

<details>
<summary><b>A folded letter. Open carefully.</b></summary>
<br>

> Dear visitor,
>
> Real lotuses rise from mud, open at dawn, and close again at night.
> This one asks only for a browser tab.
> Close it whenever you like. The seed remembers the way back.
>
> *— the gardener*

</details>

---

## 🎵 About the music

The page plays a file named `Perfect.mp3`. *Perfect*, belongs to its respective rights holders and is not covered by this project. If you fork or publish this, please use audio you have permission to share.

---

## 💌 Leave a pressed flower

If this made you pause for even a few seconds:

- ⭐ **Star** the repository
- 🌿 **Fork** it and grow your own variety
- 🐛 **Open an issue** if you spot a wilted pixel
- 🤍 **Send it to someone** who deserves a flower that never dies

---

<div align="center">

```text
         .-.
       __| |__
      (__   __)      pressed between these pages
         | |         for whoever scrolls this far
      \  | |  /
       \_| |_/
         |_|
```

**Collected and grown by [akhil-rashed](https://github.com/akhil-rashed)**

*Even the one that wilts was worth drawing.*

<sub>© 2026 akhil-rashed · End of journal entry ✿</sub>

</div>
