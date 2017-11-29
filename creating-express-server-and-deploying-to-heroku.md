

Steps for creating express server and deploying to heroku

    Create new directory
    create git repo
    initiate node project npm init (creates package.json)
    Create javascript file (i.e. app.js, index.js) and copy/paste starter code from expressjs.com/en/starter/hello-worl.html

const express = require('express') const app = express()

app.get('/', (req, res) => res.send('Hello World!'))

app.listen(3000, () => console.log('Example app listening on port 3000!'))

    create .gitignore file touch .gitignore and add node_modules
    Install dependencies a. express npm install express --save or npm install express --no-save b. cors npm install cors c. etc. npm install heroku
    start the app a. node app.js can also use nodemon .
    deploy to heroku a. heroku create b. git push heroku master

