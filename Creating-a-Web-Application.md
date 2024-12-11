This page provides the latest guidance on creating a web application using SDEverywhere.

On this page:

* [Recommended Project Structure](#recommended-project-structure)
* [Local Development](#local-development)
* [Building and Deploying](#building-and-deploying)
* [Testing and Comparing](#testing-and-comparing)
* [Troubleshooting](#troubleshooting)

## Recommended project structure

It is recommended that you develop your Vensim model and web application code together in the same Git repository.
This makes it easy to track history and ensure that changes to your model will work with your application, and vice versa.

If you use the `create` script as described in the ["Quick Start"](https://github.com/climateinteractive/SDEverywhere) instructions, it will create directories and files that match the recommended directory structure:

```
{my-project}/

  config/
    graphs.csv
    inputs.csv
    ...

  model/
    {my-model}.mdl
    checks/
      checks.yaml
    comparisons/
      comparisons.yaml

  packages/
    app/
    core/
    ... (you can add others to better modularize your project, like `graph`, `ui`, `check-bundle`, etc)

  package.json
  sde.config.js
  ... (you can add other config files for e.g., prettier, eslint, GitHub Actions)
```

The key elements are:

* `config` folder: contains the CSV files that you can edit to customize your graphs, sliders, and more
* `model` folder: contains your Vensim model along with model check and comparison definitions 
* `core` library package: wraps the generated JS model and exposes the core configuration for your model
* `app` package: contains source code for your web application that you can customize to your liking
* `sde.config.js` file: contains the configuration that controls how SDEverywhere converts your Vensim model to JS code and sets up the build plugins

The default project template created by the "Quick Start" instructions contains the source code for a a very simple web application that uses the jQuery framework.
We chose jQuery as a sort of "lowest common denominator" framework; the code is easy to read and understand, but there are better, more modern web frameworks that may be suitable for your project.

You are free to choose whatever framework you are most comfortable with, or no framework at all!
At Climate Interactive, we use [Svelte](https://svelte.dev/) to develop our En-ROADS and C-ROADS simulators.
Other projects have successfully built applications that combine SDEverywhere with other frameworks like React and Vue.
No matter which framework you choose, you should be able to build on top of the `@sdeverywhere` npm packages, which present TypeScript/JavaScript APIs that can be used to build and run your model.

## Local Development

## Building and Deploying

## Testing and Comparing

When developing a model and web application in tandem, it is very helpful to see how model changes affect the behavior of the model as compared to a previous version.
The previous version could be the latest version from your primary (e.g., `main`) branch, or it could be the previous commit on your feature branch, or it could be some known stable/release version.

For any of these cases, you can use the `@sdeverywhere/plugin-check` package to run checks and comparisons and generate a report that allows you to see at a glance how the model behavior has changed.
You can run this "model-check" tool locally in parallel with your app, and you can also run it as part of your continuous integration setup (e.g., on GitHub Actions) so that the reports can be shared with others.

For more details, consult the [[Testing and Comparing Your Model]] page.

## Troubleshooting

This section details some error messages that can appear when building a model/application with SDEverywhere.

### Error: More than one string with key=graph_001_title (or key=input_001_title)

You might encounter this error when adding new graph or slider rows to the `config/graphs.csv` or `config/inputs.csv` files.
The values in the `id` column in those csv files need to be unique, so if you forget to assign a unique identifier for each row, the builder will report this error.

To fix the issue, change the `id` value for each row to ensure that they are all unique.
