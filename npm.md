.npmrc
```
echo "//registry.npmjs.org/:_authToken=\${NPM_TOKEN}" > .npmrc
```

read config order (high to low)
- per-project config file (/path/to/my/project/.npmrc)
- per-user config file (~/.npmrc)
- global config file ($PREFIX/etc/npmrc)
- npm builtin config file (/path/to/npm/npmrc)

`NPM_TOKEN` cannot direct read from npm to auth

