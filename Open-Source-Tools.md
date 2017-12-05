This wiki page contains ideas for tools that we think could benefit our toolchain and the open source community. The page is divided into "Missing solution", which is the section for problems that we still haven't found the solutions to, and "Found solution" which is the section for problems which are no more 😄

# Missing solution


(none)

---

# Found solution
## Tool to share npm `package.json` values and configuration files between repositories
We need a tool that will allow us to share dependencies, linting, and configurations between our repositories. There's [FormidableLabs Builder](https://github.com/FormidableLabs/builder) but that tool is a heavy abstraction over the npm CLI. We need something that will work with both npm and Yarn and that doesn't introduce a completely different workflow.

### Solution
We built [`common`](https://github.com/hollowverse/common) to solve this problem.


## Tool to lint directory and file names, and other file properties
We need a tool that will lint file and directory names to make them adhere to certain rules. There are things like [`eslint-plugin-filenames`](https://github.com/selaux/eslint-plugin-filenames) but that's for only `.js` and `.jsx` files.

The same tool can also have the functionality to enforce that an empty line is added to the end-of-file (see [why this is recommended](http://stackoverflow.com/questions/2287967/why-is-it-recommended-to-have-empty-line-in-the-end-of-file)). A [rule](http://eslint.org/docs/rules/eol-last) for that also exists on ESLint, but a more generic tool for broader functionality would be more useful.

### Solution
We wrote a tool that validates the filenames of staged files: [`validate-filenames`](https://github.com/hollowverse/validate-filenames).
