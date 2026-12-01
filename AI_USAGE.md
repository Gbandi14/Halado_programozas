## A projektben futó MI-modellek (a rendszer részei)

| Modell | Szerep | Hol használjuk |
|--------|--------|----------------|
| Qwen/Qwen3-VL-4B-Instruct | Alapanyagok detektálása, önellenőrzés | 1. lépés |
| Qwen/Qwen3-4B-Instruct-2507 | Recept és képgeneráló prompt írása | 2. lépés |
| stabilityai/sdxl-turbo + madebyollin/sdxl-vae-fp16-fix | Ételkép generálása | 3. lépés |

Futtatókörnyezet: Google Colab, Tesla T4.
