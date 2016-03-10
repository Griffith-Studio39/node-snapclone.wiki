Welcome to the Snapclone wiki!

When commiting code please use the following standards.

### Javascript
- Indent with 4 spaces.
- Single quotes in JS.
- One var per function.
- Commas at the end.
- Max line length 120.
- Don't litter with new lines
- Document as you go.
- Camel Case for functions and variable names.

#### Commenting Functions

Comment functions using the following format

```javascript
/**
 * Describe what the function does
 * @param explain parameters taken
 * @return explain what is returned or the callback
 */
function funcName(param, callback) {
    
}
```

### Commits

Commit to the dev branch and we will move it to the master.

If your commit closes an issue add the below code to your commit message.
```bash
closes #issuenumber
```
This will automatically close the issue and reference the commit on GitHub, you can also have your commit automatically referenced by adding #issuenumber anywhere in the commit message.