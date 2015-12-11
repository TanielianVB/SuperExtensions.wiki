Extensions on the SuperExtensions.Drawing namespace.

# NuGet [![NuGet](https://img.shields.io/nuget/v/SuperExtensions.Drawing.svg)](https://www.nuget.org/packages/SuperExtensions.Drawing/) [![NuGet](https://img.shields.io/nuget/dt/SuperExtensions.Drawing.svg)](https://www.nuget.org/packages/SuperExtensions.Drawing/)
To install [Super Extensions Drawing](https://www.nuget.org/packages/SuperExtensions.Drawing/), run the following command in the [Package Manager Console](http://docs.nuget.org/consume/package-manager-console)
```PowerShell
PM> Install-Package SuperExtensions.Drawing
```
# Methods
## Bitmap
### .ToGrayScale
##### Original
```C#
Bitmap bitmap = ... ;

Bitmap grayScaleBitmap = null;

var newBitmap = new Bitmap(bitmap.Width, bitmap.Height);

using (var g = Graphics.FromImage(newBitmap))
{
    //The grayscale ColorMatrix
    var colorMatrix = new ColorMatrix(new float[][] {
        new float[] {.3f, .3f, .3f, 0, 0},
        new float[] {.59f, .59f, .59f, 0, 0},
        new float[] {.11f, .11f, .11f, 0, 0},
        new float[] {0, 0, 0, 1, 0},
        new float[] {0, 0, 0, 0, 1}
    });

    using (var attributes = new ImageAttributes())
    {
        attributes.SetColorMatrix(colorMatrix);
        g.DrawImage(bitmap, new Rectangle(0, 0, bitmap.Width, bitmap.Height), 0, 0, bitmap.Width, bitmap.Height, GraphicsUnit.Pixel, attributes);
        g.Dispose();
        grayScaleBitmap = newBitmap;
    }
}
```
##### Extension
```C#
Bitmap bitmap = ... ;

var grayScaleBitmap = bitmap.ToGrayScale();
```