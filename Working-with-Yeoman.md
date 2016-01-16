```javascript
// Create a directory
this.mkdirSync(this.destinationPath('destination'));

// Create a file from a template (with String interpolation)
this.template('template.xml', 'destination.xml', this, {});

// Copy a directory (with it's contents)
wrench.copyDirSyncRecursive(this.templatePath('template'), this.destinationPath('destination'), {forceDelete: true});

// Run command after Yeoman finishes
var done = this.async();
this.spawnCommand('grunt', ['default', '--force']).on('close', done);
```

