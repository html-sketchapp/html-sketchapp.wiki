Here you can learn how to:
- [Convert single DOM Node to Sketch layers](#convert-single-dom-node-to-sketch-layers)
- [Convert DOM tree to a Sketch page](#convert-dom-tree-to-a-sketch-page)
- [Convert DOM Node to a Sketch symbol](#convert-dom-node-to-a-sketch-symbol)
- [Create Sketch text styles and document colors](#create-sketch-text-styles-and-document-colors)

# Convert single DOM Node to Sketch layers

Grab a single DOM node and convert it into a bunch of Sketch layers.

_Note that this doesn't traverse the DOM so children nodes will not be converted!_

```js
import {Page, nodeToSketchLayers} from '@brainly/html-sketchapp';

// node that we want to extract
const node = document.querySelector('.button');

// Sketch page where our Sketch layers will live
const page = new Page({width: 100, height: 100});

page.setName('DOM Node to Sketch layers');

// each node may be exported as multiple Sketch layers
const layers = nodeToSketchLayers(node);

layers.forEach(layer => page.addLayer(layer));

// our page.asketch.json file that can be imported via Sketch plugin
console.log(page.toJSON());
```

# Convert DOM tree to a Sketch page

Traversing the DOM yourself and calling `nodeToSketchLayers` on each node is possible bot not recommended (there are multiple ways you can do it wrong). You should use `nodeTreeToSketchPage` (and `nodeTreeToSketchGroup`) to do the traversing for you (you'll get nice Sketch groups for free).

```js
import {nodeTreeToSketchPage} from '@brainly/html-sketchapp';

// node that we want to extract
const node = document.body;

// nodeTreeToSketchPage will traverse the DOM tree, call nodeToSketchLayers on each DOM node, and crate a whole Sketch page for you
const page = nodeTreeToSketchPage(node);

page.setName('DOM tree to a Sketch page');

// our page.asketch.json file that can be imported via Sketch plugin
console.log(page.toJSON());
```

# Convert DOM Node to a Sketch symbol

If you are not familiar with Sketch symbols you can read about them [here](https://sketchapp.com/docs/symbols/).

```js
import {Page, SymbolMaster, nodeToSketchLayers} from '@brainly/html-sketchapp';

// node that we want to extract
const node = document.querySelector('.button');

// create a Sketch symbol and give it a name
const symbol = new SymbolMaster({x: 0, y: 0});
symbol.setName('Primary Button');

// each node may be exported as multiple Sketch layers
const layers = nodeToSketchLayers(node);

layers.forEach(layer => symbol.addLayer(layer));

// Sketch page where our Sketch symbol will live
const page = new Page({width: 100, height: 100});

page.setName('DOM Node to a Sketch symbol');

// add symbol to a page
page.addLayer(symbol);

// our page.asketch.json file that can be imported via Sketch plugin
console.log(page.toJSON());
```

# Create Sketch text styles and document colors

You can read about text styles [here](https://www.sketchapp.com/docs/text/text-styles/) and about document colors [here](https://www.sketchapp.com/docs/styling/color/).

```js
import {Document, Text, nodeToSketchLayers} from '@brainly/html-sketchapp';

// document colors and text styles are stored in the Document (and not the Page)
const doc = new Document();

// any CSS compatible format works here
doc.addColor('red');
doc.addColor('#0F0');
doc.addColor('rgb(0,0,255)');

// grab a node from which we want to extract a text style
const textNode = document.querySelector('h1');

// nodeToSketchLayers may produce multiple layers, but we are only interested in Text
const textLayer = nodeToSketchLayers(textNode).filter(layer => layer instanceof Text)[0];

textLayer.setName('Heading');
doc.addTextStyle(textLayer);

// our document.asketch.json file that can be imported via Sketch plugin
console.log(doc.toJSON());
```