# Grinčo trukdis Nr. 6: Pėdsakai ant ledo

Grinčas perėjo užšalusį ežerą ir paliko pėdsakus. **Saugu eiti tik žaliais pėdsakais** – kitur ledas sutrūkinėja ir lūžta.
Reikia pernešti dovaną nuo kairiojo kranto (STARTAS) iki dešiniojo (TIKSLAS).

## Paleidimas
Atsidaryk `index.html` naršyklėje – nieko diegti nereikia.
GitHub Pages: *Settings → Pages → Deploy from branch → main / root*.

## Valdymas
| Veiksmas | Klavišai |
|---|---|
| Eiti | rodyklės arba WASD, ekrano mygtukai, paspaudimas ant gretimo langelio |
| Nupūsti sniegą (3 lygyje) | H |
| Tęsti / pradėti | Enter |

## Taisyklės
- Žalias pėdsakas = tvirtas ledas.
- Mėlyni, violetiniai ir pilki pėdsakai – Grinčo apgaulė. Ledas be pėdsakų irgi lūžta.
- Užlipus ant netinkamo langelio ledas traška 0,6 s, tada lūžta: prarandi gyvybę ir grįžti į startą. Eketė lieka atvira.
- 3 gyvybės. Jas praradus ežeras sugeneruojamas iš naujo.

## Lygiai
1. **Ramus ledas** – 3 apgaulingos atšakos.
2. **Painūs pėdsakai** – 7 atšakos.
3. **Pūga** – 9 atšakos, po 5 s pėdsakus užpusto. 2 kartus galima nupūsti sniegą (2 s).

## Kaip veikia kodas
- `buildLake()` – kiekvieną kartą sugeneruoja naują ežerą: atsitiktinį žalią kelią iš kairės į dešinę ir apgaulingas atšakas kitomis spalvomis.
- Kiekvienas langelis turi `safe` (ar ledas laiko) ir `foot` (pėdsako spalva ir kryptis).
- `onArrive()` – pagrindinė taisyklė: jei langelis ne krantas ir ne `safe`, ledas pereina į `crack` → `hole`.
- Nustatymai failo viršuje: `COLS`, `ROWS`, `CRACK_TIME`, `LEVELS`, `MAX_LIVES`, spalvos.
- Mygtukas **Rodyti zonas** nuspalvina saugius (žalia) ir lūžtančius (raudona) langelius – patogu testuoti.
