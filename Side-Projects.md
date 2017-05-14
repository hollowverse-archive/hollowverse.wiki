This wiki page contains ideas that could make fun side projects that would benefit the Hollowverse project and the open source community.

## Tool to lint directory and file names, and other file properties

We need a tool that will lint file and directory names to make them adhere to certain rules. There are things like [`eslint-plugin-filenames`](https://github.com/selaux/eslint-plugin-filenames) but that's for only `.js` and `.jsx` files. We need a more general tool.

The same tool can also have the functionality to enforce that an empty line is added to the end-of-file (see [why this is recommended](http://stackoverflow.com/questions/2287967/why-is-it-recommended-to-have-empty-line-in-the-end-of-file)). A [rule](http://eslint.org/docs/rules/eol-last) for that also exists on ESLint, but a more generic tool for broader functionality would be more useful.