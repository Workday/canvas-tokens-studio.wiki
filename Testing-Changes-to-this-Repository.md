## Testing
To test build locally follow this steps:

- Add fallback to env variable as all: CHANGED = 'all' in parser.js file
If running in the command line:
```
CHANGED=all node utils/parser.js
```

- Check export folder, do not accidentally merge it to PR ( it can't be placed in .gitignore because it's needed for CI)
