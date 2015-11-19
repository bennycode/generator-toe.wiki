## npm
- `npm link`
- `npm publish ./`
- `npm publish ./ --beta`
- https://www.npmjs.com/package/generator-toe

## Release notes
```bash
git-release-notes d72ce0b..d19e847 markdown > changelog.md
```

or:

```bash
git pull
git-release-notes v0.4.0..v0.4.1 markdown > changelog.md
```