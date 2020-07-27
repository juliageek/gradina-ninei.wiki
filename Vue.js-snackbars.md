Creating a snackbar component to be used across a platform was one of the first complex front-end tasks I had to deal with back when I worked for SciSports and which I failed miserably :rofl:  2 years later, here we go again. I read this article and I like the author's approach of creating a plugin instead of a component/service/store. His main point is that in this way, we avoid polluting all the components (where we would use the snackbar) with unecessary syntax (for example, mapping mutations).

https://dev.to/stephannv/how-to-create-a-global-snackbar-using-nuxt-vuetify-and-vuex-1bda

I remember this was precisely the problem I had with my solution: it was too complex for such a simple functionality. Because it was a component, this component was passed a series of variables, like `snackbarType`, `messageText` etc. This would not have been such a problem, but we also had a complicated way of dealing with events, as we were passing them all to the root scope, so the whole thing was so tightly coupled and messy, that I was quite embarrassed by it (although I wrote it :cry:)

The whole plugin pattern eliminates all these issues, because it's injected by default in all the components, without the need to import it again and again in each component.

Due to the fact that the author of the article uses **Nuxt.js**, here's the article for writing a plugin in "vanilla" Vue.js: https://medium.com/swlh/how-to-create-a-vue-plugin-36d5987d4768#:~:text=Creating%20a%20new%20Vue%20plugin,use%20to%20register%20the%20plugin.