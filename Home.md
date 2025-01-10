# Welcome to the Pega Data Scientist Tools Wiki!

The Pega Data Science tools help to analyze the value and analytical performance of applications based on Pega AI, machine learning and decisioning, such as implementations of Pega Customer Decision Hub or Pega Process AI.

The tooling consists of scripts, applications and libraries and is Open Source, not an official Pega product. We release this under the Apache 2.0 license. Pega does not make any representation or warranty with respect to this free software. It targets data scientists as well as people with a less specialized role looking more for generic insights. The tooling is all in Python currently. We have a legacy version in R that is no longer maintained, contact the authors if you want access.

Functionality includes

* A standardized [ADM Health Check](ADM-Health-Check) to get insights into the models and predictors. This Health Check can be done from a data science environment but can also, conveniently, be done from a stand-alone application. This application can generate stand-alone HTML ADM overview reports, as well as detailed reports for individual ADM models.
* [Examples/starter scripts](https://pegasystems.github.io/pega-datascientist-tools/Python/articles/Example_ADM_Analysis.html) run your own, custom, ADM datamart analysis.
* Example of a [Value Finder analysis](https://pegasystems.github.io/pega-datascientist-tools/Python/articles/vf_analysis.html) that supplements the built-in product features.
* Example analysis of the [Historical Dataset](https://github.com/pegasystems/pega-datascientist-tools/blob/master/examples/ih/Example_IH_Analysis.ipynb) that can be exported from ADM models in production.
* [Explanatory articles](https://pegasystems.github.io/pega-datascientist-tools/index.html) on ADM, Thompson Sampling etc with working examples
* For the more technical, data science oriented users there are methods and classes in [Python](https://pegasystems.github.io/pega-datascientist-tools/Python/autoapi/index.html) to work with Pega data, visualize it and more. 
* A collection of [sample plots/graphs](Graph-Gallery) for analysis of CDH, more as inspiration.

Whilst the examples are CDH oriented, the code will generalize to analyzing other Pega AI applications, such as applications based on Process AI.

# Documentation and API reference

The [documentation](https://pegasystems.github.io/pega-datascientist-tools/) contains the [API reference](https://pegasystems.github.io/pega-datascientist-tools/index.html) as well as the examples and tutorials. 

# Getting Started with the Python tools

Pega Data Scientist Tools is intended to be used with **Python 3.9 and up**.

## Installation

```python
pip install pdstools or pip3 install pdstools 
```

The tested library is uploaded to [pypi](https://pypi.org/project/pdstools/) on every release version. 
Note: If you run this within a Jupyter notebook cell, be sure to add an exclamation mark in front of the command.

To install the optional app dependencies type

`pip install --upgrade pdstools[app]` or `pip3 install --upgrade pdstools[app]`

For zsh on Mac use quotes: `pip install --upgrade pdstools'[app]'` or `pip3 install --upgrade pdstools'[app]'`


### Development branch
To instead install the development version, run the following command:
```python
pip install git+https://github.com/pegasystems/pega-datascientist-tools.git 
```

### Dependencies
- Pandas for the data structure
- Plotly >= 5.14.1 for the interactive visualisations
- Seaborn for the static visualisations
- Requests for importing data through a direct link
- Jupyterlab for jupyter notebook support
- Ipywidgets for interactive notebook widgets
- Pyarrow for faster data loading
- Polars for faster data processing

### Optional dependencies
- Dot for visualising ADM Trees

### Compatibility
The current version of the Python files is tested on Python versions 3.8 and 3.9 and 3.11. We recommend using plain notebooks or notebooks within VSCode's notebook editor.

## Using the Python tools

After installation, you can import the **ADMDatamart** class from the pdstools package as such:
```python
from pdstools import ADMDatamart
```
The ADMDatamart class is the main class which orchestrates reading, preprocessing and visualizing of the data. For an overview of its methods, please refer to the API reference. Normally, if the dataset is exported as per [the instructions page](https://github.com/pegasystems/pega-datascientist-tools/wiki/Exporting-the-ADM-Datamart), the only path you would need to give the ADMDatamart class is the directory of that data, and it should find the filenames itself. If, for some reason, those are changed, you can of course supply those names with the 'model_filename' and 'predictor_filename' arguments. This syntax also works for subdirectories: if models.csv is in a subfolder within the datamart folder named 'modeldatafile', the argument for model_filename would be 'modeldatafile/models.csv'.


```python
simple_data = ADMDatamart("~/Downloads/CDHSample")
custom_file_names = ADMDatamart("~/Downloads/CDHSample",
    model_filename = 'models.csv',
    predictor_filename = 'binning.csv')
```

### Read CDH Sample data

The library ships with data from the CDH Sample application. You can import it using the following lines:

```python
from pdstools import datasets
CDHSample = datasets.CDHSample()
```

In the background, this imports the CDH Sample dataset from the GitHub repo directly and initializes them in an ADMDatamart class. 

### The data

Default datamart dumps contain data about the models and about the predictor binning. These are automatically detected and imported by the ADMDatamart class, so once the class is initialised you can start working directly. 

To access the raw data as imported by the ADMDatamart class as dataframes, simply call the .modelData or .predictorData properties of the initiated classes. If both model data as well as predictor data is supplied, a merge is done in the background automatically, which can also be accessed by calling .combinedData directly.

There are two main ways to subset the data: by calling the `last()` function or by supplying the `query` argument to any plotting function. The `last()` function subsets the data to only retain the last known snapshot for each model. The `query` argument applies the powerful [pandas querying functionality](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.query.html) to the data before plotting. See the Example ADM Analysis for further instructions. 

### Plots

There are a number of plotting functions included out of the box, an up-to-date overview of these plots can be found in the Graph Gallery.

It is possible to use "query" parameter in all of the methods to filter various values for better/detailed visualizations. By default, the plots are generated in Plotly - if you want to plot them using matplotlib, you can supply the 'plotting_engine = "mpl"' argument to any visualisation. Alternatively you may supply 'return_df = True' to any plotting function to retrieve the subsetted data that is used by the plots, so you can create the plots yourself.

To create a simple Bubble Chart (similar to the one in product):

```python
CDHSample.plotPerformanceSuccessRateBubbleChart()
```

<img src="/pegasystems/pega-datascientist-tools/blob/master/images/gettingstartedPythonplot1.png" width="50%">

Or to create an overview of the predictor performance across all models:

```python
CDHSample.plotPredictorPerformance(top_n=20)
```

<img src="/pegasystems/pega-datascientist-tools/blob/master/images/gettingstartedPythonplot2.png" width="80%">


## Reference and documentation
A reference to the functions available in the Python package is also available here: [Function Reference](https://pegasystems.github.io/pega-datascientist-tools/Python/autoapi/index.html).

## Contributing

See [Contributing](Contributing#contributing-to-python)

