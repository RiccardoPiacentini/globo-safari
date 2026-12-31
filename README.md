# Il globo di Human Safari

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![three.js](https://img.shields.io/badge/three.js-000000?logo=threedotjs&logoColor=white)
![WebGL](https://img.shields.io/badge/WebGL-990000?logo=webgl&logoColor=white)

Web app che geolocalizza su un globo 3D interattivo i video di viaggio di [Human Safari](https://www.youtube.com/c/HumanSafariChannel) (Nicolò Balini).

**[Demo live](https://RiccardoPiacentini.github.io/globo-safari/)**

> Progetto fan non ufficiale, non affiliato né approvato da Nicolò Balini. Video, titoli e anteprime appartengono ai rispettivi proprietari.

## Funzionalità

- Globo 3D con rotazione, zoom e inerzia
- Marker per paese con conteggio dei video
- Animazione della camera verso il paese selezionato
- Pannello con anteprime e collegamenti a YouTube
- Indice alfabetico dei paesi e sezione "Video da casa"
- Layout responsive per desktop, tablet e smartphone

**Dataset:** 837 video in 113 paesi e territori (dicembre 2026).

## Stack tecnologico

| Ambito | Tecnologia |
|---|---|
| Struttura e stile | HTML5, CSS3 |
| Logica | JavaScript (ES modules) |
| Rendering 3D | three.js (WebGL), OrbitControls |
| Dati geografici | TopoJSON (world-atlas), world-countries |
| Build | Node.js, esbuild |
| Elaborazione dati | Python, yt-dlp |
| Hosting | GitHub Pages |

## Architettura

Applicazione statica, senza backend né database. La build produce un unico `index.html` con codice, stili, texture e dataset incorporati. Le sole risorse richieste a runtime sono le anteprime di YouTube.

- **Globo:** sfera texturizzata con immagine NASA Blue Marble
- **Atmosfera:** `ShaderMaterial` personalizzato con blending additivo
- **Confini:** geometrie `LineSegments` generate da dati TopoJSON
- **Marker:** elementi HTML accessibili, proiettati dallo spazio 3D allo schermo a ogni frame e nascosti quando si trovano oltre l'orizzonte

## Pipeline dei dati

1. Estrazione dei metadati e dei sottotitoli automatici con `yt-dlp`
2. Classificazione semi-automatica per paese, basata su titoli, sottotitoli e cronologia dei viaggi
3. Revisione mirata dei casi ambigui
4. Generazione del dataset e build

Il dataset è statico. La classificazione può contenere errori.

## Esecuzione in locale

Scarica `index.html` e aprilo in un browser con supporto WebGL. Non servono installazioni.

## Contribuire

Per segnalare un abbinamento errato apri una [Issue](../../issues) con il link del video e il paese corretto.

## Crediti

- [three.js](https://threejs.org/) (MIT)
- [three-globe](https://github.com/vasturiano/three-globe), fonte della texture NASA Blue Marble
- [world-atlas](https://github.com/topojson/world-atlas), da dati Natural Earth
- [world-countries](https://github.com/mledoze/countries) (ODbL)

## Autore

**Riccardo Piacentini**, ingegnere informatico
[Instagram](https://www.instagram.com/riccardopiacentini)
