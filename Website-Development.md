# How to Update the Website

**light-pollution** is currently hosted by GitHub Pages, using a `gh-pages` branch: [Light Pollution (Website)](https://billimarie.github.io/light-pollution). 

Updates to the website are warmly welcome. Here's a guide to help your development:

## Requirements

light-pollution requires **npm**, **Gulp**, and **Python**.

To check if you have [npm](https://www.npmjs.org):

```
npm --version
```

To check if you have [Python](https://www.python.org/downloads/):

```
python --version
```

## 1. Prepare the repo

[Fork](https://github.com/billimarie/light-pollution#fork-destination-box) the repository.

Clone, Fetch, and Checkout the `master` branch.

```
git clone https://www.github.com/[YOUR-USERNAME-HERE]/light-pollution.git
cd light-pollution
git fetch
git checkout master
```

Make your own branch. Name it after the feature/fix you plan to implement (for example: `Update-District-Attorney-websites`).

```
git branch [YOUR-BRANCH-NAME-HERE]
git checkout [YOUR-BRANCH-NAME-HERE]
```

For a detailed overview of the fork/clone GitHub workflow, [view the GitHub tutorial](https://help.github.com/articles/fork-a-repo/).

## 2. Install dependencies

In the root of the project, install npm dependencies.

```
npm install
```

## 3. Load site

Boot up a server in the `/public` directory, then navigate to `localhost:8000` in your browser.

```
cd public
Python -m SimpleHTTPServer
```

## 4. Make changes to the code

### 4.1 Updating individual prosecutor profiles

To update and/or add new information to individual prosecutor pages, edit the related `.handlebars` template and `.json` file.

For example: edit `templates/attorney-general-profile.handlebars` and `public/attorney-general/_attorney-general-config.json` if you want to change the office hours of an Attorney General.

### 4.2 Run Gulp

Build out the website with Gulp. Make sure you're in the root, where the `gulpfile.js` is located.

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

Go to the page of your fork on GitHub.

Select your branch and click the pull request button.

Once accepted, your pull request will be merged with the Github Pages branch (`gh-pages`) and go live on the [website](https://billimarie.github.io/light-pollution).