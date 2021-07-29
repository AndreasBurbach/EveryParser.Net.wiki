

## Constants
### Math constants
Euler Number: **e**

Pi: **pi**

### DateTime constants
Current date and time: **DateTime.Now***  

## Default Math Functions

Returns the absolute value of a number.
`Abs(number)`

Returns the angle whose cosine is the specified number.
`ACos(number)`

Returns the angle whose hyperbolic cosine is the specified number.
`ACosH(number)`

Returns the angle whose sine is the specified number.
`ASin(number)`

Returns the angle whose hyperbolic sine is the specified number.
`ASinH(number)`

Returns the angle whose tangent is the specified number.
`ATan(number)`

Returns the angle whose tangent is the quotient of two specified numbers.
`ATan2(number, number)`

Returns the angle whose hyperbolic tangent is the specified number.
`ATanH(number)`

Returns the cube root of a specified number.
`Cbrt(number)`

Returns the cosine of the specified angle.
`Cos(number)`

Returns the hyperbolic cosine of the specified angle.
`CosH(number)`

Returns the smallest integral value that is greater than or equal to the specified decimal number.
`Ceilling(number)`

Returns `value` clamped to the inclusive range of `min` and `max`.
`Clamp(number, number, number)`


`CrossSum(number)`

Returns **e** raised to the specified power.
`Exp(number)`

Returns the largest integral value less than or equal to the specified decimal number.
`Floor(number)`

Returns the natural (base **e**) logarithm of a specified number.
`Log(number, number)`

Returns the base 2logarithm of a specified number.
`Log2(number)`

Returns the base 10 logarithm of a specified number.
`Log10(number)`

Returns the larger of two decimal numbers.
`Max(Array<number>)`
`Max(number, number)`

Returns the smaller of two decimal numbers.
`Min(Array<number>)`
`Min(number, number)`

Returns a specified number raised to the specified power.
`Pow(number, number)`

Rounds a decimal value to the nearest integral value, and rounds midpoint values to the nearest even number.
`Round(number)`

Rounds a decimal value to a specified number of fractional digits, and rounds midpoint values to the nearest even number.
`Round(number, number)`


`Root(number, number)`

Returns the sine of the specified angle.
`Sin(number)`

Returns the hyperbolic sine of the specified angle.
`SinH(number)`

Returns the square root of a specified number.
`Sqrt(number)`

Returns the tangent of the specified angle.
`Tan(number)`

Returns the hyperbolic tangent of the specified angle.
`TanH(number)`

Calculates the integral part of a specified decimal number.
`Truncate(number)`

Computes the p-Norm.
`Norm(Array<number>, number)`

Calculates the L2 norm of the vector, also known as Euclidean norm.
`EulerNorm(Array<number>)`

Calculates the infinity norm of the vector.
`MaxNorm(Array<number>)`

Returns the greatest common divisor ( `gcd` ) of two integers using Euclid's algorithm.
`Gcd(number, number)`

Returns the least common multiple ( `lcm` ) of two integers using Euclid's algorithm.
`Lcm(number, number)`

Computes the dot product between two vectors.
`DotProduct(Array<number>, Array<number>)`

Computes the binomial coefficient: n choose k.
`Binomial(number, number)`

Trigonometric principal Arc Cotangent in radian
`ACot(number)`

Hyperbolic Area Cotangent
`ACotH(number)`

Trigonometric principal Arc Cosecant of this `Complex` number.
`ACsc(number)`

Hyperbolic Area Cosecant
`ACscH(number)`

Trigonometric principal Arc Secant in radian
`ASec(number)`

Hyperbolic Area Secant
`ASecH(number)`

Trigonometric Cotangent of an angle in radian, or adjacent / opposite. Reciprocal of the tangent.
`Cot(number)`

Hyperbolic Cotangent
`CotH(number)`

Trigonometric Cosecant of an angle in radian, or hypotenuse / opposite. Reciprocal of the sine.
`Csc(number)`

Hyperbolic Cosecant
`CscH(number)`

Trigonometric Secant of an angle in radian, or hypotenuse / adjacent. Reciprocal of the cosine.
`Sec(number)`

Hyperbolic Secant
`SecH(number)`

  
## Statistic Math Functions
Estimates the unbiased population covariance from the provided samples. On a dataset of size N will use an N-1 normalizer (Bessel's correction). Returns NaN if data has less than two entries or if any entry is NaN.
`CoVariance(Array<number>, Array<number>)`

Evaluates the sample mean, an estimate of the population mean. Returns NaN if data is empty or if any entry is NaN.
`Mean(Array<number>)`

Estimates the sample median from the provided samples.
`Median(Array<number>)`

Computes the Pearson Product-Moment Correlation coefficient.
`Pearson(Array<number>, Array<number>)`

Estimates the tau-th quantile from the provided samples. The tau-th quantile is the data value where the cumulative distribution function crosses tau. Approximately median-unbiased regardless of the sample distribution.
`Quantil(Array<number>, number)`

Computes the Spearman Ranked Correlation coefficient.
`Spearman(Array<number>, Array<number>)`

Estimates the unbiased population standard deviation from the provided samples. On a dataset of size N will use an N-1 normalizer (Bessel's correction). Returns NaN if data has less than two entries or if any entry is NaN.
`Std(Array<number>)`

Estimates the unbiased population variance from the provided samples. On a dataset of size N will use an N-1 normalizer (Bessel's correction). Returns NaN if data has less than two entries or if any entry is NaN.
`Variance(Array<number>)`

  

## Default Functions

`Concat(string, string)`
`Concat(Array<object>, Array<object>)`


`Count(string)`
`Count(Array<object>)`


`Distinct(string)`
`Distinct(Array<object>)`


`Difference()`


`HasDuplicates(string)`
`HasDuplicates(Array<object>)`


`DateTime()`


`Except()`


`IndexOf()`


`Lower(string)`


`Reverse(string)`
`Reverse(Array<object>)`


`Upper(string)`


`HasAny(object)`


`Sort(string)`
`Sort(Array<object>)`


`Trim(string)`
`Trim(Array<object>)`

## Check Type Functions

`IsString(object)`


`IsNumber(object)`


`IsBoolean(object)`


`IsDatetime(object)`


`IsArray(object)`


`IsNull(object)`


`IsWhitespace(string)`

## Converter Functions

`ToNumber(object)`


`ToString(object)`


`ToBoolean(object)`


`ToArray(object)`

Converts a degree (360-periodic) angle to a grad (400-periodic) angle.
`DegreeToGrad(number)`

Converts a degree (360-periodic) angle to a radian (2*Pi-periodic) angle.
`DegreeToRadian(number)`

Converts a grad (400-periodic) angle to a degree (360-periodic) angle.
`GradToDegree(number)`

Converts a grad (400-periodic) angle to a radian (2*Pi-periodic) angle.
`GradToRadian(number)`

Converts a radian (2*Pi-periodic) angle to a degree (360-periodic) angle.
`RadianToDegree(number)`

Converts a radian (2*Pi-periodic) angle to a grad (400-periodic) angle.
`RadianToGrad(number)`


## Random functions

`RndDecimal(number)`
`RndDecimal(number, number)`
`RndDecimal(number, number, number)`


`RndInteger(number)`
`RndInteger(number, number)`
`RndInteger(number, number, number)`


### Credits
Some of the descriptions are from the [Microsoft](https://docs.microsoft.com/de-de/dotnet/api/system.math) and [Math.Net](https://numerics.mathdotnet.com/api/MathNet.Numerics/) documentations, cause the functions based on their implementations.