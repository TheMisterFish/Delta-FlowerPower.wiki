On this wiki page you can read what the python server is and how it fits into the Flower Power project.

[[_TOC_]]

## Requirements
 - Python 3.8.7
 - Npm 6.13.4 (or higher)

## Getting started
### Development
The python server is part of the field application! To start it you follow these steps:
1. Clone or download the repository.
2. Open the command line in `field_application`.
3. Run `npm i`
4. Run `npm run electron:serve`.

### Production
To build it you change step 4 with this command: `npm run flowerpower:build`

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

## Python server
The python server can be found under public/backend/api.py. The initialization of the server looks like this:

```python
if __name__ == '__main__':
    factory = WebSocketServerFactory("ws://127.0.0.1:9000")
    factory.protocol = MyServerProtocol

    reactor.listenTCP(9000, factory)
    reactor.run()
``` 

First the websocket server starts at ws://127.0.0.1:9000. Then the server protocol is registered. In this server protocol the`onConnect`, `onOpen`, `sendSocketMessage`,`onMessage` and `onClose` methods are defined. The `onMessage` function can be seen below:

```python
def onMessage(self, payload, isBinary):
        self.sendSocketMessage("RECEIVED PAYLOAD!")
        message = json.loads(payload)
        if message[0] == "DETECT_IMAGES":
            thread = threading.Thread(
                target=simple_detect_action, args=(self, message[1], message[2], float(message[3]), int(float(message[4])))).start()
        if message[0] == "DRONE_INIT":
            connection_string = message[1]
            ftp = message[2]
            fly_height = message[3]
            thread = threading.Thread(
                target=start_drone_script, args=[self, connection_string, ftp, fly_height]).start()
        if message[0] == "DRONE_EMERGENCY_STOP":
            thread = threading.Thread(
                target=safe_stop_drone_script, args=[self]).start()
        if message[0] == "DRONE_STOP":
            thread = threading.Thread(
                target=safe_stop_drone_script, args=[self]).start()
        if message[0] == "DRONE_MESSAGE":
            msg = message[1]
            data = message[2]
            thread = threading.Thread(
                target=send_drone_message, args=[self, msg, data]).start()
```
As you can see the onMessage function is a big if statement which relies on `message[0]`. `message[0]` contains the action that the python server needs to execute. In the first if statement you can see that it checks if the action is `DETECT_IMAGES`. 