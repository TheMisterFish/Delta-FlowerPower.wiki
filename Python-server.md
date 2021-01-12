On this wiki page you can read what the python server is and how it fits into the Flower Power project.

[[_TOC_]]

## Field application
The python server is part of the field application. In the background.js from the field application the python server is created:

```javascript
function createPythonProcess() {
    const script = getPythonScriptPath();

    if (packaged()) {
        pythonProcess = require('child_process').execFile(script);
    } else {
        pythonProcess = require('child_process').spawn('python', [script]);
    }

    pythonProcess.stdout.on('data', function(data) {
        console.log('PYTHON: stdout:', data.toString());
    })

    pythonProcess.stderr.on('data', function(data) {
        //Here is where the error output goes
        console.log('PYTON: stderr:', data.toString());
    });
}
```

If the app is in development mode it is not packaged and can be spawned. If the app is in production mode it the python server can only be started by using execFile. In the pythonProcess.stdout.on the field application listens for logs from the python server. Those logs are then printed to the console of the field application.

```javascript
pythonProcess.stdout.on('data', function(data) {
        console.log('PYTHON: stdout:', data.toString());
    })
```

The python server can be found under public/backend/api.py. The initialization of the server looks like this:

```python
if __name__ == '__main__':
    factory = WebSocketServerFactory("ws://127.0.0.1:9000")
    factory.protocol = MyServerProtocol

    reactor.listenTCP(9000, factory)
    reactor.run()
``` 