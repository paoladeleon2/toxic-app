---
theme: parchment
---

## Panel de Control de Emisiones Tóxicas en Puerto Rico 1987-2024
<br>

###### Fuente: https://www.epa.gov/toxics-release-inventory-tri-program/tri-basic-data-calendar-years-1987-present


<!--Librerias-->
## Librerias
```js
import * as L from "npm:leaflet";
```
```js
import * as aq from "npm:arquero";
```
<!--Funcion para leer datos-->
 ## Funcion para leer datos
```js
async function readData(year)
{
  let csvURL = `https://cdat.uprh.edu/~eramos/data/datos_EPA/${year}_pr.csv`; 
  return aq.fromCSV(await fetch(csvURL).then (res => res.text()))
}
```
```js
const datosCrudos = await readData(ano)
```
```js
function selectData(data) {
  return data
    .select( '1. YEAR',
            '4. FACILITY NAME',
            '6. CITY',
            '12. LATITUDE',
            '13. LONGITUDE',
            '23. INDUSTRY SECTOR',
            '37. CHEMICAL')

  .rename( {'1. YEAR': 'YEAR',
            '4. FACILITY NAME': 'FACILITY',
            '6. CITY': 'MUNICIPIO',
            '12. LATITUDE': 'LATITUD',
            '13. LONGITUDE': 'LONGITUD',
            '23. INDUSTRY SECTOR': 'SECTOR_INDUSTRIAL',
            '37. CHEMICAL': 'QUIMICO',})
              
}
```
## Traducir sectores industriales
```js
const traduccionesSectores = {
  "Chemicals": "Químicos",
  "Electric Utilities": "Servicios Eléctricos",
  "Petroleum Bulk Terminals": "Terminales de Petróleo",
  "Food": "Alimentos",
  "Beverages": "Bebidas",
  "Machinery": "Maquinaria",
  "Primary Metals": "Metales Primarios",
  "Transportation Equipment": "Equipo de Transporte",
'Electrical Equipment': 'Equipo Electrico',
'Miscellaneous Manufacturing':	'Manufactura Miscelanea',
'Fabricated Metals':'Metales Fabricados',
'Petroleum'	:'Petroleo',
'Chemical Wholesalers' :	'Mayorista de Productos Quimicos',
'Wood Products'	:'Productos de Madera',
'Paper'	:'Papel',
'Other':	'Otros',
'Hazardous Waste'	:'Residuos Peligrosos',
'Tobacco'	:'Tabaco',
'Plastics and Rubber'	:'Plasticos y Goma',
'Computers and Electronic Products':	'Computadoras y Electronicos'
  
};

