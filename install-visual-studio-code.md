Add some extensions for node:
- mocha sidebar
- eslint

If you want to use the builtin support for .env file add the following to launch.json

```
    "configurations": [
        {
            "type": "node",
            "request": "launch",
            "name": "Launch Program",
            "program": "${workspaceFolder}/local/index.js",
            "envFile": "${workspaceFolder}/.env"
        }
    ]
```
