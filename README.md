# TO7FA STORE

Premium decorative wall art store for Morocco.
Slogan: **Transform Your Walls Into Art.**

Had lversion khdama bohdha: shop, collections, produit, taille + cadre,
panier, coupon, checkout Cash on Delivery, suivi commande, w Admin
(produits, commandes, clients, coupons, newsletter, analytics).

## Kifach tkhdmo f PC dyalek

1. Installi **Node.js LTS** mn nodejs.org (ila ma3ndekch).
2. Fk ZIP, w dkhol l dossier `TO7FA-STORE`.
3. F terminal ktb:

```bash
npm install
npm run dev
```

4. Hll lien li ghadi yban lik, ghaliban: `http://localhost:5173`

## Kifach tnchro (hosting)

```bash
npm run build
```

Ghadi ytssawb dossier `dist`. Tqdr tnchro f **Vercel**, **Netlify**
wla **Cloudflare Pages** b had settings:

- Build command: `npm run build`
- Output folder: `dist`

## Fin tbdl lhwaij

- **Produits w atmina**: `src/App.tsx`, qlb 3la `SEED_PRODUCTS`
- **Tsawer**: `src/assets/` (hero, abstract, modern, luxury, nature,
  islamic, minimalist, triptych, zellige)
- **Thaman livraison b mdina**: `src/App.tsx`, qlb 3la `SHIPPING`
- **Tailles w cadres**: `src/App.tsx`, qlb 3la `SIZES` w `FRAMES`
- **Coupon**: mn Admin, wla code `TO7FA10` = -10%
- **Alwan w design**: `src/index.css`

## Mohim: hdoud had lversion

- Data (produits, panier, commandes...) katthfd f **localStorage**
  dyal navigateur. Ya3ni commande mn telephone dyal client
  **ma ghadich tban** f Admin dyal PC akhr.
- **Admin maftouh**, ma fihch login. Ma tpartagich lien Admin m3a clients.
- **Paiement en ligne ma kaynch**. Ghir Cash on Delivery w virement
  (coordonnees kayt2kdo mn b3d lcommande).
- Bach twli version bi3 haqiqiya b data mchtarka bin kolchi,
  khass backend: **Supabase + Auth + RLS**. Lplan kayn f
  `docs/SUPABASE-PLAN.md`.

## Reset data dyal التجربة

F navigateur, hll Console w ktb:

```js
localStorage.removeItem("to7fa-store-db-v1")
```

Mn b3d refreshi page, ghadi yrj3o produits dyal lbedya.

## Structure

```text
TO7FA-STORE/
  index.html
  package.json
  src/
    App.tsx        <- lstore kamel: shop + checkout + admin
    index.css      <- alwan w fonts
    main.tsx
    assets/        <- 9 tsawer
  public/
    favicon.svg
  docs/
    SUPABASE-PLAN.md
```
