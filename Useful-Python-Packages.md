# Useful Python Packages
This page summarizes a variety of useful python packages with a link to the package as well as a short description of what it is useful for.

***


### 1. Data Analysis
1. [Pandas profiling](https://github.com/pandas-profiling/pandas-profiling): Automatically generates standard data exploration analysis for pandas dataframes (e.g. columns, missing values, histograms, ...) with just one line of code. You can interact with the results direclty in jupyter notebooks or export them as html report. Great for a first look at your data before diving into further analyses.

### 2. Experimental Logging
1. [Weights and Biases](https://www.wandb.com/): Provides a framework to track compare and visualize ML experiments. Integrates with all major ML frameworks.
2. [Sacred](https://sacred.readthedocs.io/en/stable/): General framework to configure, organize, log and reproduce computational experiments (i.e. also physical simulations, not just ML models). Stores all configurations, codefiles and experimental results automatically in a Databse. Can be visualized by using Scared Board.
3. [Neptune](https://neptune.ai/): TODO

### 3. Managing Configurations
1. [Hydra](https://hydra.cc/docs/intro): Allows you to dynamically create a hierarchical configuration. It also allows you to override defaults through config files and the command line. It also allows you to run mutliple runs with different configurations from a simple command line call. Under the hood it creates configuration objects which are OmegaConf DictConfigs (see below).
2. [OmegaConf](https://omegaconf.readthedocs.io/en/2.0_branch/): YAML based hierarchical configuration system that allows to merge configurations from multiple sources (e.g. files, CLI arugments, environment variables, ...) and creates a consistent API regardless of how the config was generated.

### 4. Visualization
1. [Folium](https://python-visualization.github.io/folium/index.html): For creating interactive maps in jupyter notebooks and exporting them to html. Convenient if you have to quickly and interactively visualize spatial data.
2. [matplotlib and seaborn](https://medium.com/@aaaanchakure/data-visualization-a6dccf643fbb)
3. [ipygany](https://blog.jupyter.org/ipygany-jupyter-into-the-third-dimension-29a97597fc33) Third dimension
4. [ipympl](https://github.com/matplotlib/ipympl) renders matplotlib interactive
5. [ipyleaflet](https://ipyleaflet.readthedocs.io/en/latest/) for interactive maps in Jupyter notebooks
6. [geemap](https://github.com/giswqs/geemap) for interactive plotting based on ipyleaflet and Google Earth Engine
7. [voila](https://voila.readthedocs.io/en/stable/using.html) turns Jupyter notebooks into standalone web applications
8. [tqdm](https://pypi.org/project/tqdm/) endlessly customisable progress bars for loops that may be faster than print statements
### 5. Debugging
1. [Interactive Python Debugger](https://docs.python.org/3/library/pdb.html): Allows you to walk through your code interactively instead of having to "print-debug". Also works nicely in notebooks. For additional syntax highlighting look at [ipdb](https://pypi.org/project/ipdb/).