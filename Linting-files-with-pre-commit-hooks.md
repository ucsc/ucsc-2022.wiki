## Leveraging git hooks with Husky and Lint-staged

Using [Husky](https://typicode.github.io/husky/#/) and [lint-staged](https://github.com/okonet/lint-staged), we can automatically lint our files when we make a commit. If our code is not up to snuff, we will not be able to commit until it's fixed. This will ensure we are all on the same page in terms of coding standards and Best Practices.

For WordPress development, we utilize the [WordPress Coding Standards](https://packagist.org/packages/wp-coding-standards/wpcs) and have several scripts in our `package.json` that leverage its utility. Using Husky and lint-staged we can run linting scripts against staged files _only_. Additionally, popular linters like Prettier and ESLint can also be run against staged files.

### Add new devDependencies and initialize

Let's add some new dev dependencies to our `package.json`. Note, [Prettier](https://prettier.io/) and [ESLint](https://eslint.org/) are optional but helpful.

```bash
npm install --save-dev husky lint-staged prettier eslint
```

Once these are installed we need to do some initializing and c onfiguring.

#### husky-init

`husky-init` is a one-time command to quickly initialize a project with Husky. It will create a new `.husky/` directory that will handle git hooks.

We will now create a test hook, which we will edit later to interact with `lint-staged`.

```sh
npx husky add .husky/pre-commit "npm test"
git add .husky/pre-commit && git commit -m "Adding husky pre-commit hook"
```

There should now be a new file in `.husky/pre-commit` that looks similar to this:

```sh
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

npm test
```

Once this hook is created, anytime a developer issues a `git commit -m "my cool commit message"` command, the `pre-commit` hook will run first. It can be configured to "fail" or to "fix." The current setup leans toward "fix." At this point it will run our dummy script `npm test`. But again, we'll fix this.

#### lint-staged setup

Lint-staged can be configured in [a number of ways](https://github.com/okonet/lint-staged#configuration) and in setting up this workflow, we explored several of them. For this example we're going to add a new file called `lint-staged.config.js` to the root of our project.

This new file is where we will define the scripts to be run on different file types when Husky calls lint-staged.

`touch lint-staged.config.js`

This will create an empty `js` file. Open it in your code editor and paste the sample code below:

```js
module.exports = {
 '*.{css,scss,md}': ['npm run prettier-fix'],
 '*.js': ['eslint --fix', 'prettier --write'],
 '*.php': ['composer lint-fix']
};
```

The lint-staged config file is used to run scripts on staged files. As described above, both `package.json` scripts and command line scripts can be run. In this example, `css, scss, and md` files are run against a `package.json` script called `prettier-fix`, the `js` files are run against both eslint and prettier via their own cli commands, and `php` files are run against a `composer` script that invokes PHPCodeSniffer.

#### Edit Husky pre-commit hook

Now, let's go back to our `pre-commit` hook at `.husky/pre-commit` and edit it so it looks like this:

```sh
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

npx lint-staged
```

Once this is saved, added and committed, each time a developer issues a commit and associated message, the Husky hook will fire and run the lint-staged scripts on the staged files. Again, depending upon the configuration of the scripts, they can be set to automatically fix errors and continue or to identify errors with a warning and fail, giving the developer the opportunity to fix them theirselves.
