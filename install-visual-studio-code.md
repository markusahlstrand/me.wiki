Add some extensions for node:
- mocha sidebar
- eslint

If you want to use the builtin support for .env file add the following to launch.json

```
    "configurations": [
        {
            "envFile": "${workspaceFolder}/.env"
        }
    ]
```
