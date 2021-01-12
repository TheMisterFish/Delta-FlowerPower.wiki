On this wiki page you can read what the python server is and how it fits into the Flower Power project.

[[_TOC_]]

## Field application
The python server is part of the field application. In the background.js from the field application the python server is created.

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