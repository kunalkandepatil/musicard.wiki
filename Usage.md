# Usage
You can use the **Musicard** package anywhere you want, like Discord bots, websites, and more.

## Creating PNG File.
```js
(async () => {
    const { Dynamic } = require("musicard");
    const fs = require("fs")

    const musicard = await Dynamic({}); // Default values

    fs.writeFileSync("musicard.png", musicard);
})()
```

Here Musicard will create an PNG file with default parameters.

![default](https://ik.imagekit.io/unburn/tr:w-0.2/musicard-default.png?updatedAt=1707811502682)

***

```js
(async () => {
    const { Dynamic } = require("musicard");
    const fs = require("fs")

    const musicard = await Dynamic({
        thumbnailImage: "https://lh3.googleusercontent.com/hOrOngQbjo0Lw-wuTTvyDTsT-TkrNEo3Ms88PMyGwEvHvnTrHWU0cKAbkFseCLs7IvLiJPv_7884X5hc-w=w544-h544-l90-rj",
        name: "Ready For War",
        author: "By 2WEI"
    });

    fs.writeFileSync("musicard.png", musicard);
})()

```
Here Musicard will create an PNG file with parameters you put.

![with-params](https://ik.imagekit.io/unburn/tr:w-0.2/musicard-params.png?updatedAt=1707811658232)

***

```js
(async () => {
    const { Dynamic } = require("musicard");
    const fs = require("fs")

    const musicard = await Dynamic({
        nameColor: "#00FF94",
        progressColor: "#00FF94",
    });

    fs.writeFileSync("musicard-color.png", musicard);
})()
```

Change the color of anything from background to text.

![color](https://ik.imagekit.io/unburn/tr:w-0.2/musicard-color.png?updatedAt=1707811864192)

***