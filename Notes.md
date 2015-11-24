### Open source contributions
https://source.jboss.org/user/leo_gomes?view=fe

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
To launch it using an alternative port
```
$ node-inspector --web-port=44202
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
To wait for the debugger use:
```
$ node --debug-brk your/node/program.js
```
### Java Decompiler

http://java.decompiler.free.fr/?q=jdgui

### Cygwin

https://github.com/cfg/apt-cyg

### Shell

How to know which linux version and architecure (64vs32bits) when in SSH:
```
$ uname -a
Linux machinename 2.6.32.23-0.3-default #1 SMP 2010-10-07 14:57:45 +0200 x86_64 x86_64 x86_64 GNU/Linux
```

Run in background and redirect output to file
```
$ some_cmd > some_file 2>&1 &
```

Grep zip files
```
for file in *.zip; do unzip -c "$file" | grep "ORA-1680"; done
```