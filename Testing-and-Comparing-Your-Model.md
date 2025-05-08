On this page:

* [Overview](#overview)
* [Defining Checks](#defining-checks)
* [Defining Comparisons](#defining-comparisons)
* [Measuring Performance](#measuring-performance)

## Overview

SDEverywhere includes extensive QA (quality assurance) packages and tools that are collectively known as "model-check".
The model-check tool can run as you develop your model, either locally on your machine or in the cloud in a continuous integration environment (or both).

With model-check, there are two kinds of tests:

* _Checks_ are objective tests of a model's behavior.
  * These are "objective" in the sense that they always provide a yes/no or right/wrong answer.
  * Check tests are good for verifying that a model conforms to some expectations or ground truths.
  * They can help catch bugs and unintentional changes that might otherwise go undetected.
  * Here are a few examples of useful checks defined for En-ROADS (but there are countless other examples that will vary from model to model):
    * Stocks should never be negative
    * The population variable values should be within +/- 5% of the historical population data for the years 1900-2025
    * The population variable values should be between 8 billion and 12 billion for all defined input scenarios
    * The temperature variable values should always be lower with input scenario X (e.g., with a carbon tax) than with input scenario Y (e.g., a baseline scenario with no carbon tax)

* _Comparisons_ are subjective tests of the behavior of two versions of the same model.
  * These are "subjective" in the sense that they don't usually provide a right/wrong answer and are subject to interpretation by the modelers.
  * Comparison tests are good for making sense of how a change to the model impacts the output values of that model under a wide variety of input scenarios.
  * Comparison tests allow for exercising a model under many different scenarios in a short amount of time.
  * The model-check report orders the results so that the most significant changes are at the top, and the results are color coded to help you see at a glance what outputs have changed the most compared to the base/reference/previous version of the model.
  * Here are a few examples of useful comparisons defined for En-ROADS (and as with check tests, there are countless other examples depending on your model):
    * Baseline scenario (all inputs at default)
    * All inputs at their {min,max}imum values (all at once)
    * All main sliders at the {min,max}imum values (all at once)
    * Each individual input at its {min,max}imum value (while others are at default)
    * Low, medium, and high carbon price (for testing values between "min" and "max")
    * Fossil fuel phase out (multiple "reduce new infrastructure sliders" set together)

## Defining Checks

Coming soon...

## Defining Comparisons

Coming soon...

## Measuring Performance

Every model-check report includes a table summarizing the size and run time (speed) of the two versions of your generated model being compared.

For example:<br>
<img width="1108" alt="Image" src="https://github.com/user-attachments/assets/0183377a-3ff8-443b-9576-53fdf19dfef6" />

If you click on the blue and red "heat map" to the right side of that table, it will open a performance testing page:<br>
<img width="672" alt="Image" src="https://github.com/user-attachments/assets/0c41d7a5-264a-4058-91b0-b1e00a76084c" />

Click on the "Run" button a few times to get a sense of how the run times compare for the two versions of the model.
(Note that it's currently a somewhat hidden feature, so the UI is not fully polished.)

The heat map display is useful for seeing the average time and distribution of outlying samples.
To ensure consistent results, it is recommended to run performance tests when your computer is "quiet" (idle).
