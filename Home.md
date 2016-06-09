Welcome to **OpenIPSL** - The Open-Instance Power System Library.

This wiki is the main source of documentation for **developers** working with (or contributing to) the **OpenIPSL** project.

Please browse through the side bar on the right to consult the Wiki.

## OpenIPSL Basics

The OpenIPSL or Open-Instance Power System Library is a [Modelica](https://www.modelica.org) library, fork of of the [iTesla Power System Library](https://github.com/itesla/ipsl) developed and maintained by the [SmarTS Lab](https://www.kth.se/en/ees/omskolan/organisation/avdelningar/epe/research/smart-transmission-systems-laboratory-smarts-lab-1.627203) research group, collaborators and friends (contributions are welcome!).

The library contains a set of power system component models and test power system networks adopting the "phasor" modeling approach. Time-domain [simulations](https://build.openmodelica.org/Documentation/OpenModelica.Scripting.simulate.html) can be carried out using a Modelica-compliant tool, which may also allow to do other computations on the model, for example, [linearization](https://build.openmodelica.org/Documentation/OpenModelica.Scripting.linearize.html) for eigen-analysis and other purposes. 

All models in a Modelica library require 'initial guess' values that should come from a solution of the steady state of the overall model. From these values, a Modelica tool solves the initialization problem for all algebraic and differential - state variables. 
There are many ways to provide 'initial guess' values, but following the standard "workflow" in power system analysis practice, all models in OpenIPSL are programmed in such way that by [introducing a 'power flow' solution (from another tool)](https://github.com/SmarTS-Lab/Raw2Record), the 'initial guess' is computed as a parameter within each model and are provided into the initial equations that are used to solve the overall initialization problem. See [this paper](http://www.ep.liu.se/ecp/article.asp?issue=119&article=010&volume=) for a more detailed explanation.

Almost all of our models have been developed to provide the same response than a "reference" power system simulation tool, e.g. [PSAT](http://faraday1.ucd.ie/psat.html) and [PSS/E](http://w3.siemens.com/smartgrid/global/en/products-systems-solutions/software-solutions/planning-data-management-software/planning-simulation/pages/pss-e.aspx). You can use these tools to create a power flow solution for your network. If you do not have access to these tools or do not want to use them, there are several power flow solvers available on Github. Future work in the OpenIPSL effort will include to generate Modelica "records" from open source power flow solvers such as [GridCal](https://github.com/SanPen/GridCal) or [PyPSA](https://github.com/FRESNA/PyPSA).

## Questions or need help?
Check out our [[Talk-to-us]] page for different ways of getting in touch.
