# Statistics glossary

## Population
The entire group which we want to study. Usually, we do not have access to the data for the entirety of this group.

## Sample
A subset of the population. If the sample is _representative_, we can use it to make _inferences_ about the population. A lot of classical statistics deals with this subject. There's various strategies to make a sample representative, the simplest of which is drawing it completely at random from the population. If the sample is not representative, we speak of sample _bias_. The rare case where the sample is actually the entire population is called a _census_.

## Mean
The _mean_ is just another name for average value. So the _sample mean_ is simply the average over all data points. The mean of quantity x is often denoted with a bar:
![f1]
Here we have assumed that the sample consists of n data points.

## Variance
The _variance_ is a measure or _spread_ in the data. It is found by averaging over the square of the distance from the mean:
![f2]
Note that the "averaging over" is not technically true, as there's n-1 in the denominator rather than n. The reason for this is essentially that we cannot estimate spread in data from one data point alone, so we need at least two points not to "get infinity" by dividing by zero.

## Standard deviation
Variance measures spread, but has the advantage of having the units of x squared. This makes interpretation harder. For instance measuring the heights of a group of persons and having the measure of spread be an area (length squared) seems unintuitive. So often, the _standard deviation_ - which is just the square root of the variance - is used instead.

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\bar{x}=\frac{1}{n}\sum_{n=1}^n x_i
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=\textrm{var}(x)=\frac{1}{n-1}\sum_{i=1}^n(x_i-\bar{x})^2