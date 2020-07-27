Ah, forms. This stepping stone of modern web development. Let's take a deep breath and begin.
The e-commerce platform is interested in collecting user data to be able to send them the goods.

So we will have different types of fields to validate:
+ simple text fields (name, surname)
+ classic fields with known regex patterns (email, phone number)
+ address fields (these are all working together in one object, because I will implement address autocomplete, which makes me assume they will be easier to validate :sweat_smile:)

The most important considerations when it comes to forms is the fact that I need to have **form validation in both front-end and back-end**.

## Front-end validation ##

For the front-end, the best would be to let the browser's native methods work their magic (at least for emails). I'm not sure how to deal with phone numbers, but I have some old code that I can dig up. In terms of Vue.js design specifically, I have to decide between having the validation done in the component, like it's presented here:

https://vuejs.org/v2/cookbook/form-validation.html

Or having it done in a Vuex store:

https://vuex.vuejs.org/guide/forms.html

## Back-end validation ##

Hey, I decided to change to Nuxt.js. Will update this part soon! 




