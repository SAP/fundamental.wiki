# Process
`Package.json` scripts to build the documentation, generate icons, package the library, etc.

The project is organized around two primary outputs:
1. The Fundamental package available for `node`
2. The Fundamental documentation website

Each output has specific needs that involve coordinating multiple tasks, e.g., optimizing SVGs, compiling SASS, copying resources, etc.

## The package
* Inputs: `scss`,
* Outputs: `dist`

### Generate the package
`npm run build` or `npm run build:prod`

## The docs
* Inputs: `docs`
* Outputs: `docs/_site`

The documentation uses Jekyll to generate a static site. Dependencies on packaging tasks should be very clearly defined in the main build task, i.e., build the package before including it into the website. 

### Generate the documentation
`npm run docs`, to serve the documentation site locally, `npm start`

## The dev
Local development requires a server and includes watch tasks which auto-compiles files and refreshes the browser.

### Start the server
`npm run start:playground`

# Contributing components
Each component requires several files. A script is available to generate the test files.

`gulp create --component COMPONENT-ID`

## The files
Assuming "foo" is the component, the following are created:
* `src/styles/foo.scss` is a SASS template with an example BEM structure, includes sample elements and states
* `src/styles/components.scss` is appended with `@import "components/foo.scss"`
* `test/templates/foo/data.json` defines properties, modifiers, states and aria options (i.e., a primitive schema) for the component
* `test/templates/foo/component.njk` is Nunjucks macro with a basic constructor
* `test/templates/foo/index.njk` imports above macro and data file to output the base component

> Read more about the `test` framework and [Simple visual testing](https://github.com/SAP/fundamental/blob/master/test/README.md#simple-visual-testing)

Run `npm run start:playground`. Navigate to `localhost:3030/foo` to see the page.

> Note: The server must be restarted if `data.json` changes.
