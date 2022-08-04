## Goal: create vue instance and use it to render the same html

### Prerequisites: 
-basic html, css, & javascript: [Link](https://developer.mozilla.org/en-US/docs/Learn/Front-end_web_developer)
-create a Vue project setup:  [How to (Link)](https://cli.vuejs.org/guide/creating-a-project.html)

### Steps:
- add ID to the div we want to control with vue 
- move html to `App.vue`
- create App in main.js: `import { createApp } from 'vue';` `import App from './App.vue';` `const app = createApp(App);`
- mount App to html element with id: app `app.mount('#app')`;
- move css from `styles.css` to `App.vue`
