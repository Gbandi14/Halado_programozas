# Vizuális hűtőtartalom-elemző és AI recept-asszisztens

Egyetlen hűtőfotóból automatikusan felismeri a meglévő alapanyagokat (2D befoglaló kerettel), receptet ír belőlük, majd előnézeti képet generál a kész ételről.

**Csapat:** Ács András (DT5E4P), Szegletes Dávid (SZPBUQ)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1QJ0-q91BnyeDeNYWFKo-2NcbMq7GxxV-?authuser=1#scrollTo=Xdhycx_0h_sQ)

## A probléma

A hűtőben részben takart, különböző polcokon lévő alapanyagok kézi áttekintése lassú, ami felesleges vásárláshoz és élelmiszerpazarláshoz vezet.

## Működés

Három lépés, mindegyik kimenete a következő bemenete:

| # | Szerepkör | Modell | Feladat |
|---|-----------|--------|---------|
| 1 | VLM | `Qwen/Qwen3-VL-4B-Instruct` | Alapanyagok detektálása (név + bbox), kivágásos önellenőrzés |
| 2 | LLM | `Qwen/Qwen3-4B-Instruct-2507` | Recept írása, képgeneráló prompt készítése |
| 3 | T2I | `stabilityai/sdxl-turbo` + `madebyollin/sdxl-vae-fp16-fix` | Ételkép generálása (512×512, 4 lépés) |

A T4 GPU-n (~16 GB VRAM) egyszerre csak egy modell fér el, ezért a notebook váltáskor törli az előzőt és üríti a cache-t (`use_model`, `free_gpu`).

### Megoldások

- **Dinamikus VRAM-kezelés**: egyszerre egy modell van a GPU-n.
- **Átfedő csempézés**: teljes kép (1024 px) + 2×2-es, 20%-os átfedésű rács, hogy a kis tárgyak is megmaradjanak (`make_tiles`).
- **Hibatűrő JSON-mentés**: a tokenlimitnél megszakadt VLM-kimenetből reguláris kifejezéssel menti a kész objektumokat (`parse_boxes`).
- **Határmetszés-összevonás**: a csempeszélen kettévágott tárgyakat és a duplikátumokat egyesíti (`merge`).
- **Logit-alapú önellenőrzés**: a kivágásokra adott Yes/No token logitokból számol valószínűséget (`0.75 × verify + 0.25 × agreement`, küszöb: 0.40).

## Futtatás

### Google Colab (ajánlott)

1. Nyissa meg a notebookot a fenti Colab-gombbal.
2. Runtime → Change runtime type → **T4 GPU**.
3. (Opcionális) Colab *Secrets*-ben add meg a `HF_TOKEN`-t a gyorsabb letöltéshez.
4. Futtassa sorban a cellákat; a kép feltöltésénél válasszon egy hűtőfotót.

### Lokálisan

```bash
git clone https://github.com/FELHASZNALO/REPO_NEVE.git
cd REPO_NEVE
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab notebooks/huto_recept_ai.ipynb
```

Megjegyzés: a notebook kép-feltöltő cellája `google.colab`-ot használ, lokális futtatásnál ezt egy fájlbetöltésre kell cserélni.

### Beállítások

A notebook 2. cellájában: `SERVINGS` (adagszám), `RECIPE_WISH` (kívánság), `MIN_CONFIDENCE`, `T2I_STEPS`, `SEED` stb.

### Kimenetek

`detektalas.jpg`, `alapanyagok.json`, `recept.json`, `etel_1.jpg`

## Eredmények és korlátok

- A csempézés látványosan javította a kis tételek (citrom, üvegek) visszahívását, az önellenőrzés kiszűrte a téves találatokat.
- Futásidő: a szekvenciális modellváltás miatt nem valós idejű. A példafuttatáson a detektálás 657 mp, a receptírás 59 mp, a képgenerálás 47 mp volt (modellbetöltéssel együtt).
- Alacsony felbontásnál az apró feliratok nehezen olvashatók, a takart elemek nem látszanak.
- Az SDXL-Turbo kimenete gyors előnézet, kevésbé részletgazdag.

![Felismert alapanyagok](pelda.png)

## Munkamegosztás

| Csapattag | Munka elosztás |
|-----------|-----------|
| Ács András | Rendszer felépítésének tervezése, alapanyag-felismerő és szűrő rész, receptíró rész: Qwen3-4B beépítése |
| Szegletes Dávid | Ételképgeneráló rész, tesztképek gyűjtése, keretek kirajzolása, dokumentáció, promptok, rövid ételleírás a képgeneráláshoz |

## Repo felépítése

```
.
├── notebooks/huto_recept_ai.ipynb   
├── docs/
│   ├── projektdokumentacio.docx     # Projektdokumentáció
│   └── AI_HASZNALAT.md              # MI-eszközök használatának dokumentációja
├── results/                         # képek
│   └── kepek
├── test images
│   └── kepek
└── README.md
```

## Felhasznált technológiák

PyTorch, Hugging Face Transformers / Diffusers / Accelerate / Hub, Pillow, pandas, Matplotlib, Google Colab.
