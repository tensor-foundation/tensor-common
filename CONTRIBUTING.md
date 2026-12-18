# Contributing

## Publishing

Each package publishes from its own folder: `pnpm publish:private` to GitHub Packages, `pnpm publish:public` to npm, and `pnpm publish:all` to both. Each script builds the package first.

`publish:public` uses npm and your npm login. For GitHub Packages, pnpm reads the token from `~/.npmrc`. To take it from the `GH_AUTH_TOKEN` environment variable, add this line there:

```
//npm.pkg.github.com/:_authToken=${GH_AUTH_TOKEN}
```

It has to be `~/.npmrc`: pnpm does not expand environment variables in tokens from a `.npmrc` inside the project.
