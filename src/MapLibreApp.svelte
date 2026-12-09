<script>
	import { onMount } from 'svelte'
	import maplibregl from "maplibre-gl";
	import notScarborough from "./data/notScarborough.geo.json"
	import bikeRoutes from "./data/bikeRoutes.geo.json"
	import futureTransit from "./data/futureTransit.geo.json"
	import futureTransitStations from "./data/futureTransitStations.geo.json"
	import greenwayNetwork from "./data/greenwayNetwork.geo.json"
	import Info from "./lib/Info.svelte";

	let map;

	let pageWidth;
	
	const maxBounds = [
		[-79.56371, 43.56172], // SW coords
		[-79.04763, 44.03074] // NE coords
	];

	const scarBounds = [
		[-79.30, 43.66], // SW coords
		[-79.10, 43.78] // NE coords
	]
	
	onMount(() => {

		greenwayNetwork.features = greenwayNetwork.features.filter(d => d.properties.interim === 0);

		const greenwayNetworkDash = JSON.parse(JSON.stringify(greenwayNetwork));
		
		greenwayNetworkDash.features = greenwayNetworkDash.features.filter(d => d.properties.proposed === 1);

		const clamp = (v, min, max) => Math.min(Math.max(v, min), max);
		const [[west, south], [east, north]] = maxBounds;

		// Translate Shortbread `streets` features into the Mapbox Streets road
		// "class" values the original style was written against, so the
		// filters/paint below can mirror the Mapbox style.
		const roadClass = [
			'case',
			['==', ['get', 'link'], true], ['concat', ['get', 'kind'], '_link'],
			['match', ['get', 'kind'],
				['residential', 'unclassified', 'living_street'], 'street',
				'pedestrian', 'street_limited',
				['get', 'kind']
			]
		];
		const roadIn = (classes) => ['match', roadClass, classes, true, false];
		const lightRoad = ['primary_link', 'secondary_link', 'tertiary_link', 'street', 'street_limited', 'service', 'track'];
		const roadColor = ['match', roadClass, lightRoad, 'hsl(0, 8%, 89%)', 'hsl(0, 8%, 92%)'];

		map = new maplibregl.Map({
			container: 'map',
			style: {
			version: 8,
			projection: { type: 'globe' },
			glyphs: 'https://schoolofcities.github.io/fonts/fonts/{fontstack}/{range}.pbf',
			sources: {
				osm: {
					type: 'vector',
					tiles: ['https://vector.openstreetmap.org/shortbread_v1/{z}/{x}/{y}.mvt'],
					maxzoom: 14,
				}
			},
			layers: [
				{
					id: 'background',
					type: 'background',
					paint: {
						'background-color': '#fff'
					}
				},
				{
					id: 'parks',
					type: 'fill',
					source: 'osm',
					'source-layer': 'land',
					filter: ['match', ['get', 'kind'],
						['park', 'forest', 'grass', 'meadow', 'scrub', 'heath', 'cemetery', 'farmland',
						 'village_green', 'recreation_ground', 'golf_course', 'garden', 'playground'],
						true, false],
					paint: {
						'fill-color': '#ecf5db'
					}
				},
				{
					id: 'light-green',
					type: 'fill',
					source: 'osm',
					'source-layer': 'land',
					filter: ['match', ['get', 'kind'],
						['brownfield', 'greenfield', 'quarry', 'landfill', 'construction', 'basin','orchard',
						'vineyard','allotments','farmyard','farm','wetland','marsh','mud','sand'],
						true, false],
					paint: {
						'fill-color': '#F4F8EB'
					}
				},
				{
					id: 'water',
					type: 'fill',
					source: 'osm',
					'source-layer': 'water_polygons',
					paint: {
						'fill-color': '#D5EDF6'
					}
				},
				{
					id: 'ocean',
					type: 'fill',
					source: 'osm',
					'source-layer': 'ocean',
					paint: {
						'fill-color': '#EEF8FB'
					}
				},
				{
					// Smaller roads (service roads, driveways, lanes, tracks,
					// ramps/slip roads, pedestrian ways) drawn thinner than the
					// regular street network, at every zoom the map allows.
					id: 'minor-streets',
					type: 'line',
					source: 'osm',
					'source-layer': 'streets',
					minzoom: 10,
					filter: ['all',
						roadIn(['service', 'track', 'street_limited', 'secondary_link', 'tertiary_link', 'busway']),
						['!=', ['get', 'tunnel'], true]
					],
					layout: {
						'line-cap': 'round',
						'line-join': 'round'
					},
					paint: {
						'line-width': ['interpolate', ['exponential', 1.5], ['zoom'],
							10, 0.2,
							13, 0.6,
							18, 6
						],
						'line-color': 'hsl(0, 8%, 90%)'
					}
				},
				{
					id: 'streets',
					type: 'line',
					source: 'osm',
					'source-layer': 'streets',
					minzoom: 5,
					filter: ['all',
						['step', ['zoom'],
							roadIn(['motorway', 'trunk']),
							6, roadIn(['motorway', 'trunk', 'primary']),
							8, roadIn(['motorway', 'trunk', 'primary', 'secondary']),
							10, roadIn(['motorway', 'motorway_link', 'trunk', 'trunk_link', 'primary', 'secondary', 'tertiary', 'street']),
						],
						['!=', ['get', 'bridge'], true],
						['!=', ['get', 'tunnel'], true]
					],
					layout: {
						'line-cap': ['step', ['zoom'], 'butt', 14, 'round'],
						'line-join': ['step', ['zoom'], 'miter', 14, 'round']
					},
					paint: {
						'line-width': ['interpolate', ['exponential', 1.5], ['zoom'],
							5, ['match', roadClass, ['motorway', 'trunk', 'primary'], 0.75, ['secondary', 'tertiary'], 0.1, 0],
							13, ['match', roadClass, ['motorway', 'trunk', 'primary'], 4, ['secondary', 'tertiary'], 2.5, ['motorway_link', 'trunk_link', 'primary_link', 'street', 'street_limited'], 1, 0.5],
							18, ['match', roadClass, ['motorway', 'trunk', 'primary'], 32, ['secondary', 'tertiary'], 26, ['motorway_link', 'trunk_link', 'primary_link', 'street', 'street_limited'], 18, 10]
						],
						'line-color': roadColor
					}
				},
				{
					id: 'rail',
					type: 'line',
					source: 'osm',
					'source-layer': 'streets',
					filter: ['==', ['get', 'kind'], 'rail'],
					paint: {
						'line-color': ['interpolate', ['linear'], ['zoom'], 0, 'hsl(0, 26%, 83%)', 22, '#dfc8c8'],
						'line-width': 1
					}
				},
				{
					id: 'bridge-simple',
					type: 'line',
					source: 'osm',
					'source-layer': 'streets',
					minzoom: 13,
					filter: ['all',
						['==', ['get', 'bridge'], true],
						['step', ['zoom'],
							roadIn(['motorway', 'trunk']),
							13, roadIn(['motorway', 'motorway_link', 'trunk', 'trunk_link', 'primary', 'secondary', 'tertiary', 'street', 'street_limited', 'primary_link', 'track']),
							14, roadIn(['motorway', 'motorway_link', 'trunk', 'trunk_link', 'primary', 'primary_link', 'secondary', 'secondary_link', 'tertiary', 'tertiary_link', 'street', 'street_limited', 'service', 'track'])
						]
					],
					layout: {
						'line-cap': ['step', ['zoom'], 'butt', 14, 'round']
					},
					paint: {
						'line-width': ['interpolate', ['exponential', 1.5], ['zoom'],
							13, ['match', roadClass, ['motorway', 'trunk', 'primary'], 4, ['secondary', 'tertiary'], 2.5, ['motorway_link', 'trunk_link', 'street', 'street_limited', 'primary_link'], 1, 0.5],
							18, ['match', roadClass, ['motorway', 'trunk', 'primary'], 32, ['secondary', 'tertiary'], 26, ['motorway_link', 'trunk_link', 'street', 'street_limited', 'primary_link'], 18, 12]
						],
						'line-color': roadColor
					}
				},
				{
					id: 'street-labels',
					type: 'symbol',
					source: 'osm',
					'source-layer': 'street_labels',
					minzoom: 12,
					filter: ['step', ['zoom'],
						['match', ['get', 'kind'], ['motorway', 'trunk', 'primary'], true, false],
						11, ['match', ['get', 'kind'], ['motorway', 'trunk', 'primary', 'secondary'], true, false],
						12, ['match', ['get', 'kind'], ['motorway', 'trunk', 'primary', 'secondary', 'tertiary'], true, false],
						13, ['match', ['get', 'kind'], ['motorway', 'trunk', 'primary', 'secondary', 'tertiary', 'residential', 'unclassified', 'living_street', 'pedestrian'], true, false]
					],
					layout: {
						'symbol-placement': 'line',
						'text-field': ['get', 'name'],
						'text-font': ['Open Sans Regular'],
						'text-size': ['interpolate', ['linear'], ['zoom'],
							10, ['match', ['get', 'kind'], ['motorway', 'trunk', 'primary'], 9, 8],
							13.5, ['match', ['get', 'kind'], ['motorway', 'trunk', 'primary', 'secondary'], 12, 10.5]
						],
						'text-max-angle': 30,
						'text-padding': 2,
						'symbol-spacing': 300
					},
					paint: {
						'text-color': 'hsl(0, 0%, 50%)',
						'text-halo-color': '#fff',
						'text-halo-width': 1.25
					}
				},
				// {
				// 	id: 'neighbourhood-labels',
				// 	type: 'symbol',
				// 	source: 'osm',
				// 	'source-layer': 'place_labels',
				// 	filter: ['match', ['get', 'kind'], ['city'], true, false],
				// 	layout: {
				// 		'text-field': ['get', 'name'],
				// 		'text-font': ['Open Sans Bold'],
				// 		'text-size': ['interpolate', ['linear'], ['zoom'], 10, 9, 13.5, 12],
				// 		'text-transform': 'uppercase',
				// 		'text-letter-spacing': 0.1,
				// 		'text-max-width': 7,
				// 		'text-padding': 4
				// 	},
				// 	paint: {
				// 		'text-color': 'hsl(0, 0%, 45%)',
				// 		'text-halo-color': '#fff',
				// 		'text-halo-width': 1.5
				// 	}
				// },
			]
		},
			center: [-79.22, 43.765], 
			zoom: 12,
			maxZoom: 13.5,
			minZoom: 11,
			bearing: -17.7,
			transformConstrain: (lngLat, zoom) => ({
				center: new maplibregl.LngLat(
					clamp(lngLat.lng, west, east),
					clamp(lngLat.lat, south, north)
				),
				zoom: clamp(zoom, 11, 13.5)
			}),
			scrollZoom: true,
			attributionControl: false
		});
		
		map.addControl(new maplibregl.NavigationControl(), 'top-left');

		const scale = new maplibregl.ScaleControl({
			maxWidth: 100,
			unit: 'metric'
			});
		map.addControl(scale, 'bottom-left');

		// adding additional layers from geojson
		map.on('load', function() {

			const layers = map.getStyle().layers;

			// Find the index of the first symbol layer in the map style.
			let firstSymbolId;
			for (const layer of layers) {
				if (layer.type === 'symbol') {
					firstSymbolId = layer.id;
					break;
				}
			}

			map.addSource('notScarborough', {
				'type': 'geojson',
				'data': notScarborough.features[0]
			});

			map.addSource('bikeRoutes', {
				'type': 'geojson',
				'data': bikeRoutes
			});

			map.addSource('futureTransit', {
				'type': 'geojson',
				'data': futureTransit
			});

			map.addSource('futureTransitStations', {
				'type': 'geojson',
				'data': futureTransitStations
			});

			map.addSource('greenwayNetwork', {
				'type': 'geojson',
				'data': greenwayNetwork
			});

			map.addSource('greenwayNetworkDash', {
				'type': 'geojson',
				'data': greenwayNetworkDash
			});

			map.addLayer({
				'id': 'bike',
				'type': 'line',
				'source': 'bikeRoutes',
				'layout': {},
				'paint': {
					'line-color': '#8DBF2E', 
					'line-width': 1
				}
			}, 'rail');

			map.addLayer({
				'id': 'futureTransitStations',
				'type': 'circle',
				'source': 'futureTransitStations',
				'layout': {},
				'paint': {
					'circle-color': '#dfc8c8', 
					'circle-radius': [
						"interpolate",
						["linear"],
						["zoom"],
						8,
						2,
						16,
						10
					]
				}
			}, 'rail');

			map.addLayer({
				'id': 'futureTransit',
				'type': 'line',
				'source': 'futureTransit',
				'layout': {},
				'paint': {
					'line-color': '#dfc8c8', 
					'line-width': 2,
					'line-dasharray': [2,2]
				}
			}, 'rail');

			map.addLayer({
				'id': 'greenwayNetworkHover',
				'type': 'line',
				'source': 'greenwayNetwork',
				'layout': {},
				'paint': {
					'line-color': '#666666', 
					'line-width': 8,
					'line-opacity': 0
				}
			}, 'bridge-simple');

			map.addLayer({
				'id': 'greenwayNetwork',
				'type': 'line',
				'source': 'greenwayNetwork',
				'layout': {},
				'paint': {
					'line-color': [
						'match',
						['get', 'route'],
						'east_highland',
						'#6d9424',
						'west_highland',
						'#00A189',
						'meadoway',
						'#e6bc01',
						'taylor_massey',
						'#df1989',
						'lake_ontario',
						'#325ba8',
						// '#6FC7EA',
						'rouge_park',
						'#be4535',
						'finch',
						'#872698',
						/* other */ '#ccc'
						],
					'line-width': 4					
				}
			}, 'bridge-simple');

			map.addLayer({
				'id': 'greenwayNetworkDash',
				'type': 'line',
				'source': 'greenwayNetworkDash',
				'layout': {},
				'paint': {
					'line-color': '#fff', 
					'line-width': 4,
					'line-dasharray': [0.5,0.5]
				}
			});

			map.addLayer({
				'id': 'nsFill',
				'type': 'fill',
				'source': 'notScarborough',
				'layout': {},
				'paint': {
					'fill-color': '#fff', 
					'fill-opacity': 0.6
				}
			});

			map.addLayer({
				'id': 'nsLine',
				'type': 'line',
				'source': 'notScarborough',
				'layout': {},
				'paint': {
					'line-color': '#0D534D', 
					'line-width': 1,
					'line-dasharray': [4,1],
					'line-opacity':1
				}
			});

		});

		if (pageWidth < 500) {
		map.zoomTo(10)
		} else if (pageWidth < 700) {
		map.zoomTo(10.5)
		} else if (pageWidth < 900) {
		map.zoomTo(11)
		} else if (pageWidth < 1100) {
		map.zoomTo(11.5)
		} else {
		map.zoomTo(11.75)
		}
		
	});
	
