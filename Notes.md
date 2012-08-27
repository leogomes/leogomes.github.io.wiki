### Setup Sublime
* Add [package control](http://wbond.net/sublime_packages/package_control)
* Add plugins: alignment, HTML5, SublimeCodeIntel, WordHighlight, JSFormat

### Heroku ([General instructions](https://devcenter.heroku.com/articles/nodejs))

```
heroku login
```

```
git push heroku master
```

```
heroku logs
```

```
heroku config:add NODE_ENV=production
```

```
foreman start
```
### Git

To create a branch and switch to it at the same time, you can run the git checkout command with the -b switch:
```
$ git checkout -b iss53
Switched to a new branch "iss53"
```

### Node.js

Install <code>nodemon</code> to automagically restart node:
```
npm install nodemon -g
```
```
nodemon app.js [3000]
```

To debug: [node-inspector](https://github.com/dannycoates/node-inspector)

Launch in the background
```
$ node-inspector &
```

Then, [click here.](http://127.0.0.1:8080/debug?port=5858) <br />

To kill it later on, run:
```
$ ps -ef | grep 'node-inspector'
```

Launch your application with:
```
$ node --debug your/node/program.js
```