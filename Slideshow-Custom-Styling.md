[[images/gp-banner.jpg]]

The [Theme Setting](https://github.com/gitpitch/gitpitch/wiki/Theme-Setting) can be used to set the default visual theme for your slideshow presentation. This theme determines the default font, colors, spacing etc. for your slides.

Each of the themes supported by GitPitch are based on a subset of themes provided by [Reveal.js](https://github.com/hakimel/reveal.js). The CSS style sheets that correspond to the supported themes can be found [here](https://github.com/gitpitch/gitpitch/public/libs/reveal.js/3.3.1/css/theme).

To customize the theme for your slideshow presentation do the following:

1. Create a custom CSS style sheet that overrides any properties in the default stylesheet.
1. Add that custom CSS style sheet to your GitHub repo
3. Register your custom CSS style sheet in **PITCHME.yaml**

For example, assume `assets/custom.css` is added to your GitHub repo. Register it in **PITCHME.yaml** as follows:

```
theme-override : assets/custom.css
```

The `theme-override` property also support absolute URLs so your custom CSS stylesheet can live external to your GitHub repo which can be useful if you intend applying your custom style changes to more than one GitPitch presentation.




