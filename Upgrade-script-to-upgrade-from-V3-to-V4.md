When you have a big project it can be annoying to fix the BC break in V4:

```
[BC BREAK] changed template name generation from camelCase to under_score for both files and directories
```

With these 2 node scripts you can automate it a bit:

```js
// rename.js
/*jshint node:true*/
'use strict';

var fs = require('fs'),
    path = require('path');

function camelToSnakeCase(text) {
    return text.replace(/([a-z])([A-Z])/g, "$1_$2").toLowerCase();
}

function renameDir(dir) {
    var files = fs.readdirSync(dir),
        f,
        fileName,
        path,
        newPath,
        file;

    for (f = 0; f < files.length; f += 1) {
        fileName = files[f];
        path = dir + '/' + fileName;
        file = fs.statSync(path);
        newPath = dir + '/' + camelToSnakeCase(fileName);
        fs.renameSync(path, newPath);
        if (file.isDirectory()) {
            renameDir(newPath);
        } else {
            let data = fs.readFileSync(newPath, 'utf8');
            let result = data.replace(/({% (import|embed|extends) ["|'])(@)?(\w+)(Bundle)?([:|\/]+)([\w\/.:]+)(["|'])/g, function(match, start, tag, at, base, bundle, separator, path, end) {
                let bundleName = base
                if (base.indexOf('Bundle') > -1) {
                    bundleName = '@' + base.replace('Bundle', '');
                } else if (at === '@') {
                    bundleName = '@' + base;
                }

                return start + bundleName + '/' + camelToSnakeCase(path.replace(':', '/')) + end;
            }).replace(/({[{|%] include[\s|\(]["|'])(@?)(\w+)(Bundle)?([:|\/]+)([\w\/.:]+)(["|'])/g, function(match, start, at, base, bundle, separator, path, end) {
                let bundleName = base
                if (base.indexOf('Bundle') > -1) {
                    bundleName = '@' + base.replace('Bundle', '');
                } else if (at === '@') {
                    bundleName = '@' + base;
                }

                return start + bundleName + '/' + camelToSnakeCase(path.replace(':', '/')) + end;
            });

            fs.writeFileSync(newPath, result, 'utf8');
        }
    }
}

renameDir(process.cwd());
```

Run this in your `Resources/views` directory with `node rename.js`


```js
// fixrender.js
/*jshint node:true*/
'use strict';

var fs = require('fs'),
    path = require('path'),
    glob = require('glob');

function camelToSnakeCase(text) {
    return text.replace(/([a-z])([A-Z])/g, "$1_$2").toLowerCase();
}

glob(process.cwd() + "/**/Controller/**/*.php", function (er, files) {
    for (var f = 0; f < files.length; f += 1) {
        path = files[f];

        let data = fs.readFileSync(path, 'utf8');

        let result = data.replace(/(Template|render)(\(\s*["|'])(@)?(\w+)(Bundle)?([\/|:])([\w\\\/.:]+)(["|'])/g, function(match, tag, startQuotes, at, base, bundle, separator, path, endQuotes) {
            let bundleName = base
            if (base.indexOf('Bundle') > -1) {
                bundleName = '@' + base.replace('Bundle', '');
            } else if (at === '@') {
                bundleName = '@' + base;
            }

            return tag + startQuotes + bundleName + '/' + camelToSnakeCase(path.replace('\\', '/').replace(':', '/')) + endQuotes;
        });

        fs.writeFileSync(path, result, 'utf8');
    }
})
```

Run this in your `src/` directory with `node fixrender.js`
