# Restart Life - Vertical Video

HyperFrames asosida yaratilgan 1920x1080 formatdagi animatsion video loyihasi.

## 🚀 Ishga tushirish

```bash
npm run dev          # preview (foydalanuvchi tomonidan)
npx hyperframes preview --background  # agent-safe persistent Studio preview
npm run check        # lint + runtime + layout + motion + contrast
npm run render       # MP4 ga render qilish
npm run share        # video ulashish
```

## 📁 Loyiha strukturası

- `index.html` — asosiy composition (root timeline)
- `compositions/` — sub-compositions
- `assets/` — media fayllar
- `meta.json` — loyiha metadata
- `hyperframes.json` — HyperFrames konfiguratsiyasi

## 🎬 Qo'llanma

- `npx hyperframes docs <topic>` — hujjatlar (data-attributes, gsap, compositions, rendering, examples, troubleshooting)
- `npx hyperframes snapshot --at 1,3,5` — ko'rsatilgan soniyalarda PNG frame olish

## 📝 Linting

Har qanday o'zgarishdan keyin:
```bash
npm run check
```

## 📄 Litsenziya

MIT License - batafsil ma'lumot uchun LICENSE faylini ko'ring.
