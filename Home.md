*Light Pollution* is a database of U.S. prosecutors. An oversight project, Light Pollution displays information related to national and local prosecutors.

## Resources

- [Website](https://billimarie.github.io/light-pollution)
- [Research](https://github.com/billimarie/light-pollution/tree/research)
- [Data Sources](https://github.com/billimarie/light-pollution/wiki/Data-Sources)

## How To Contribute

There are three ways you can contribute to Light Pollution:

1. [Add Attorney Research](#1-add-attorney-research)
2. [Convert Research to Code](#2-convert-research-to-code)
3. [Add Code to Website (Database)](#3-add-your-code-update-the-website)

While it's awesome to have contributions that hit all the steps, don't worry--you don't have to commit to all three areas (research, data, website).

Below you'll find instructions and tutorials that will help you get started. Don't hesitate to contact me if you have any questions or need additional help.

### Tutorials

How to search for U.S. Prosecutors: [Research Tutorial](#)

For converting research to code: [.JSON Tutorial](#)

How to add your .JSON to the website and test if it works: [Coding Tutorial](#)

### 1. Add Attorney Research

Once you've found your research about a U.S. Prosecutor, please submit your findings through the [Light Pollution: Google Form](https://docs.google.com/forms/d/e/1FAIpQLSfXqxGr4FCaH49h_dH9KHfXHUd2SjPFNvynGIxL2tSGJGalbw/viewform?c=0&w=1).

After you click **submit**, your research will be saved in a Google Spreadsheet.

### 2. Convert Research to Code

light-pollution uses the .JSON format for its data

### 3. Add Your Code (Update the Website)

light-pollution requires npm, gulp, and python.

To check if you have [npm](https://www.npmjs.org):

```
npm --version
```

To check if you have [Python](https://www.python.org/downloads/):

```
python --version
```

#### `master` branch

Fetch and update the `master` branch, first:

```
git clone https://www.github.com/billimarie/light-pollution.git
cd light-pollution
git fetch
git checkout master
```

Boot up a simple server in the `/public` directory to see what the site looks like:

```
cd public
Python -m SimpleHTTPServer
```

Navigate to `localhost:8000` in your browser to make sure the site is running.

When you're done updating the code, build out the prosecutor profiles: (Make sure you're in the root. If you're in the public directory: `cd ..`)

```
gulp handlebars
```

Then, commit and push:

```
git add .
git commit -m "[INSERT YOUR COMMIT MESSAGE HERE (for example: Update index.html: new title)]"
git push origin master
```

#### `gh-pages` branch

After you've updated the `master` branch, `cd ..` (change directories) and fetch the `gh-branch`:

```
git clone https://www.github.com/billimarie/light-pollution.git
cd light-pollution
git fetch
git checkout gh-pages
```

Now: select all the files inside `\public` from your earlier `master` branch directory. Then, drop them into the new `gh-pages` branch directory.

Boot up the server to double-check your changes:

```
Python -m SimpleHTTPServer
```

When you're good, commit and push:

```
git add .
git commit -m "[INSERT YOUR COMMIT MESSAGE HERE (for example: Update index.html: new title)]"
git push origin gh-pages
```
