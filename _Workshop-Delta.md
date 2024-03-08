by SITA John & CHEN Jeremy
# Web Maps Basics

<img width="400" alt="240227_Map01" src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/70067477/3e10732a-2458-4c80-a01d-f08386fed49f">
&nbsp;&nbsp;
<img width="340" alt="Monochrome-1706668548667_crop" src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/70067477/4515aee8-2a32-4f3f-8e43-1fcfb0101613">


## Rationale & Intended Outcomes
This workshop empowers participants with foundational skills in creating interactive web maps using Mapbox Studio and Mapbox GL JS. Through hands-on experience in custom map design and integration into web pages, students gain a deeper understanding of map interactivity and data visualization. Motivated by the increasing demand for web mapping across industries, the workshop equips participants with essential tools to leverage geo-spatial data in their projects. 

The rationale behind this workshop extends beyond mere skill acquisition; it is about understanding the transformative role of geo-spatial data in the digital age. As we delve into the realms of machine learning and artificial intelligence, the ability to visualize and manipulate geo-spatial information becomes crucial.

For architects and designers, the integration of machine learning with geo-spatial data opens up new areas for exploration. It allows for the creation of intelligent systems that can analyze spatial patterns, predict urban development trends, and even simulate the impact of design decisions on the environment and human behavior. After this workshop, students would be taking the first step towards building such applications, which can significantly enhance their workflow and designs, and contribute to unique views of urban planning.




