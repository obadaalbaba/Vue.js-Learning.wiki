## Goal: create vue instance and use it to render the same html

### Prerequisites: 
-basic html, css, & javascript
-create a Vue project setup:  [How to (Link)](https://cli.vuejs.org/guide/creating-a-project.html)

### Steps:
- add ID to the div we want to control with vue 
- move html to `App.vue`
- `import { createApp } from 'vue'`
- `import App from './App.vue'`;
- `const app = createApp(App)`;
- `app.mount('#app')`;
- move css from `styles.css` to `App.vue`
