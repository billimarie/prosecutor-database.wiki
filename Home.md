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

## Tutorials

How to search for U.S. Prosecutors: [Research Tutorial](#)

For converting research to code: [.JSON Tutorial](#)

How to add your .JSON to the website and test if it works: [Coding Tutorial](#)

# 1. Add Attorney Research

Once you've found your research about a U.S. Prosecutor, please submit your findings through the [Light Pollution: Google Form](https://docs.google.com/forms/d/e/1FAIpQLSfXqxGr4FCaH49h_dH9KHfXHUd2SjPFNvynGIxL2tSGJGalbw/viewform?c=0&w=1).

After you click **submit**, your research will be saved in a Google Spreadsheet.

# 2. Convert Research to Code

light-pollution uses the .JSON format for its data

# 3. Add Your Code (Update the Website)

## Requirements

light-pollution requires npm, gulp, and python.

To check if you have [npm](https://www.npmjs.org):

```
npm --version
```

To check if you have [Python](https://www.python.org/downloads/):

```
python --version
```

## 1. [Fork](https://github.com/billimarie/light-pollution#fork-destination-box) the repository

## 2. Clone, fetch, and checkout the `master` branch

```
git clone https://www.github.com/[YOUR-USERNAME-HERE]/light-pollution.git
cd light-pollution
git fetch
git checkout master
```

For a detailed overview of the fork/clone GitHub workflow, [view the GitHub tutorial](https://help.github.com/articles/fork-a-repo/).

## 3. Make your own branch and update the code

```
git branch [YOUR-BRANCH-NAME-HERE]
git checkout [YOUR-BRANCH-NAME-HERE]
```

Boot up a server in the `/public` directory, then navigate to `localhost:8000` in your browser.

```
cd public
Python -m SimpleHTTPServer
```

Make changes to the code.

## 4.1 If you *DON'T* make changes to the individual prosecutor profiles, skip to [step 5](#5-finished-just-commit-and-push)

## 4.2 If you *DO* make changes to the individual prosecutor profiles, finalize the process with Gulp

HINT: To update individual prosecutor pages, edit the related .handlebars template and .json files. For example: to add new information to an individual Attorney General profile, edit `templates/attorney-general-profile.handlebars` and `public/attorney-general/_attorney-general-config.json`.

When you're finished, run Gulp. Make sure you're in the root, where the `gulpfile.js` is located.

```
gulp handlebars
```

## 5. Finished? Just commit and push

```
git add .
git commit -m "[INSERT YOUR COMMIT MESSAGE HERE (for example: Update index.html: new title)]"
git push origin [YOUR-BRANCH-NAME-HERE]
```

## 6. Submit a pull request

Go to the page of your fork on GitHub: https://www.github.com/[YOUR-USERNAME-HERE]/light-pollution. Select your branch and click the pull request button.

Once accepted, your pull request will be merged with the Github Pages branch (`gh-pages`) and go live on the [website](https://billimarie.github.io/light-pollution).