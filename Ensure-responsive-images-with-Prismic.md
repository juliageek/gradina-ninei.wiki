First, we need to edit the metadata of the image field in Prismic, as explained here:
https://user-guides.prismic.io/en/articles/762324-how-to-set-up-responsive-images

This article goes into the JS code in more detail:
https://prismic.io/docs/javascript/templating/images

In the same article, we can see that the best way to use responsive images with through this html pattern:

```
<picture>
   <source
      srcSet={mobile.url}
      alt={mobile.alt}
      media="(max-width: 400px)"
   />
   <source
      srcSet={tablet.url}
      alt={tablet.alt}
      media="(max-width: 900px)"
   />
   <img
      src={desktop.url}
      alt={desktop.alt}
   />
</picture>
```

In the product card/view we surely have to make the `srcset` dynamic by using it as `:srcset` to be able to dynamically set the various urls.