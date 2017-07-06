# Debugging Pug render errors

_(Last edit: 1 July 2017)_

When running the server to test your Pug templates, you will likely, at some point, encounter a 500 error. This is usually due to an issue with your template.

However, `good` does _not_ supply you with a trace of what went wrong when rendering your page. As a result, I found this to be the best method of testing page generation:

1. Open a terminal in the directory of the repo.
2. Start Node. Don't specify a file; this starts Node in command line mode.

    ```
    node
    ```

3. Require Pug

    ```
    const Pug = require('pug');
    ```

4. Render the file you are working on.

    ```
    Pug.renderFile('file/path/to/template.pug', { data: 'used in template' });
    ```
    (if you're not sticking any data in the template, you can omit the second argument)

You will be either have HTML returned to you or an error message saying what your mistake was. Happy debugging!