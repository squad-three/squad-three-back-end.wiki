# Debugging Express servers

The best tool appears to be [node-inspector](https://github.com/node-inspector/node-inspector). Follow this checklist to install and use it.

- [ ] `npm install -g node-inspector`
- [ ] Modfiy the ./bin/express shell script to force your local copy of the back-end server to launch with node-express:
  ```sh
  #!/bin/sh

  case ${1} in
    s|server)
      # NODE_PATH=${PWD} node "${PWD}/server.js"
      NODE_PATH=${PWD} node-debug "${PWD}/server.js"
      ;;
    *)
    echo "${1} unknown command"
  esac
  ```

**_Note:_ The debug version of launch must be removed before deploying any production code! We will need to be careful about this. Later we can investigate a swich for doing this in a config file, but for now we must do it manually.**

- [ ] Now you can start your local back end server with `nodemon`. You should see a startup message in your terminal window along the following lines:
  ```md
  [nodemon] starting `./bin/express server`
Node Inspector v1.1.1
Visit http://127.0.0.1:8080/?port=5858 to start debugging.
Debugging `/Users/EricScace/wdi/projects/squad-three-back-end/server.js`
  ```

- [ ] A default browser window will launch. (Chrome should be your preferred browser for best results). If the window is blank, you may need to fill in the URL specified in the terminal window. You will see a connect message in the terminal window when the browser connects to the debugger:

  ```Debugger listening on [::]:5858```

- [ ] Sometimes the browser will fill with the Chrome DevTool debugger immediately. Sometimes you need to refresh it… or to click on the `sources` button and the small "collapse left sidebar" icon to trigger the display of source code.
- [ ] **Important:** Node-inspector halts the server at the very first instruction. This gives you time to set breakpoints if you wish. You'll have to click the DevTool debugger's continue icon to let the server start running when you're ready.
- [ ] **Server relaunch on saved code change** Normally `nodemon` automagically restarts the local back end server whenever you save a changed file in Atom (or move your keyboard focus away from Atom). Node-inspector seems to interfere with that. You can always restart the back end server while it is running in `nodemon` by typing in its terminal window `rs` and the Return key. The debugger will launch another window (annoying) and you'll have to click Chrome DevTools debugger's `continue` icon again to restart the server with your code change.

Have fun!
