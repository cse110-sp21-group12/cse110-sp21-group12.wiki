## JSDocs
Our JSDocs documentation is hosted [here](https://dustinlin.github.io/110Group12JsDocs/). Our GitHub Actions pipeline generates documentation on push to branch `main` and hosts them on a separate repo's GitHub pages. You can find the repo [here](https://github.com/DustinLin/110Group12JsDocs). 


## Naming and Style Contentions
For this project we decided to use *camelCase* for variable naming, and file names will be in capital letters (eg: "YearlyOverview"). In the `source` directory, we have folders corresponding to each page of the website (eg: "Index", "Login", "DailyOverview") as well as a folder containing the backend API and tests (in "Backend" and "Tests" respectively). Inside each folder contains the HTML, CSS, and JavaScript files needed for each page. In addition there is a "Images" folder in `source` that contains the images/logos each of the pages use. 

### Files 

Files hould be named `[PageName].html`, `[PageName]Styles.css`, and `[PageName]JS.js` inside each folder for clarity. Web component files can remain in lower case (eg: "goals.js"). 

### Branches

Each branch (excluding "main", "development", "testing") should be linked with a corresponding Github issue via its name. The general format is `[brief description of issue]-I[issue number]` eg (`notesNewline-I118`). The brief description is written in camel case.

Issue branches should be branched off `development`.

### Code Styling

* camelCase naming for variables and functions
* constants are named in ALL_CAPS in snake case
* tabs = 4 spaces
* single quotations
* semicolons included
* print width of 80

All of our configurations can be found the [eslint config file](https://github.com/cse110-sp21-group12/cse110-sp21-group12/blob/main/.eslintrc.json). We included `eslint:recommended` styling practices as well as a few of our own. Our pipeline currently runs prettier and eslint on the code inside `source/`on push, auto-fixing any issues that it finds. Additionally we have [codefactor](https://www.codefactor.io/) running on our repo to detect and styling errors as well. 


We agreed to all use *camelCase* for naming, and file names will be in capital letters (eg: `YearlyOverview`)
In the `source` directory, we have folders for each page, and each folder will contain their own files. If we end up having global css properties, then perhaps we will have a stylesheet in `source/` that other pages can reference. 


## Technology Choices

Our website uses static HTML pages instead of routing (a SPA application). Our backend is client side via [IndexDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API).


## Creating Issues

When requesting features or bugs, use the provided issue templates and labels.


## Onboarding

First clone the repo, you may also set up Prettier and eslint on your development environment. Run `npm install` in the project root directory to install development packages. Styling will mostly be taken care of via GitHub actions. Using a localhost http server (such as LiveServer or a python server) you can view the site. The IndexDB database will be connected as long as you use a supporting browser. 