// Aplicar la traducción a los datos
const dataTraducida = data.derive({
  SECTOR_INDUSTRIAL: aq.escape(d => traduccionesSectores[d.SECTOR_INDUSTRIAL] || d.SECTOR_INDUSTRIAL)
});
```
<!-- Funcion de histograma-->
## Funcion histograma
```js
function plotHistogram(data, variable, cantidad, width) {
  const dataAgrupada = data
    .groupby(variable)
    .count()
    .orderby(aq.desc('count'))
    .reify()
    .slice(0, 17);

  return Plot.plot({
    width: width,
    height: 250,

    marginTop: 20,
    marginBottom: 50,
    marginLeft: 120, 

    y: { grid: true },
    x: { grid: true },

    title: `Distribución de Emisiones por ${variable}`,

    marks: [
      Plot.barX(dataAgrupada.objects(), {
        x: 'count',
        y: variable,
        fill: variable,
        sort: { y: '-x' },
        insetRight: 10
      }),
      Plot.frame(),
      Plot.axisX({
        label: "FRECUENCIA",
        labelOffset: 30,labelAnchor: "center", labelArrow:null, 
      }),
      Plot.axisY({
        label: variable,
        tickFormat: d => {
          const s = String(d);
          return s.length > 18 ? s.slice(0, 18) + "…" : s;
        }
      })
    ]
  });
}
```

```js
const data = selectData(datosCrudos)
```
<br>

<!-- Funcion para generar mapa-->
## Funcion para generar mapa
```js
function renderMap()
{

  const div = html`<div style="width: 100%; height: 100%; min-height: 500px;"></div>`;

  const mapa = L.map(div).setView([18.2208, -66.5901], zoom);

  let token = 'pk.eyJ1IjoibWVjb2JpIiwiYSI6IjU4YzVlOGQ2YjEzYjE3NTcxOTExZTI2OWY3Y2Y1ZGYxIn0.LUg7xQhGH2uf3zA57szCyw';
  
  let linkMapa = 'https://api.mapbox.com/styles/v1/mapbox/satellite-streets-v12/tiles/512/{z}/{x}/{y}@2x?access_token=';
   

  L.tileLayer(linkMapa + token, {
  attribution: '© Mapbox © OpenStreetMap',
  }).addTo(mapa);

  L.marker([18.2208, -66.5901])
    .addTo(mapa)
    .bindPopup("Puerto Rico");

requestAnimationFrame(() => {
   mapa.invalidateSize();
  });

  invalidation.then(() => mapa.remove());


  const latitud = data._data.LATITUD; 
  const facilidad = data._data.FACILITY; 
  const quimico = data._data.QUIMICO;
  const longitud = data._data.LONGITUD;
  let coordendas = latitud.map((d,i) => [d,longitud[i]]);
  const industrias = data._data.SECTOR_INDUSTRIAL;
  const year = data._data.YEAR;
  const municipio = data._data.MUNICIPIO;

console.log(latitud);
 const coloresIndustria =
{'Chemicals':'red',
'Petroleum Bulk Terminals':	'blue',
'Electric Utilities':	'green',
'Electrical Equipment':	'yellow',
'Food':	'purple',
'Miscellaneous Manufacturing':	'orange',
'Fabricated Metals':'pink',
'Petroleum'	:'brown',
'Chemical Wholesalers' :	'gray',
'Beverages'	:'cyan',
'Machinery':	'magenta',
'Wood Products'	:'lime',
'Primary Metals' :	'indigo',
'Transportation Equipment':	'teal',
'Paper'	:'violet',
'Other':	'turquoise',
'Hazardous Waste'	:'maroon',
'Tobacco'	:'olive',
'Plastics and Rubber'	:'silver',
'Computers and Electronic Products':	'gold'
    }

///marcadores

 const markers = coordendas.map((coords, i) => {
  const industria = industrias[i];      
  const color = coloresIndustria[industria] || "white";

  const marker = L.circleMarker(coords, {
    color: color,
    fillColor: color,
    radius: 8,
    opacity: 1,
    fillOpacity: 0.8,
    weight: 2
  }).addTo(mapa);



      marker.bindPopup(`
    <div style="font-family: Arial; min-width: 200px;">
    <strong>Año:</strong> ${year[i]}<br/>
    <strong>Municipio:</strong> ${municipio[i]}<br/>
    <strong>Nombre de la Facilidad:</strong> ${facilidad[i]}<br/>
    <strong>Sector Industrial:</strong> ${industria}<br/>
    <strong>Químico:</strong> ${quimico[i]}
  </div>
`);

  return marker;
});
// leyenda
const legend = L.control({ position: "topright" });

legend.onAdd = function (map) {
  const ley = L.DomUtil.create("ley", "info legend");

  ley.style.background = "black";
  ley.style.padding = "8px";
  ley.style.border = "1px solid #000000";
  ley.style.borderRadius = "5px";
  ley.style.fontSize = "7px";

  ley.innerHTML += "<strong style ='color:white'>Sectores Industriales</strong><br>";

  // contenido de leyenda
  for (const [industria, color] of Object.entries(coloresIndustria)) {
    ley.innerHTML += `
      <div style="display:flex;color:white; align-items:center; margin:2px 0;">
        <span style="
          display:inline-block;
          width:12px;
          height:12px;
          background:${color};
          margin-right:6px;
          border:1px solid #000;
          font">
        </span>
        ${industria}
      </div>
    `;
  }

  return ley;
};

if (showLegend.includes("Leyenda")) {
  legend.addTo(mapa);
};

  return div

}
```
<!-- Sliders y checkbox-->
## Sliders y checkbox

```js
const ano = view(Inputs.range([1987,2024],{value:10,step:1,label:"Año"}))
```

```js
const zoom = view(Inputs.range([8,15],{value:10,step:1,label:"Zoom"}))
```
```js 
const showLegend = view(Inputs.checkbox(["Leyenda"], {
  value: ["Leyenda"]
}));
```
<!-- Calculo de estadisticas-->
```js

