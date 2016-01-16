```javascript
this.mkdirSync(this.destinationPath('destination'));
this.template('template.xml', 'destination.xml', this, {});
wrench.copyDirSyncRecursive(this.templatePath('template'), this.destinationPath('destination'), {forceDelete: true});
```

