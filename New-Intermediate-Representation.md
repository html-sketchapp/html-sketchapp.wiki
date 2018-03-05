** NOTE this is work in progress happening on the `next` branch ** 

html-sketchapp consists of two parts:
- first one, that runs in the browser and extracts styles and positions of elements from the web page,
- and the second one that allows importing these extracted information into Sketch.

In order to pass information from the phase one to phase two we need an intermediate representation that can be stored as file.

```javascript
{
  colors: ['#rgb', …],
  textStyles: [TEXT, …],
  symbols: [{
    name: '',
    component: VIEW/TEXT/IMAGE
  }, …]
  pages: [{
     name: '',
     items: [{
        name: '',
        component: VIEW/TEXT/IMAGE
     }, …]
  }, …]
}
```

`VIEW/TEXT/IMAGE` are react primitives serialized using [html-react-primitives](https://github.com/brainly/html-react-primitives) JSON format.

