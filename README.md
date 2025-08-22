# MAPS FOR JSVECTORMAP

This is a collection of vector maps that can be used with [jsVectorMap](https://github.com/themustafaomar/jsvectormap)


## Usage/Examples

To use one map in your project, first of all you need to install jsVectorMap.


### Installing using npm

For production I suggest to install it using npm

```bash
npm install jsvectormap
```


### Include it via CDN

If you prefer you can include jsVectorMap into your project via CDN

```
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/jsvectormap/dist/css/jsvectormap.min.css">
<script src="https://cdn.jsdelivr.net/npm/jsvectormap"></script>
```

Once the jsVectorMap is part of your project, you can add maps with these simple steps

- Copy the vector map to a folder in your project
- Include the vector map into your HTML file

```
<script src="./path/to/your/maps/canada.min.js"></script>
```

- Create a location in your HTML file where the map should be placed

```
<div id="map-canada" class="w-100 h-100"></div>
```

- Place the following script in your HTML to initialise the map

```javascript
document.addEventListener("DOMContentLoaded", function () {
    const map = new jsVectorMap({
        selector: "#map-canada",
        map: "canada",
        backgroundColor: "transparent",
        regionStyle: {
            initial: {
                fill: '#eef6ffff',
                stroke: '#676767',
                strokeWidth: 2,
            },
        },
        zoomOnScroll: false,
        zoomButtons: false
    });
    window.addEventListener("resize", () => {
        map.updateSize();
    });
});
```

- Follow the jsVectorMap [official documentation](https://jvm-docs.vercel.app/docs/installation) to add some flavour to your map