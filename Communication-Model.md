## The linear model - varying _nr_ and _cpr_
First, a number of benchmark tests was dry-ran, with the following parameters:
* name: "test"
* num-cells-per-rank: _cpr_
* num-ranks: _nr_
* num-synapses: 1000
* duration: 100
* min-delay: 10
* spike-frequency: 100
* realtime-ratio: 0.1

The parameters _nr_ and _cpr_ take values from the sets (1, 4, 10, 40, 100, 400, 1000, 4000, 10000) and (100, 250, 1000, 2500, 10000), respectively, which yields a total of 9*5=45 tests. The times _t_ all the programs spent in the **walkspikes** process were measured and a graph _t(nr\*cpr)_ was plotted. For visibility and distinguishability, logarithms were taken for both the input and output data. From this graph, the data sets corresponding to test runs with the same _cpr_ were identified and the process was repeated for those with same _nr_, with the following results:

![](https://gist.githubusercontent.com/8Stefan/30d21a07bfa606f8a2d848fed90749e2/raw/ce716ad8bfcd7041641c19fefa7233df053ab157/SameNRGraph.svg)

![](https://gist.githubusercontent.com/8Stefan/628f440aef6fdca2969f6258dbdbb2e6/raw/4a1d26c221c6e89edb8af86f31e5bcbeca709421/SameCPRGraph.svg)

The preliminary goal was to fit all those lines linearly in order to create an appropriate function which would return the expected execution time, given _cpr_ and _nr_ as a final product. After fitting the mentioned data sets and analyzing the linear functions, two things have been observed:
* The slope of the lines has no visible correlation with _cpr_ on _nr_ (on appropriate graphs) - thus, it was concluded that the slope is constant (_c1_ for the same-_cpr_ graph and _r1_ for the same-_nr_ graph, both taken as the mean of the slopes), albeit subject to fluctuations.
* The intersections of the functions with the Y-axis seem to be somewhat equidistant - it was assumed that they are linear with _log(cpr)_ and _log(nr)_, appropriately.

In order to tackle Y-axis intersections, their coordinates were plotted against _log(nr)_ (likewise for _log(cpr)_):

![](https://gist.githubusercontent.com/8Stefan/52f4a7c98ed056953e2bdfa73508a15c/raw/6b976a5dfc35449d8e44b58dd17445b9243b58c5/YRanksGraph.svg)

These plots provided another two pairs of constants, describing the linear functions used on the graphs:
* _c21_ for the new function's slope, same-_cpr_ graph
* _c22_ for the new function's intersection with Y-axis, same-_cpr_ graph
* _r21_ for the new function's slope, same-nr graph
* _r22_ for the new function's intersection with Y-axis, same-_nr_ graph

Now the fits on the initial two graphs are parametrized - for given _nr_, _cpr_, and _p_ corresponding to the X-axis value:
* The lines connecting measurements with same _nr_ are fitted as: _r1/*p+r21*log(nr)+r22_
* The lines connecting measurements with same _cpr_ are fitted as: _c1/*p+c21*log(cr)+c22_
The intersections of these parametrized functions are illustrated in the image below:

![](https://gist.githubusercontent.com/8Stefan/65dd6a4c4bb79b9628f36294dce6f84c/raw/aa658654e9c2879499da05ce0e16ed73eaa87d7b/TwoFitGraph.svg)

They provide us with the values of _p_ corresponding to the given _nr_ and _cpr_, which are then plugged in either of the parametrized functions in order to get the appropriate Y-axis value. This is the logarithm of the expected execution time, and thus the final expression (in Wolfram Mathematica) is:

![](https://gist.githubusercontent.com/8Stefan/368e4d4eae66b2c4d55352761b5dbce2/raw/e7adabef6fab99e49f143821dc8f7587e8069cd1/FinalExpression.svg)

These results were compared to the measured ones in the following graph, where blue dots represent the measured execution times, whereas the red ones represent the estimates: ![](https://gist.githubusercontent.com/8Stefan/fc4f68310ca135644ec4cad5fcf81f7c/raw/9dbd23c68c22301d84835259b2a2a03328a7e1c9/ComparisonGraph.svg)

Despite the two sets of points being clearly correlated, the error of the model increases when we go back to the original data values, instead of the logarithms. This is neatly summarized in a table:

![](https://gist.githubusercontent.com/8Stefan/37edca8a1bb54986fce664028a818718/raw/50f6b16103b0cba6c24f9744b9d96a8324bc0280/SummaryTable.svg)

## The nonlinear model
In this model, our simulation is considered to be ran on only one rank (_nr = 1_) and time is modelled as a function of _ns_ and _cpr_. At first, an approach similar to the previous model was followed, where data points were grouped by one of their arguments (slicing). Afterwards, a two-variable fit was computed based on the expected behaviour of the program, as well as conclusions from slicing.

Three steps of spike exchange should be considered in order to calculate the complexity expectation:
1. Sorting the spikes from the previous epoch - _O(sp_ * _log(sp)) = O(cpr_ * _nr_ * _log(cpr_ * _nr))_
2. Looking for events caused by the spikes in local connection tables - _O(sp_ * _log(cpr_ * _ns))_ (note: here, instead of _ns_, the number of connections per cell should be used, albeit in this model the two are equivalent)
3. Merge event cues with pending events for each cell - _O(sp)_, roughly

The slicing plots are shown in the images below, taking only a fraction of all the data points for distinguishability.

![](https://gist.githubusercontent.com/8Stefan/620a0318c713769f3b20fc4ea6ca7471/raw/f47646d57f036c92109153b40921d972aeb2c25a/SameCPRGraph2.svg)

![](https://gist.githubusercontent.com/8Stefan/0bf3bb47d2e7672face5fdb18b4ee675/raw/a65e9387a073f74204d6e96b316840bd9dd398a5/SameNSGraph2.svg)

For the first plot (points grouped by same _ns_), a linear fit seems to be adequate, with very nice and predictable behaviour of its coefficients (not presented for conciseness). The second plot is fitted as a sum of a linear and a logarithmic term. This assumption is according to the expectations, since before taking the logarithm of the data set, an _n*log(n)_ dependence was expected. This produced three new plots, describing the behaviour of the terms' coefficients for different _cpr_:

![](https://gist.githubusercontent.com/8Stefan/b75d6401876b974de86c00291d9b811e/raw/d17827020c70caccca8f8949fff9b0b295980529/SynapsesN_CPR.svg)

![](https://gist.githubusercontent.com/8Stefan/ef6b02da5a5b1723f8e5330236da71df/raw/d85fba1433b785bbcede4b626c9cbbf02adf8396/SynapsesK_CPR.svg)

![](https://gist.githubusercontent.com/8Stefan/563452ee9df99554f35bb5defa6922e8/raw/ae277b5306dae83e424e685315aec89ede9be896/SynapsesL_CPR.svg)

All three parameters exhibit a change of behaviour at _log CPR ≈ 3.1_. This is attributed the lowest cache memory being filled up.

Next, a new set of data was obtained by running the benchmark on Piz Daint. It was directly fitted using the NonLinearModelFit function in Wolfram Mathematica. The aforementioned change in behaviour is handled using a step function, with the location of the step also being a parameter Mathematica is looking for, with the condition that the fit function is continuous. It has been calculated that it cannot be expected for the derivative of the function to be continuous as well, since it will, due to the nature of the model, produce two identical functions on both sides of the step function, that is, no change in behaviour at all. The fit, while being quite close to the original data, doesn't yield expected results as to the kink, as the program predicts that it lies at _CPR ≈ 5000_ and forcibly limiting it inside the interval of _[1000, 2000]_ produces much worse results. The fit (navy blue) and the measured data (bright orange) are plotted in the following image:

![](https://gist.githubusercontent.com/8Stefan/56a0bc4a421bae9e9e5caff8bea067d3/raw/32ea5cf531f499837e63f86a631e7c7e1bd2baa9/3DPlotComparison.svg)