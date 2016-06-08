In OpenIPSL we have implemented a Continuous Integration (CI) workflow that includes syntax checking, [model checking] and regression testing. To generate references, we use either PSAT or PSS/E, because we want to give users the confidence that our library will give the same quality of outputs as standard simulation tools from our field. If you are unfamiliar with regression testing, [here](http://www.modelon.com/blog/articles/regression-testing-as-an-enabler-for-excellence-in-model-development/) you can find an article that explains very nicely why this is important!

Keeping this in mind, and as a general practice, any modification related to the structure of the library, the naming conventions, the 'NonElectrical' package should first be suggested in a new issue in the internal issue tracker of the repository. This will allow the team managing the repository to review the suggested changes, and discuss the motivation behind them.

Addition of a new component model, can be made directly in the form of a pull request to the repository.
However, to facilitate the integration of the model in the library, it is highly recommended to follow the development best practices [Link coming soon...]. For the time being, here are some basic guidelines to follow:

When you submit a pull request, please open an "issue", and include links to get:
- Info from [checking your model](http://www.maplesoft.com/products/maplesim/modelicachecker/) against the Modelica language standard.
- A short report describing your component model, as well as the validation test.
- The source files that you used to validate your model against a reference tool.
- If the model is entirely new, and there is NO reference model to check against, some measurements could be useful...
- The data files to plot the comparison figures and compute the quantitative validation metrics.
