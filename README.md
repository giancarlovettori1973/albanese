# Italishtja për shqiptarët — A1 → B1

Faqe mësimore statike (vetëm HTML/CSS) për mësimin e gramatikës së italishtes për shqiptarët, nga niveli A1 në B1.

## Përmbajtja

- `index.html` — indeksi: 12 mësime të ndara në tri nivele, me hyrje zanore.
- `lezioni/` — një faqe për çdo mësim: shpjegimi i mësueses (mp3), rregullat shqip, shembuj italisht të përkthyer, 5 ushtrime me zgjidhje që hapen.
- `grammatica/` — 34 faqe gramatike: 12 tema në A1, 9 në A2, 9 në B1 dhe tri faqe fjalori (me zërin e mësueses dhe dërrasën e shkruar: `grammatica/audio/lessico-a1.mp3`, `lessico-a2.mp3`, `lessico-b1.mp3`). Çdo temë: shpjegim me zë shqip dhe shembuj italisht, rregullat shqip, tabela zgjedhimi, pesë shembuj të përkthyer dhe gjashtë ushtrime të zgjidhura. Në faqet e fjalorit fjalët lexohen italisht dhe shpjegohen shqip bosht pas boshti, dhe titulli i çdo boshti shkruhet në dërrasë. Zërat janë në `grammatica/audio/`. Indeksi i tyre: `grammatica/index.html`.
- `assets/` — stili (`style.css`) dhe fotot e mësueses (grua e re pa velo). Në faqen e mësimit ajo lëviz: hap gojën kur flet zëri, dhe dora kalon mes pozicioneve të dërrasës bashkë me rreshtin e shkruar (`gruaja-1-*.jpg` gojë mbyllur, `gruaja-2-*.jpg` gojë hapur, pesë pozicione dore në çdo grup).
- `audio/` — regjistrimet e shpjegimit (shqip + shembuj italisht).

## Publikimi në GitHub Pages

```bash
git init
git add .
git commit -m "Italian L2 course for Albanian speakers (A1-B1)"
git branch -M main
git remote add origin https://github.com/<USER>/<REPO>.git
git push -u origin main
```

Pastaj në depo: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main / (root) → Save**.
Faqja do të jetë në `https://<USER>.github.io/<REPO>/`.

## Ekzekutimi lokal

Hap `index.html` direkt në shfletues, ose:

```bash
python3 -m http.server 8000
# pastaj http://127.0.0.1:8000
```

## Shënime

- Zëri është prodhuar automatikisht nga teksti i mësimit; skedarët në `audio/` mund të zëvendësohen me regjistrime njerëzore me të njëjtat emra.
- Fotot në `assets/` janë imazhe mësimore të prodhuara (grua e re pa velo).
- Lëvizja e mësueses punon në shfletues kur zëri luan: dy foto të njëjta (gojë mbyllur/gojë hapur) ndërrohen, dhe pesë foto të dorës zgjedh skripti atë që përputhet me rreshtin aktual në dërrasë. Të gjitha skedarët janë JPEG të gatshëm, pa asnjë shërbim të jashtëm.
