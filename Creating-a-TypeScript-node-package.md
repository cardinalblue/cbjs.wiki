# Setup:

0. Create a directory for the project, and add source files (preferably under a subdirectory).
1. Create a `package.json`, or run `npm init`:

```
{
  "name": "cbjs",
  "version": "0.7.0",
  "description": "Utilities and common functions and classes for TypeScript, React, RxJS projects",
  "main": "index.js",
  "scripts": {
    "test": "jest --config jest.config.json",
    "build": "tsc"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/cardinalblue/cbjs.git"
  },
  "keywords": [
    "JavaScript",
    "TypeScript",
    "React",
    "RxJS"
  ],
  "author": "Jaime Cham",
  "license": "ISC",
  "bugs": {
    "url": "https://github.com/cardinalblue/cbjs/issues"
  },
  "homepage": "https://github.com/cardinalblue/cbjs#readme"
}
```