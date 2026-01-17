This page will show how to use CaptchaN.

## Fonts

You need to provide your own font files(`*.ttf`). Normally the fonts take little obvious effect on performance, but you should know that,

* The style of fonts affects the speed of generating image.

* The size/count of font files affects the memory use. 

### Configuration Note

Due to the diversity and complexity of font files (glyph metrics, baseline, weight, etc.), CaptchaN requires developers to manually set the font max size and the random offset ranges (left & top) for each character relative to its drawing origin.

Automatic calculation may sound appealing, yet it brings complicated measurement parsing, cross-platform compatibility, and DPI-scaling logic, which increases maintenance cost and hurts runtime performance.

**Recommended approach**: experiment locally with the included Samples project, find the optimal “font max size + offset” values that yield the best visual result, then copy those values to your production config. This guarantees a consistent CAPTCHA appearance across different fonts.


## PaintConfig

### Width/Height

The lib generates images only for captcha, so it does not promise that it's able to create images of any aspect ratios (the default is `4`). 
Normally the largest image size is `240 × 60`, and `200 × 50`/`160 × 40`/`120 × 30`/`100 × 25`/`80 × 20` are recommended.

### Point

A point, which is actually a filled square, takes a relatively lower cost than other elements.

![Point Demo](https://github.com/LeaFrock/CaptchaN/blob/main/Images/point.jpeg)

### Line

The first line must be *Bezier Curve* for the ultimate effect, and the others are multi-straight lines for reducing cost.

![Line Demo](https://github.com/LeaFrock/CaptchaN/blob/main/Images/line.jpeg)

### Bubble

One bubble is a circular.

![Bubble Demo](https://github.com/LeaFrock/CaptchaN/blob/main/Images/bubble.jpeg)

### Star

A star may randomly take the shape of a triangle, quadrilateral, pentagon, or hexagon.

![Bubble Demo](https://github.com/LeaFrock/CaptchaN/blob/main/Images/star.jpeg)

### Interfer Chars

It will create extra smaller code-chars as interference if the value is above zero. The perf depends on the count you decide and the fonts you provide.

It won't use the `ICodeTextGenerator`. Instead, it uses internal codes to random chars from the range of `a-z`/`A-Z`/`0-9`.

![IC Demo](https://github.com/LeaFrock/CaptchaN/blob/main/Images/interferchar.jpeg)

### Color

If you just want to use a Black-White mode, you should realize that,

* Black-White mode can reduce the cost of random

* The count of color-kinds normally has little effect on the average size of image files

![BW Demo](https://github.com/LeaFrock/CaptchaN/blob/main/Images/blackwhite.jpeg)

## Image Format

For captcha use, `Jpeg` format is better than `Png` because of smaller image file size. `Jpeg` is enough for humankind, although `Png` looks clearer.

## CodeTextGenerator

The length of code text for captcha should always be short (between `4` ~ `8`). `DefaultCodeTextGenerator` is provided by `Captcha.Abstractions` and should be sufficient to meet the needs of most practical scenarios.

## Web API sample

The [Web API sample](https://github.com/LeaFrock/CaptchaN/tree/main/Samples/CaptchaN.WebApi) will produce a largest image with a size around `4K` each call. And intervals of most calls are around `5ms` on the `localhost` environment. It should be a good reference to take.