</script>


<svelte:head>
	<link rel="preconnect" href="https://fonts.googleapis.com">
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin> 
	<link href="https://fonts.googleapis.com/css2?family=Roboto&display=swap" rel="stylesheet">

	
    <link
      href="https://unpkg.com/maplibre-gl@5.24.1/dist/maplibre-gl.css"
      rel="stylesheet"
    />

	<link href='./assets/style.css' rel='stylesheet' />
</svelte:head>




<main>
	<div id='map-wrapper' class="{pageWidth < 551 ? 'maps-small' : 'maps-big'}" >
		<div id="map" bind:offsetWidth={pageWidth} ></div>
	</div>

	<Info {pageWidth}/>

</main>




<style>
	
	@font-face {
		font-family: TradeGothicBold;
		src: url("./assets/Trade Gothic LT Bold.ttf");
	}
	:root {
		font-family: 'Roboto', sans-serif;
	}

	main {
		margin: auto;
		width: 100%;
		margin-bottom: -15px;
	}

	:global([data-svelte-search]) {
		border: solid 1px lightgrey;
		border-radius: 4px;
		background-color: none;
	}
	:global([data-svelte-search] li) {
		height: 50px;
	}
	:global([data-svelte-search] label) {
		display: none;
	}
	:global([data-svelte-typeahead] mark)  {
		color: #1E3765;
		background-color: #F1C500;
	}
	:global(body) {
		padding: 0px;
		margin: 0px;
		background-color: #fff;
	}

	#map-wrapper {
		margin-top: 0px;
		width: 100%;
		top: 0;
        left: 0;
		position: absolute;
		z-index: -99;
	}

	#map {
		height: 100%;
		width: 100%;
		top: 0;
        left: 0;
		position: absolute;
		z-index: -99;
	}

	.maps-big {
		height: calc(100vh - 0px);
	}

	.maps-small {
		height: calc(100vh - 342px - 0px);
	}

</style>
