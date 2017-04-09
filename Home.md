*Light Pollution* is a database of U.S. prosecutors. An oversight project, Light Pollution displays information related to national and local prosecutors.

## Resources

- Website: [Light Pollution](https://billimarie.github.io/light-pollution)
- Research: [`research` branch](https://github.com/billimarie/light-pollution/tree/research)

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

light-pollution requires SimpleHTTPServer. To check if you have [Python](https://www.python.org/downloads/):

```
python --version
```

Go to the light-pollution repository and view the gh-pages branch ([link](https://github.com/billimarie/light-pollution/tree/gh-pages)).

Spin up a quick server:

```
python -m SimpleHTTPServer
```