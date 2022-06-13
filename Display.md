```javascript
new Display(width, height)
```

| Parameter | Type     | Description  |
| :-------- | :------- | :----------- |
| `width`   | `number` | **Required** |
| `height`  | `number` | **Required** |

---
## clear

```javascript
display.clear()
```
Clear the display. (fill with black)

---
## fill

```javascript
display.fill(color)
```

Fill the display with the given color.
| Parameter | Type | Description |
| :-------- | :------- | :-------------------------------- |
| `color` | `pixelColor` | default: 1 |

---
## drawPixel

```javascript
display.drawPixel(x, y, color)
```

Draw a pixel at the given coordinates.
| Parameter | Type | Description |
| :-------- | :------- | :-------------------------------- |
| `x` | `number` | **Required** |
| `y` | `number` | **Required** |
| `color` | `pixelColor` | default: 1 |

---
## drawLine

```javascript
display.drawLine({ x, y, x2, y2, color })
```

Fill the display with the given color.
| Parameter | Type | Description |
| :-------- | :------- | :-------------------------------- |
| `x` | `number` | **Required** |
| `y` | `number` | **Required** |
| `x2` | `number` | **Required** |
| `y2` | `number` | **Required** |
| `color` | `pixelColor` | default: 1 |

---
## drawText

```javascript
display.drawText({ x, y, text, font, color, background, vertical_align, horizontal_align })
```

Fill the display with the given color.
| Parameter | Type | Description |
| :-------- | :------- | :-------------------------------- |
| `x` | `number` | **Required** |
| `y` | `number` | **Required** |
| `text` | `string` | **Required** |
| `font` | `Font` | **Required** |
| `color` | `pixelColor` | if undefined change nothing |
| `background` | `pixelColor` | if undefined change nothing |
| `vertical_align` | `"top" \| "middle" \| "bottom"` | default: "top" |
| `horizontal_align` | `left" \| "center" \| "right"` | default: "left" |

---
## drawImage

```javascript
display.drawImage({ x, y, image, color, background })
```

Fill the display with the given color.
| Parameter | Type | Description |
| :-------- | :------- | :-------------------------------- |
| `x` | `number` | **Required** |
| `y` | `number` | **Required** |
| `image` | `Image` | **Required** |
| `color` | `pixelColor` | if undefined change nothing |
| `background` | `pixelColor` | if undefined change nothing |

---
## drawAnimation

```javascript
display.drawAnimation({ x, y, animation, index, color, background })
display.drawAnimation({ x, y, frame, color, background })
```

| Parameter    | Type         | Description                                    | Conflicts with       |
| :----------- | :----------- | :--------------------------------------------- | :------------------- |
| `x`          | `number`     | **Required**                                   |                      |
| `y`          | `number`     | **Required**                                   |                      |
| `animation`  | `Animation`  | **Required**                                   | `frame`              |
| `index`      | `number`     | **Required**, index of animation frame to draw | `frame`              |
| `frame`      | `Frame`      | **Required**                                   | `animation`, `index` |
| `color`      | `pixelColor` | if undefined change nothing                    |
| `background` | `pixelColor` | if undefined change nothing                    |

---
## drawRect

```javascript
display.drawRect({ x, y, width, height, fill, stroke })
display.drawRect({ x, y, x2, y2, fill, stroke })
```

| Parameter | Type         | Description                 | Conflicts with    |
| :-------- | :----------- | :-------------------------- | :---------------- |
| `x`       | `number`     | **Required**                |                   |
| `y`       | `number`     | **Required**                |                   |
| `width`   | `number`     | **Required**                | `x2`, `y2`        |
| `height`  | `number`     | **Required**                | `x2`, `y2`        |
| `x2`      | `number`     | **Required**                | `width`, `height` |
| `y2`      | `number`     | **Required**                | `width`, `height` |
| `fill`    | `pixelColor` | if undefined change nothing |
| `stroke`  | `pixelColor` | if undefined change nothing |

---
## drawProgressBar

```javascript
display.drawProgressBar({ x, y, width, height, progress, vertical, reverse, bar, background, stroke, margin })
display.drawProgressBar({ x, y, x2, y2, vertical, progress, reverse, bar, background, stroke, margin })
display.drawProgressBar({ x, y, width, height, min, max, value, vertical, reverse, bar, background, stroke, margin })
display.drawProgressBar({ x, y, x2, y2, vertical, min, max, value, reverse, bar, background, stroke, margin })
```

| Parameter    | Type         | default      | Description                                                        | Conflicts with        |
| :----------- | :----------- | :----------- | :----------------------------------------------------------------- | :-------------------- |
| `x`          | `number`     | **Required** |                                                                    |                       |
| `y`          | `number`     | **Required** |                                                                    |                       |
| `width`      | `number`     | **Required** |                                                                    | `x2`, `y2`            |
| `height`     | `number`     | **Required** |                                                                    | `x2`, `y2`            |
| `x2`         | `number`     | **Required** |                                                                    | `width`, `height`     |
| `y2`         | `number`     | **Required** |                                                                    | `width`, `height`     |
| `min`        | `number`     | **Required** | minimum value of bar                                               | `progress`            |
| `max`        | `number`     | **Required** | maximum value of bar                                               | `progress`            |
| `value`      | `number`     | **Required** | value of bar                                                       | `progress`            |
| `progress`   | `number`     | **Required** | number from 0 to 1                                                 | `min`, `max`, `value` |
| `vertical`   | `boolean`    | `false`      | fill bar from bottom to top                                        |
| `reverse`    | `boolean`    | `false`      | reverse bar direction                                              |
| `bar`        | `pixelColor` | `undefined`  | if undefined change nothing                                        |
| `background` | `pixelColor` | `undefined`  | color opposite of side of `bar` <br /> if undefined change nothing |
| `stroke`     | `pixelColor` | `undefined`  | if undefined change nothing                                        |
| `margin`     | `pixelColor` | `undefined`  | one pixel margin between `stroke` and `bar`                        |
