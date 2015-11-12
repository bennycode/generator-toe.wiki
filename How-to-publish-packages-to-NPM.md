# Getting Started with NPM (as a developer)

## TL;DR

- For local development: `npm link`
- For publishing on npmjs.com: `npm publish ./`
- For silently publishing on npmjs.com: `npm publish ./ --tag beta`

## Setup

If you haven't already set your NPM author info, now you should:

```bash
npm set init.author.name "Your Name"
npm set init.author.email "you@example.com"
npm set init.author.url "http://yourblog.com"
npm adduser
```

Then create a `package.json` and publish it:

```bash
# Initialize project
cd /path/to/your-project
npm init

# Show dependencies as you `require`d them
npm install -g pakmanager
pakmanager deps

# Now edit "package.json" and add any deps you forgot about

# Publish module
npm publish ./
```

## Publishing a beta version

If you don't want something to install by default

```bash
npm publish ./ --tag beta
```

## Publishing a release version

```bash
npm publish ./
```

## Reset a version

If you published a bugfix as v1.0.7 and need to set v1.1.3 back to latest

```bash
git checkout v1.0.7
npm publish ./
   
git checkout v1.1.3
npm tag foobar@1.1.3 latest
```

## More Info

- http://npmjs.org/doc/json.html
- http://npmjs.org/doc/developers.html
- http://blog.izs.me/post/1675072029/10-cool-things-you-probably-didnt-realize-npm-could-do

## Appendix

If you haven't already installed npm, or you'd like the latest version:

**OS X**
```bash
curl http://npmjs.org/install.sh | sh
```

**Linux**
```bash
curl http://npmjs.org/install.sh | sudo sh
```