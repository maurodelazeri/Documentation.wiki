**Sortino ratio**

In many ways, the Sortino ratio is a better choice, especially when measuring and comparing the performance of managers whose programs exhibit positive skew in their return distributions. The Sortino ratio is a modification of the Sharpe ratio, using downside deviation rather than standard deviation as the measure of risk — i.e., only those returns falling below a user-specified target (&quot;Desired Target Return&quot;) or required rate of return are considered risky (see &quot;Good news, bad news&quot;).

![](https://github.com/maurodelazeri/Documentation/blob/master/images/sortino/sortino_1.png)

It is interesting to note that even Nobel laureate Harry Markowitz, when he developed Modern Portfolio Theory (MPT) in 1959, recognized that because only downside deviation is relevant to investors, using it to measure risk would be more appropriate than using standard deviation. However, he used variance (the square of standard deviation) in his MPT work because optimizations using downside deviation were computationally impractical at the time.

In the early 1980s, Dr. Frank Sortino had undertaken research to come up with an improved measure for risk-adjusted returns. According to Sortino, it was Brian Rom&#39;s idea at Investment Technologies to call the new measure the Sortino ratio. The first reference to the ratio was in _Financial Executive Magazine_ (August 1980) and the first calculation was published in a series of articles in the _Journal of Risk Management_ (September 1981).

The Sortino ratio, S, is defined as:

![](https://github.com/maurodelazeri/Documentation/blob/master/images/sortino/sortino_2.png)

where

- R is the average period return;
- T is the target or required rate of return for the investment strategy under consideration (originally T was known as the minimum acceptable return, or MAR. In his more recent work, MAR is now referred to as the Desired Target Return).
- TDD is the target downside deviation.

The target downside deviation is defined as the root-mean-square, or RMS, of the deviations of the realized return&#39;s underperformance from the target return where all returns above the target return are treated as underperformance of 0. Mathematically:

Target Downside Deviation =

![](https://github.com/maurodelazeri/Documentation/blob/master/images/sortino/sortino_3.png)

where

Xi = ith return

N = total number of returns

T = target return

The equation for TDD is very similar to the definition of standard deviation:

Standard Deviation =

![](https://github.com/maurodelazeri/Documentation/blob/master/images/sortino/sortino_4.png)

where

Xi = ith return

N = total number of returns

u = average of all Xi returns.

The differences are:

1. In the target downside deviation calculation, the deviations of Xi from the user selectable target return are measured, whereas in the Standard Deviation calculation, the deviations of Xi from the average of all Xi is measured.
2. In the target downside deviation calculation, all Xi above the target return are set to zero, but these zeros still are included in the summation. The calculation for Standard Deviation has no Min() function.

Standard deviation is a measure of dispersion of data around its mean, both above and below. Target downside deviation is a measure of dispersion of data below some user-selectable target return with all above target returns treated as underperformance of zero. Big difference.