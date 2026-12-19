# Anatomický atlas svalů 3D

Interaktivní 3D model lidského těla se svaly a kostrou. Po kliknutí na sval se zobrazí jeho funkce, doporučené silové cviky a fyzioterapie.

**Web:** https://aivos.github.io/anatomie/

- 467 svalů a šlach, 201 kostí, rozdělených do 77 skupin s českým popisem
- Latinské názvy všech svalových částí a kostí
- U hlavních svalů končetin začátek a úpon a cviky při bolesti úponu (tendinopatii)
- U cviků odkazy na YouTube: 82 cviků s ověřeným videem, ostatní s odkazem na vyhledávání
- Poradce „Co tě bolí?“: podle popisu potíže zvýrazní svaly na modelu (na GitHub Pages offline podle klíčových slov, v artefaktu na claude.ai odpovídá Claude)
- Režimy: povrchové svaly, všechny svaly, svaly s průhlednou kostrou, kostra
- Skrytí vybraného svalu odkryje hlubší vrstvu
- Rejstřík a vyhledávání česky i latinsky

## Soubory

- `index.html` – aplikace (three.js z CDN)
- `data.js` – české texty: funkce svalů, cviky, fyzioterapie, mapování 3D dílů na skupiny, názvy kostí
- `models/muscles.glb`, `models/skeleton.glb` – 3D modely

Lokálně spusť přes jednoduchý server (`python3 -m http.server`), ze souboru se modely nenačtou.

## Zdroje a licence 3D dat

- **BodyParts3D**, © The Database Center for Life Science, licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Z-Anatomy** (Gauthier Kervyn), licence [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- Sloučené a zarovnané sítě převzaty z projektu [BodyExplorer](https://github.com/JohanBellander/BodyExplorer)

Úpravy: svaření vrcholů, odstranění aponeuróz šikmých a příčného břišního svalu v místě přímého svalu břišního (aby byl vidět), zjednodušení sítí (meshoptimizer) a kvantizace (KHR_mesh_quantization). Upravené modely v `models/` se šíří pod licencí CC BY-SA 4.0.

Doporučení jsou obecná a nenahrazují vyšetření lékařem ani fyzioterapeutem.
