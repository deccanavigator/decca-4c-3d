# Decca 4C chain in 3D

Interactive 3D models of two sites of the Decca Navigator **4C (Spanish) chain** master station in Ourense, Galicia, Spain:

| Model | What it shows |
|---|---|
| [**San Xoán de Río**](san-xoan/) | The master station that operated from 1969 to 1995 at Senreiro, San Xoán de Río: the 110 m lattice main mast with its guys, top-loading guys and 88-radial ground system, the three 55 m masts carrying the standby aerial, the tuning huts, the control and transmitter building, the staff housing and the perimeter fence. Switch between the station in service (1980-86) and the site today. |
| [**How the main mast went up**](construction/) | A step-by-step recreation of how the San Xoán de Río main mast would have been erected with a gin pole, on the real terrain: setting out, foundations, the 88-radial ground system, the tuning hut, the insulated foot, 28 sections hoisted one by one with pauses to hang and tension each guy level while two theodolites check the mast is plumb, then the top, the top-loading guys, the umbrella and the gin pole coming down. A timeline bar plays it or jumps between phases. There is no record of how San Xoán was actually built; section length, gin pole and temporary guys are assumptions. |
| [**Cabeza de Manzaneda**](manzaneda/) | A reconstruction of the earlier, abandoned master station site near the 1,778 m summit of Cabeza de Manzaneda, where two identical sets of guy anchors are visible in a 1968 aerial photo. Includes the story of Decca engineer David Smy, who died in a blizzard on the mountain in November 1964. |

Live site (GitHub Pages): https://deccanavigator.github.io/decca-4c-3d/

Each page runs in any modern browser with WebGL. Drag to rotate, right-click or two fingers to pan, wheel or pinch to zoom. Click any point to make it the centre of rotation. *At ground level* puts you on foot: drag to look around (up the masts too), click the ground to walk there, or use W A S D / arrow keys. Layers (masts, guys, ground system, buildings, fence, labels), terrain relief scale and preset views are in the left panel.

## Related

- [**Decca Navigator Mk 12 emulator**](https://deccanavigator.github.io/decca-mk12-emulator/): a virtual Mk 12 receiver with decometers and lane identification, set on the 4C (Spanish) chain off the Galician coast ([source](https://github.com/deccanavigator/decca-mk12-emulator)).

## How the models were built

- **Positions** of masts, guy anchors, huts, buildings and the fence were measured on georeferenced orthophotos: the 1980-86 Interministerial flight (Xunta de Galicia) for San Xoán de Río, and frames of the 1968 Series C flight for Manzaneda, registered on modern imagery.
- **Mast design** follows the 1963 article on the chain in *Revista de Obras Públicas* (August 1963): 110 m main mast on a base insulator, three lines of mechanical guys with anchors at 20, 40, 60 and 80 m, six top-loading guys anchored at 90 m, and 88 buried ground radials of 90 m.
- **Appearance** of the San Xoán de Río station (lattice main mast, tubular secondary masts with arrow-shaped finials, buildings, fence) comes from period photos of the station in service.
- **Terrain** is the IGN 5 m digital elevation model, with a wider 2.4 km surround, draped with the 2023 PNOA orthophoto.

Masts, distances and terrain are at true scale in metres. The default relief setting halves the terrain heights; choose *True (DEM)* for full scale.

### What is approximate

- Guy attachment heights on the 55 m masts and the exact standby aerial feed.
- Building heights (estimated from shadows) and some building details.
- At Manzaneda, everything above ground is a reconstruction: there are no known photos of the masts standing there. Colours, hut shapes and the standby aerial wire are assumed, and a few missing anchors were filled in at the usual distance.

## Files

```
index.html            landing page
san-xoan/             San Xoán de Río model
manzaneda/            Cabeza de Manzaneda model
construction/         mast erection model (uses the San Xoán terrain and imagery)
  index.html          the page (three.js r128 from jsDelivr)
  terrain.json        800 m detailed terrain grid (5 m DEM, heights in decimetres)
  outer.json          2.4 km surrounding terrain grid
  t2023.jpg           2023 PNOA orthophoto of the detailed area
  tbig.jpg            reduced orthophoto of the surroundings
```

## Data sources and credits

- Orthophotos: PNOA 2023, © Instituto Geográfico Nacional (IGN), CC BY 4.0 (scne.es). 1980-86 Interministerial flight, Xunta de Galicia (IDEG). 1968 Series C flight, Centro Cartográfico y Fotográfico del Ejército del Aire (CECAF), via Fototeca Digital (IGN).
- Elevation: MDT05, © Instituto Geográfico Nacional (IGN), CC BY 4.0.
- Fernández Casado, E. *Revista de Obras Públicas*, August 1963, pp. 521–528 (Decca chain design, Marconi Española).
- 1964 accident: Hertford Mercury and Reformer, 4 December 1964; ABC (Madrid), 3 December 1964; Yorkshire Post, 2 December 1964; Evening News (London), Aberdeen Press and Journal, Hartlepool Northern Daily Mail and other British papers, 1–4 December 1964 (Reuter, B.U.P.), via the British Newspaper Archive.
- Spanish Wikipedia, "Manzaneda (estación de esquí)", for the abandonment of the summit site.
- Weather in late November 1964: ERA5 reanalysis, Copernicus Climate Change Service (C3S), via Open-Meteo.
- 3D rendering: [three.js](https://threejs.org/) (MIT).

## Licence

Code: MIT, see [LICENSE](LICENSE). Imagery and elevation data remain under their original licences listed above.
