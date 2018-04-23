1. Open Sketch
2. Create new Sketch document
3. Inside of the `html-sketchapp` folder run `npm run watch-plugin`
4. Whenever you change the plugin code it will rebuild and run asking you to select `.asketch.json` files

![](https://i.imgur.com/R9DmI8q.png)

5. Load your test `.asketch.json` files
6. Analyze the console output and put additional `console.log`s in code to debug

![](https://i.imgur.com/lVeSASX.png)

7. Go back to 4

*Note that line numbers in error messages refer to the transpiled version of the `asketch2sketch.js` file, that can be found in the `/build` folder*