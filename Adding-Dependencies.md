# Frontend

Make sure you are in the [`client`](../blob/main/client) directory and not the repo root.

[From npm docs](https://docs.npmjs.com/specifying-dependencies-and-devdependencies-in-a-package-json-file): `npm install <package-name>`

For dependencies only required for development/testing, use `npm install --save-dev <package-name>`.

# Backend

[From composer docs](https://getcomposer.org/doc/01-basic-usage.md#the-require-key), edit the
[`server/composer.json`](../blob/main/server/composer.json)
file and add an entry to `require` with the full package name as the key, and the semantic version range desired:
```json    
"require": {
    "developer/newpackage": "1.0.*"
}
```

For dependencies only required for development/testing add the entry to `require-dev`, like:

```json
"require-dev": {
    "developer/newpackage": "^1.0.0"
}
```
