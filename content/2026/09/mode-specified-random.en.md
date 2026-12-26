---
title: "Waiting a Random Amount of Time Based on a Mode"
date: 2026-09-12T07:10:05+09:00
tags:
- golang
- tech
---

I've been feeling quite energized lately, so I think I'll continue writing the piece where I ran out of steam in [my previous article](/2023/06/inverse-gaussian).
I'll introduce methods for controlling the trends of random values—primarily the mode—when waiting a random amount of time.
This might be straightforward if you've studied mathematics at a computer science university, but perhaps because it's too basic, there aren't many articles online covering this as practical knowledge even when searching on Google. I hope this article helps anyone who searches for terms like "random sleep mode."

## Probability Distributions That Allow Mode Control

### Controlling the Maximum and Minimum Values: Triangular Distribution

In the previous article, I introduced a method for generating random numbers with controlled expected value and variance using the inverse Gaussian distribution.
However, when waiting a random amount of time, I think what you want is the mode—that is, the value that appears most frequently.
One probability distribution that allows for direct control of the mode is the triangular distribution.
The triangular distribution is defined by three parameters—a minimum value $a$, a maximum value $b$, and a mode $c$. It is a distribution where the probability is zero at the minimum value, peaks at the mode, and returns to zero at the maximum value.

It is called the triangular distribution because its probability density function is triangular.
While it is a very simple distribution, I feel it's sufficient for applications like this. The minimum and maximum values are also easy to control via separate parameters.

The Go library gonum provides functionality to generate random numbers from various probability distributions, so it's easy to generate random numbers from a triangular distribution as well.
Since gonum is a multi-functional library that even includes plotting capabilities, I'll actually generate some numbers and plot the resulting histogram.

```go
	tri := distuv.NewTriangle(0, 10, 2, nil)
	plotHistogram(tri, "triangle_histogram.png")
```

If there is no library for the language you want to use, you might want to generate the numbers yourself using the previous method and the cumulative distribution function described in the Wikipedia article.

[Triangular distribution - Wikipedia](https://ja.wikipedia.org/wiki/%E4%B8%89%E8%A7%92%E5%88%86%E5%B8%83)

<details>
<summary>Plotting functions used below</summary>

```go
package main

import (
	"gonum.org/v1/gonum/stat/distuv"
	"gonum.org/v1/plot"
	"gonum.org/v1/plot/plotter"
	"gonum.org/v1/plot/vg"
)

const nSamples = 1_000_000
const nBins = 100

func plotHistogram(r distuv.Rander, path string) {
	plt := plot.New()
	plt.X.Min = 0
	values := make(plotter.Values, 0)
	for i := 0; i < nSamples; i++ {
		v := r.Rand()
		values = append(values, v)
	}
	hist, err := plotter.NewHist(values, nBins)
	if err != nil {
		panic(err)
	}
	plt.Add(hist)
	if err := plt.Save(8*vg.Inch, 6*vg.Inch, path); err != nil {
		panic(err)
	}
}
```

</details>

![Histogram of the triangular distribution](/img/blog/2026/09/triangle_histogram.png)

As specified, you can see that random numbers with a minimum value of 0, a mode of 2, and a maximum value of 10 are being generated.

### Extending the distribution to infinity: Chi-squared distribution

The chi-squared distribution is a probability distribution used in the chi-square test, with degrees of freedom $k$ as its parameter.
While it is used for its convenient properties in statistical testing, what we are interested in here is the mode.
The mode of the chi-squared distribution is $k-2$ when the degrees of freedom $k$ are 2 or more, making it very easy to control.
For example, if you want the mode to be 2, you can simply add 2 and set the degrees of freedom $k$ to 4.

```go
	chi := distuv.ChiSquared{K: 4}
	plotHistogram(chi, "chi_squared_histogram.png")
```

![Histogram of the chi-squared distribution](/img/blog/2026/09/chi_squared_histogram.png)

Values greater than the mode exhibit a gradual decrease in probability.

### Avoiding values below the mode: Exponential distribution

The exponential distribution has $\lambda$ as its parameter, and its mode is always 0.
By shifting the values by adding the desired mode value $m$, you can create a distribution with an arbitrary mode and a range from $m$ to infinity.
In this case, the expected value is $\frac{1}{\lambda}+m$, so by adjusting $\lambda$, you can control the expected value independently of the mode.

```go
type ShiftedExponential struct {
	Rander distuv.Rander
	Shift  float64
}

func (s ShiftedExponential) Rand() float64 {
	return s.Rander.Rand() + s.Shift
}
```

```go
	exp := ShiftedExponential{
		Rander: distuv.Exponential{Rate: 1},
		Shift:  2,
	}
	plotHistogram(exp, "shifted_exponential_histogram.png")
```

![Histogram of the shifted exponential distribution](/img/blog/2026/09/shifted_exponential_histogram.png)

## Conclusion

In this article, we introduced three probability distributions as ways to control the mode when waiting for random amounts of time.
I hope you find this useful.