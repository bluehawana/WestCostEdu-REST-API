# WestCoast Education website

A static front-end for WestCoast Education, a course provider used as a case in a course assignment. It has a start page and a course catalogue page; the course list is defined as a JavaScript array in `scripts/courses.js` and rendered into the page with plain JavaScript.

Despite the repository name, there is no REST API in this repository; the data is hard-coded in the front end.

## Tech stack

HTML, CSS (with a separate mobile stylesheet), vanilla JavaScript, Font Awesome.

## Running it

Open `index.html` in a browser, or serve the folder with any static file server, for example:

```bash
npx serve .
```
