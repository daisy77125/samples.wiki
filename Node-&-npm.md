3 types of node modules:
1. core modules: path, os, event, http
2. 3rd-party modules/packages installed via npm, such as express
3. custom modules/files (every file in a node app is a module)

***

npm init // create package.json

npm install // create folder node_modules & package-lock.json

npm install -D nodemon // -D represents devDependencies

***

Module Wrapper Function

function(_exports_, _require_, module, __filename, __dirname){ ... }()
