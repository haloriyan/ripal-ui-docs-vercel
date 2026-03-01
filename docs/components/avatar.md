# Avatar

Circled images element to represent user / list of users

### Usage
```jsx
<Avatar
    images="IMAGE_URI"
/>
```

### Props
|prop|type|req?|default|desc|
|---|---|---|---|---|
|images|`string`, `array`|✅||Full URI to image source|
|size|`integer`||`48`|Size of each image (with 1:1 ratio)|
|radius|`integer`||`999`|Border radius of each image|
|borderWidth|`integer`||`4`|Image's stroke to create empty space effect|
|borderColor|`string`||`#fff`||