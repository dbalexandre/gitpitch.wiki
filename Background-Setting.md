[[images/gp-banner.jpg]]

The `Background Setting` gives you the ability to specify a custom background image to be used by *all* slides within a presentation.

For example, to assign `bg.jpg` as the `Background Setting` for your slideshow presentation, just add the following entry to your **PITCHME.yaml** file:

```
background : assets/bg.jpg
```

Both relative and absolute paths to the image file can be specified for this property.

As soon as the **PITCHME.yaml** is pushed to your GitHub repo your slideshow will be rendered using `bg.jpg` as the background image on each slide.

This feature provides an opportunity to create highly-customized, visually unique slideshow presentations. For best results, use high-resolution background images, ideally size optimized for use on the Web.

> Note: The `Background Setting` can be overridden on individual slides using [Slide Background Images](Image-Slides#background).