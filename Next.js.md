This application is built using [Next.js](https://nextjs.org/), you can find the site inside the `renderer` directory.

The configuration in `next.config.js` just allows for passing the content through to electron, so you shouldn't have to worry about it.

`postcss.config.js` performs the removal of unused styles relating to the use of Tailwind CSS, and also shouldn't need changing.

`styles/index.css` is the only CSS file for the project, and as such controls all the syling. It contains the CSS for the animated loading icon and also the Tailwind CSS styles.

The `public` folder works in the same way as with many applications, and is to be used for resources such as images. 

`pages/_app.js` imports the CSS file into every page in the application for ease of use

`pages/_document.js` is used to implement a Content Security Policy by adding a meta tag to the head of every page. This is recommended by electron, but the application will still work without it.

The rest of the pages correlate to a page in the application. `home.jsx` is the first page and depending on your result you may be directed to other pages in the application.