## Resources
1. [Node.js](https://nodejs.org/en)
2. [Visual Studio Code](https://code.visualstudio.com/)
3. [Mapbox](https://www.mapbox.com/)
4. [Mapbox GL JS examples](https://docs.mapbox.com/mapbox-gl-js/example/)
5. [What is a web map?](https://www.mapbox.com/insights/web-maps)


## Preparatory Steps
1. Node.js installed 
2. Visual Studio Code installed
3. Create a Mapbox account



## Walkthrough
### I. Map Style Creation
1. [Mapbox](https://www.mapbox.com/) Dashboard -> Studio
<br>
<img width="800" alt="01_dashboard_annotation" src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/70067477/fce5ca35-7a82-4143-8b1a-b0f29d942e18">

2. Create new style
<img width="1000" alt="02_studio_anno" src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/70067477/36c55c5a-d910-416b-86fd-3f3e00c699a1">
<br>

3. Choose a template <br>
<img width="600" alt="03_create_new_style_anno" src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/70067477/fab234db-4d5a-4c05-8f63-6c70430f38a8">
<img width="600" alt="04_choose_template_anno" src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/70067477/0af42a8d-9c96-48e8-9475-6e839d439190">
<br>
<br>

4. Design your own map <br>

<b>(1) Customize objects' colors on different layers</b> <br><br>
<img width="500" alt="05_customization01_anno" src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/70067477/ebc1b4e9-1ded-4eb6-b0b1-de5ebf23c1f0"> <br>
<img width="500" alt="05_customization02_anno" src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/70067477/bbb59e13-5b82-439f-b250-ebe6006790cc">
<img width="500" alt="05_customization03_anno" src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/70067477/f31223e9-c2d5-426e-972d-38497d5e6d92"> <br>

<b>(2) Customize the visibility of layers</b> <br><br>
left click on objects that you want to change the visibility -> click on the pop-up menu <br>
-> the layer the objects belong to will be highlighted -> change the visibility <br><br>
<img width="500" alt="05_customization04_text_anno" src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/70067477/712bf75d-1e6c-4970-add6-79156188d324">
<img width="500" alt="05_customization04_text02" src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/70067477/75f9b94d-7045-41d9-ad0a-3057419bc4df"><br><br>

<b>(3) Publish the "style" for future use</b> <br><br>

### II. Interactive Web Maps
<br>
1. Retrieve <code>Style URL</code> and <code>Access token</code> from your map <br>
<img width="800" alt="06_Publish_anno" src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/70067477/c8759227-1973-48b0-9d4e-458b44aec66b">
<img width="800" alt="07_Style_URL_anno" src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/70067477/e8036391-c658-4d33-9013-b666fe075420">
<br><br><br>

2. [Mapbox GL JS examples](https://docs.mapbox.com/mapbox-gl-js/example/) <br>

For the examples below, <br>
> (1) Create a new folder <br>
> (2) Open Visual Studio Code -> File -> Open Folder(the folder you created) -> create a <code>index.html</code> file in the folder<br>
> (3.1) Implement the code in the <code>code box</code> in your <code>index.html</code> file <br>
> (3.2) Use your own <code>Style URL</code> for <YOUR_STYLE_URL> and <code>Access token</code> for <YOUR_TOKEN>
<br>

> reference: [Public Token vs. Secret Token in Mapbox](https://docs.mapbox.com/help/faq/what-is-the-difference-between-a-public-token-and-a-secret-token/) <br><br>

<b>Example1: Add markers to a web map with a symbol layer [(source)](https://docs.mapbox.com/mapbox-gl-js/example/geojson-markers)</b><br>
This example draws points from a GeoJSON collection to a map. <br>

Upon loading, the map uses [loadImage](https://docs.mapbox.com/mapbox-gl-js/api/map/#map#loadimage) to add an image to the application, [addSource](https://docs.mapbox.com/mapbox-gl-js/api/map/#map#addsource) to add a collection of points to the application, and then [addLayer](https://docs.mapbox.com/mapbox-gl-js/api/map/#map#addlayer) to draw the image on the map at each point location. <br>

_In this example, we will visualize the locations of 10 UC campuses using a GeoJSON data generated with ChatGPT._<br>

```javascript
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Add markers to a web map with a symbol layer</title>
<meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no">
<link href="https://api.mapbox.com/mapbox-gl-js/v3.2.0/mapbox-gl.css" rel="stylesheet">
<script src="https://api.mapbox.com/mapbox-gl-js/v3.2.0/mapbox-gl.js"></script>
<style>
body { margin: 0; padding: 0; }
#map { position: absolute; top: 0; bottom: 0; width: 100%; }
</style>
</head>
<body>
<div id="map"></div>
<script>
  mapboxgl.accessToken = 'YOUR_TOKEN';
    const map = new mapboxgl.Map({
        container: 'map',
        // Choose from Mapbox's core styles, or make your own style with Mapbox Studio
        style: 'YOUR_STYLE_URL',
        center: [-120, 36], // starting position [lng, lat]
        zoom: 6 // starting zoom
    });

    map.on('load', () => {
        // Add an image to use as a custom marker
        map.loadImage(
            'https://docs.mapbox.com/mapbox-gl-js/assets/custom_marker.png',
            (error, image) => {
                if (error) throw error;
                map.addImage('custom-marker', image);
                // Add a GeoJSON source with 2 points
                // map.addSource('points', {
                //     'type': 'geojson',
                //     'data': {
                //         'type': 'FeatureCollection',
                //         'features': [
                //             {
                //                 // feature for Mapbox DC
                //                 'type': 'Feature',
                //                 'geometry': {
                //                     'type': 'Point',
                //                     'coordinates': [
                //                         -77.03238901390978, 38.913188059745586
                //                     ]
                //                 },
                //                 'properties': {
                //                     'title': 'Mapbox DC'
                //                 }
                //             },
                //             {
                //                 // feature for Mapbox SF
                //                 'type': 'Feature',
                //                 'geometry': {
                //                     'type': 'Point',
                //                     'coordinates': [-122.414, 37.776]
                //                 },
                //                 'properties': {
                //                     'title': 'Mapbox SF'
                //                 }
                //             }
                //         ]
                //     }
                // });

                // Add a GeoJSON source with 10 points (10 UC Sites generated with ChatGPT)
                map.addSource('points', {
                    'type': 'geojson',
                    'data': {
                        'type': 'FeatureCollection',
                        'features': [
                            {
                                'type': 'Feature',
                                'geometry': {
                                    'type': 'Point',
                                    'coordinates': [-122.2585, 37.8719] // Berkeley
                                },
                                'properties': {
                                    'title': 'UC Berkeley'
                                }
                            },
                            {
                                'type': 'Feature',
                                'geometry': {
                                    'type': 'Point',
                                    'coordinates': [-121.7405, 38.5382] // Davis
                                },
                                'properties': {
                                    'title': 'UC Davis'
                                }
                            },
                            {
                                'type': 'Feature',
                                'geometry': {
                                    'type': 'Point',
                                    'coordinates': [-117.8248, 33.6405] // Irvine
                                },
                                'properties': {
                                    'title': 'UC Irvine'
                                }
                            },
                            {
                                'type': 'Feature',
                                'geometry': {
                                    'type': 'Point',
                                    'coordinates': [-118.4452, 34.0689] // Los Angeles
                                },
                                'properties': {
                                    'title': 'UCLA'
                                }
                            },
                            {
                                'type': 'Feature',
                                'geometry': {
                                    'type': 'Point',
                                    'coordinates': [-120.4358, 37.3665] // Merced
                                },
                                'properties': {
                                    'title': 'UC Merced'
                                }
                            },
                            {
                                'type': 'Feature',
                                'geometry': {
                                    'type': 'Point',
                                    'coordinates': [-117.3316, 33.9731] // Riverside
                                },
                                'properties': {
                                    'title': 'UC Riverside'
                                }
                            },
                            {
                                'type': 'Feature',
                                'geometry': {
                                    'type': 'Point',
                                    'coordinates': [-117.1611, 32.8801] // San Diego
                                },
                                'properties': {
                                    'title': 'UC San Diego'
                                }
                            },
                            {
                                'type': 'Feature',
                                'geometry': {
                                    'type': 'Point',
                                    'coordinates': [-122.4566, 37.7749] // San Francisco
                                },
                                'properties': {
                                    'title': 'UC San Francisco'
                                }
                            },
                            {
                                'type': 'Feature',
                                'geometry': {
                                    'type': 'Point',
                                    'coordinates': [-119.8436, 34.414] // Santa Barbara
                                },
                                'properties': {
                                    'title': 'UC Santa Barbara'
                                }
                            },
                            {
                                'type': 'Feature',
                                'geometry': {
                                    'type': 'Point',
                                    'coordinates': [-122.064, 36.9741] // Santa Cruz
                                },
                                'properties': {
                                    'title': 'UC Santa Cruz'
                                }
                            }
                        ]
                    }
                });
                
                
                // Add a symbol layer
                map.addLayer({
                    'id': 'points',
                    'type': 'symbol',
                    'source': 'points',
                    'layout': {
                        'icon-image': 'custom-marker',
                        // get the title name from the source's "title" property
                        'text-field': ['get', 'title'],
                        'text-font': [
                            'Open Sans Semibold',
                            'Arial Unicode MS Bold'
                        ],
                        'text-offset': [0, 1.25],
                        'text-anchor': 'top'
                    },
                    'paint': {
                        'text-color': 'magenta' //text color
                    }

                });
            }
        );
    });
</script>

</body>
</html>

```
<img width="800" alt="Ex01" src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/70067477/a82178bf-e40f-4147-8b3e-c305a38e873a">
<img width="800" alt="Ex02" src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/70067477/749e33a5-c9a3-4a84-bbc6-191a5834c930">
<img width="800" alt="Ex03" src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/70067477/787abe60-e935-4cfb-a588-4a44b01b565d">

<br>
<br>

<b>Example2: Add an icon to the map [(source)](https://docs.mapbox.com/mapbox-gl-js/example/add-image/)</b><br>
This example uses an image from an external URL to visualize a point feature on the map. <br>

Upon loading, the map uses [loadImage](https://docs.mapbox.com/mapbox-gl-js/api/map/#map#loadimage) to load the image from an external domain, [addImage](https://docs.mapbox.com/mapbox-gl-js/api/map/#map#addimage) to add the image to the style as an icon, [addSource](https://docs.mapbox.com/mapbox-gl-js/api/map/#map#addsource) to add a data source containing one point feature, and [addLayer](https://docs.mapbox.com/mapbox-gl-js/api/map/#map#addlayer) to create a new [symbol layer](https://docs.mapbox.com/style-spec/reference/layers/#symbol) that uses the icon to represent the point data and instructs the client to draw the image for each point in the data source. <br>

In this example, we will visualize the location of UC Berkeley Campus with "Cal". <br>

```javascript
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Display a map on a webpage</title>
<meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no">
<link href="https://api.mapbox.com/mapbox-gl-js/v3.1.2/mapbox-gl.css" rel="stylesheet">
<script src="https://api.mapbox.com/mapbox-gl-js/v3.1.2/mapbox-gl.js"></script>
<style>
body { margin: 0; padding: 0; }
#map { position: absolute; top: 0; bottom: 0; width: 100%; }
</style>
</head>
<body>
<div id="map"></div>
<script>
  mapboxgl.accessToken = 'YOUR_TOKEN';

  // console.log('Before creating the map');

  const map = new mapboxgl.Map({
    container: 'map',
    style: 'YOUR_STYLE_URL',
    center: [-122, 37.7], // starting position [lng, lat]
    zoom: 10 // starting zoom
  })

  map.on('load', () => {
    // Load an image from an external URL.
    map.loadImage(
        'https://upload.wikimedia.org/wikipedia/commons/0/03/Cal_logo.png',
        (error, image) => {
            if (error) throw error;

            // Add the image to the map style.
            map.addImage('Cal', image);

            // Add a data source containing one point feature.
            map.addSource('point', {
                'type': 'geojson',
                'data': {
                    'type': 'FeatureCollection',
                    'features': [
                        {
                            'type': 'Feature',
                            'geometry': {
                                'type': 'Point',
                                'coordinates': [-122.25, 37.87]
                            }
                        }
                    ]
                }
            });

            // Add a layer to use the image to represent the data.
            map.addLayer({
                'id': 'points',
                'type': 'symbol',
                'source': 'point', // reference the data source
                'layout': {
                    'icon-image': 'Cal', // reference the image
                    'icon-size': 0.25
                }
            });
        }
    );
  
});
</script>

</body>
</html>
```

<br>
<br>
<img width="1000" src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/70067477/4f8664e6-d139-4de9-9b67-bebc41b423a9">


# Problem Set
This problem set will guide you through the process of designing a custom map style using Mapbox Studio, embedding this map into a webpage, and adding interactive features using Mapbox GL JS. The goal is to apply the concepts learned in the workshop to create a web map that not only visually appeals but also provides interactive user engagement.


## Learning Objectives & Outcomes
<b>1. Mapbox Studio Exploration:</b> Familiarize yourself with the Mapbox Studio interface, understanding its features and tools to create a visually appealing map. <br>
<b>2. Map Style Creation:</b> Develop a custom map style that incorporates at least three distinct layers. You will demonstrate your ability to manipulate colors and icons to differentiate these layers, enhancing the map's readability and aesthetic appeal. <br>
<b>3. Embedding Map in a Web Page:</b> Learn how to integrate your custom map into a simple HTML web page, ensuring the map is displayed correctly and interacts seamlessly with web technologies.<br>
<b>4. Interactive Feature Implementation:</b> Enhance your map with at least one interactive feature, such as zoom controls, map rotation, or layer toggling. This will provide hands-on experience with Mapbox GL JS, improving your skills in creating dynamic and interactive web maps.<br>

## Deliverables

1. A screenshot of your custom map style from Mapbox Studio, showcasing the use of multiple layers, colors, and icons.<br>
2. Screenshots of your web page embedding the custom map, complete with code snippets and a demonstration of the interactive feature(s) implemented.<br>

## Guidelines
> The problem set consists of completing the rest of the workshop by following the instructions above. By the end, you should be able to design and interact with your own custom web map style using Mapbox.

> Follow part 1 to design, customize, and publish your own web map using Mapbox. After finishing this part, you should have a custom map that uses a template, variation, objects, and layers.

> Take a screenshot of the map you publish in this part.

> Follow part 2 to create an interactive web map with custom inputs.

> Take a second screenshot that shows the implementation of interactive markers and symbols that were inputted into your custom map.

> You can either put everything in one screenshot or take two screenshots and merge them into a single PDF/jpg/PNG document for submission.

## Rubric
Projects will be evaluated based on completeness, creativity, design, and technical implementation. A score of 6/10 represents work that meets the minimum requirements on time, while a score of 10/10 is reserved for exceptional work that exceeds expectations in creativity and technical prowess.<br><br>
<b>Evaluation Criteria:<b>
1. Completeness: All deliverables are included and adequately documented. (0-10)<br>
2. Creativity and Design: The originality of the custom map style. (0-10)<br>
3. Technical Skill: Effective use of Mapbox Studio and Mapbox GL JS to create and integrate the map. (0-10)<br>