const summary = data.numRows() > 0 ? {
  // Buscar municipio con mas emisiones
  topMuni: data.groupby('MUNICIPIO')
               .count()
               .orderby(aq.desc('count'))
               .object(0), 

  // buscar sector con mas emisiones
  topSector: dataTraducida.groupby('SECTOR_INDUSTRIAL')
                 .count()
                 .orderby(aq.desc('count'))
                 .object(0),

  // contar total de filas de conjunto
  total: data.numRows()
} : { topMuni: {MUNICIPIO: "N/A", count: 0}, topSector: {SECTOR_INDUSTRIAL: "N/A"}, total: 0 };

// porcentage de emisiones por municipio mayor
const porcentaje = summary.total > 0 
  ? ((summary.topMuni.count / summary.total) * 100).toFixed(2) 
  : 0;

```

<!-- Estilos de css para los bloques-->
## Estilos de css para bloques
```js
html`<style>
/* Fondo general inspirado en la imagen */
.observablehq {
  max-width: none !important;
  padding: 0 !important;
  margin: 0 !important;
}

/* Contenedor principal */
.dashboard {
  display: grid !important;
  grid-template-columns: 2fr 1fr; /* Mapa a la izquierda, gráficas a la derecha */
  grid-template-rows: auto;
  gap: 20px;
  padding: 20px;
  height: 80vh;
}

/* Card */
.card-bento {
  background: #f8ece4; 
  border-radius: 15px;
  padding: 20px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.05);
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.map-card {
  grid-column: 1;
  height: 100%;
}

.sidebar {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

/* Títulos y acentos */
h2, h3 {
  color: #a53d3d; /* Rojo óxido de la imagen */
  margin-top: 0;
}

.highlight {
  font-weight: bold;
  font-size: 1.2em;
}

/* Ajuste para que Plot sea transparente y herede el color */
svg {
  background: transparent !important;
}
</style>`
```
<!--- display-->
## Display
```js

const dashboard = html`
<div style="font-family: sans-serif; background-color: #fdf5ef; padding: 20px;">
  
  <div style="display: grid; grid-template-columns: 1fr 2fr 1fr; gap: 15px; margin-bottom: 20px;">
    
    <div class="card-bento" style="text-align: center;">
      <br><h2 style="margin:0; font-size: 2.5rem; color: #a53d3d;">AÑO: ${ano}</h2>
    </div>

    <div class="card-bento">
      <h3 style="margin:0; font-weight: normal;">La mayor cantidad de casos ocurrieron en: 
        <span style="color: #a53d3d; font-weight: bold; text-transform: uppercase;">${summary.topMuni.MUNICIPIO}</span>
      </h3>
      <p style="font-size: 1.2rem;color:#a53d3d; margin: 10px 0 0 0;">
        <b>${summary.topMuni.count}</b> de un total de <b> ${summary.total}</b> para un
        <span style="color: #a53d3d; font-weight: bold;">${porcentaje}%.</span>
      </p>
    </div>

    <div class="card-bento">
      <h3 style="margin:0; font-weight: normal;">Sector Industrial:</h3>
      <p style="color: #a53d3d; font-weight: bold; font-size: 1.4rem; margin-top: 10px;">
        ${summary.topSector.SECTOR_INDUSTRIAL}
      </p>
    </div>
  </div>

  <div style="display: grid; grid-template-columns: 2fr 1.2fr; gap: 20px; height: 600px;">
    
    <div class="card-bento" style="padding: 0; position: relative;">
      ${renderMap()}
    </div>

    <div style="display: flex; flex-direction: column; gap: 20px;">
      <div class="card-bento" style="flex: 1;">
        ${resize((w) => plotHistogram(data, 'MUNICIPIO', 10, w))}
      </div>
      <div class="card-bento" style="flex: 1;">
        ${resize((w) => plotHistogram(data, 'SECTOR_INDUSTRIAL', 10, w))}
      </div>
    </div>

  </div>
</div>`;

display(dashboard);


```

