# Sponza in path tracing, WebGL2 per mobile (Unity 6.7, URP)

Demo giocabile di path tracing in screen space con livelli di qualita automatici e un fallback senza raggi (Lite).

**[Apri la demo](https://giuxsaca-arch.github.io/sspt-webgl-demo/)**

![Sponza con sfere luminose](preview.png)

| | Telefono | Computer |
|---|---|---|
| Guardarsi attorno | slide con un dito | tasto sinistro |
| Camminare | slide con due dita | WASD, rotella o tasto destro |
| Lanciare una sfera luminosa | tocco | clic |

I pulsanti in basso cambiano livello, "Clear" toglie le sfere, "Voxel" mostra il mondo a voxel da cui arriva la luce fuori campo (in rosso i blocchi che si stanno aggiornando; in alto quanti sono su 1024). Opzione nell'indirizzo: `?tier=ultra`, `high`, `medium`, `low`, `lite`, `off`.

## Crediti

- Path tracer: basato su [UnitySSPathTracingURP](https://github.com/jiaozi158/UnitySSPathTracingURP) di Jiaozi158 (licenza MIT), con un percorso dedicato a WebGL2 e telefoni.
- Modello Sponza: Frank Meinl, Crytek (2010), dall'atrio di Sponza di Marko Dabrovic, licenza [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Fonte: [McGuire Computer Graphics Archive](https://casual-effects.com/data/). Conversione per Unity: Kristijonas Jalnionis, [Classic-Sponza](https://github.com/Unity-Technologies/Classic-Sponza). Modifiche: texture ridotte e ricompresse, materiali semplificati, pavimento lucidato.
