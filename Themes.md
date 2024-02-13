# Themes
Musicard is the #1 canvas library to create music cards with awesome themes.

## Classic
```js
(async () => {
    const { Classic } = require("musicard");
    const fs = require("fs")

    const musicard = await Classic({});

    fs.writeFileSync("musicard.png", musicard);
})()
```

![classic](https://ik.imagekit.io/unburn/tr:w-0.2/musicard-classic.png?updatedAt=1707812388514)

***

## Dynamic
```js
(async () => {
    const { Dynamic } = require("musicard");
    const fs = require("fs")

    const musicard = await Dynamic({});

    fs.writeFileSync("musicard.png", musicard);
})()
```

![dynamic](https://ik.imagekit.io/unburn/tr:w-0.2/musicard-default.png?updatedAt=1707811502682)

***

## Mini
```js
(async () => {
    const { Mini } = require("musicard");
    const fs = require("fs")

    const musicard = await Mini({});

    fs.writeFileSync("musicard.png", musicard);
})()
```

![mini](https://ik.imagekit.io/unburn/tr:w-0.3/musicard-mini.png?updatedAt=1707812605581)

***

## Mini Pro
```js
(async () => {
    const { MiniPro } = require("musicard");
    const fs = require("fs")

    const musicard = await MiniPro({});

    fs.writeFileSync("musicard", musicard);
})()

```

![minipro](https://ik.imagekit.io/unburn/tr:w-0.3/musicard-minipro.png?updatedAt=1707812722936)

***