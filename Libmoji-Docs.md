Here you can find a list of all functions and variables that are available to use with Libmoji, and what they do. You will also find descriptions and example code for each of the following.

### `genders`
An array that contains the string and index value associated with each gender.
```JavaScript
const genders = [['male',1],["female",2]];
```

### `poses`
A string array that contains all possible poses that can be passed to the `buildUrl` method.
```JavaScript
const poses = ["fashion","head","body"];
```

### `baseUrl`
A string which contains the beginning of every Bitmoji image's URL.
```JavaScript
const baseUrl = "https://preview.bitmoji.com/avatar-builder-v3/preview/";
```

### `getTraits(gender)`
Takes a `gender` string as input and returns an object with a list of all possible traits for a specific gender. Options are `"male"` or `"female"`
```JavaScript
console.log(libmoji.getTraits("male"));
/* returns an array of trait objects */
```