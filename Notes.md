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
