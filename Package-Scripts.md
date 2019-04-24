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