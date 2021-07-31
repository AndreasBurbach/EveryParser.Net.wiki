


## Constants
### Math constants
Euler Number: **e**

Pi: **pi**

### DateTime constants
Current date and time: **DateTime.Now***  

## Default Math Functions

Returns the absolute value of a number.

>`Abs(number)` or `Abs(Array<number>)`
>
>Example:
>> Abs(-1) 
>> => 1
>
>> Abs(2)
>>=> 2
>
>>Abs([-3,4])
>>=> [3,4]

Returns the angle whose cosine is the specified number.

>`ACos(number)` or `ACos(Array<number>)`
>
> Example:
>
>> ACos(0)
>> => 1
>
>> ACos([0, 0.5])
>> => [1, 1.04719755]

Returns the angle whose hyperbolic cosine is the specified number.
>`ACosH(number)` or `ACosH(Array<number>)`
>
> Example:
>
>> ACosH(1)
>>=> 0
>
>> ACosH([1,2]
>> => [0, 1.316...]

Returns the angle whose sine is the specified number.
>`ASin(number)` or `ASin(Array<number>)`
>
> Example:
>
>>ASin(0)
>>=> 0
>
>>ASin([0, 0.5])
>>=> [0, 0.5235...]

Returns the angle whose hyperbolic sine is the specified number.
>`ASinH(number)` or `ASinH(Array<number>)`
>
> Example:
>
>>ASinH(0)
>>=> 0
>
>>ASinH([0, 1])
>>=> [0, 0.8813...]

Returns the angle whose tangent is the specified number.
>`ATan(number)` or `ATan(Array<number>)`
>
> Example:
>
>>ATan(0)
>>=> 0
>
>>ATan([0, 1])
>> => [0, 0.7853...]

Returns the angle whose tangent is the quotient of two specified numbers.
>`ATan2(number, number)` or `ATan2(Array<number>, number)` or `ATan2(number, Array<number>)` or `ATan2(Array<number>, Array<number>)`
>
> Example:
>
>>
>>
>
>>
>>

Returns the angle whose hyperbolic tangent is the specified number.
>`ATanH(number)` or `ATanH(Array<number>)`
>
> Example:
>
>>
>>
>
>>
>>

Returns the cube root of a specified number.
>`Cbrt(number)` or `Cbrt(Array<number>)`
>
> Example:
>
>>
>>
>
>>
>>

Returns the cosine of the specified angle.
>`Cos(number)` or `Cos(Array<number>)`
>
> Example:
>
>>
>>
>
>>
>>

Returns the hyperbolic cosine of the specified angle.
>`CosH(number)` or `CosH(Array<number>)`
>
> Example:
>
>>
>>
>
>>
>>

Returns the smallest integral value that is greater than or equal to the specified decimal number.
>`Ceilling(number)` or `Ceilling(Array<number>)`
>
> Example:
>
>>
>>
>
>>
>>

Returns `value` clamped to the inclusive range of `min` and `max`.
>`Clamp(number, number, number)` or `Clamp(Array<number>, number, number)` or `Clamp(number, Array<number>, number)` or `Clamp(number, number, Array<number>)` or `Clamp(Array<number>, Array<number>, number)` or `Clamp(number, Array<number>, Array<number>)` or `Clamp(Array<number>, Array<number>, Array<number>)`
>
> Example:
>
>>
>>
>
>>
>>


>`CrossSum(number)` or `CrossSum(Array<number>)`
>
> Example:
>
>>
>>
>
>>
>>

Returns **e** raised to the specified power.
>`Exp(number)` or `Exp(Array<number>)`
>
> Example:
>
>>
>>
>
>>
>>

Returns the largest integral value less than or equal to the specified decimal number.
>`Floor(number)` or `Floor(Array<number>)`
>
> Example:
>
>>
>>
>
>>
>>

Returns the natural (base **e**) logarithm of a specified number.
>`Log(number, number)` or `Log(Array<number>, number)` or `Log(number, Array<number>)` or `Log(Array<number>, Array<number>)`
>
> Example:
>
>>
>>
>
>>
>>

Returns the base 2 logarithm of a specified number.
>`Log2(number)` or `Log2(Array<number>)`
>
> Example:
>
>>
>>

Returns the base 10 logarithm of a specified number.
>`Log10(number)` or `Log10(Array<number>)`
>
> Example:
>
>>
>>

Returns the larger of two or more decimal numbers.
>`Max(Array<number>)` or `Max(number, number)`
>
> Example:
>
>>
>>

Returns the smaller of two or more decimal numbers.
>`Min(Array<number>)` or `Min(number, number)`
>
> Example:
>
>>
>>

Returns a specified number raised to the specified power.
>`Pow(number, number)`  or `Pow(Array<number>, number)`  or `Pow(number, Array<number>)`  or `Pow(Array<number>, Array<number>)`
>
> Example:
>
>>
>>

Rounds a decimal value to the nearest integral value, and rounds midpoint values to the nearest even number.
>`Round(number)` or `Round(Array<number>)`
>
> Example:
>
>>
>>

Rounds a decimal value to a specified number of fractional digits, and rounds midpoint values to the nearest even number.
>`Round(number, number)` or `Round(Array<number>, number)` or `Round(number, Array<number>)` or `Round(Array<number>, Array<number>)`
>
> Example:
>
>>
>>


>`Root(number, number)` or `Root(Array<number>, number)` or `Root(number, Array<number>)` or `Root(Array<number>, Array<number>)`
>
> Example:
>
>>
>>

Returns the sine of the specified angle.
>`Sin(number)` or `Sin(Array<number>)`
>
> Example:
>
>>
>>

Returns the hyperbolic sine of the specified angle.
>`SinH(number)` or `SinH(Array<number>)`
>
> Example:
>
>>
>>

Returns the square root of a specified number.
>`Sqrt(number)` or `Sqrt(Array<number>)`
>
> Example:
>
>>
>>

Returns the tangent of the specified angle.
>`Tan(number)` or `Tan(Array<number>)`
>
> Example:
>
>>
>>

Returns the hyperbolic tangent of the specified angle.
>`TanH(number)` or `TanH(Array<number>)`
>
> Example:
>
>>
>>

Calculates the integral part of a specified decimal number.
>`Truncate(number)` or `Truncate(Array<number>)`
>
> Example:
>
>>
>>

Computes the p-Norm.
>`Norm(Array<number>, number)`
>
> Example:
>
>>
>>

Calculates the L2 norm of the vector, also known as Euclidean norm.
>`EulerNorm(Array<number>)`
>
> Example:
>
>>
>>

Calculates the infinity norm of the vector.
>`MaxNorm(Array<number>)`
>
> Example:
>
>>
>>

Returns the greatest common divisor ( `gcd` ) of two integers using Euclid's algorithm.
>`Gcd(number, number)`  or `Gcd(Array<number>, number)`  or `Gcd(number, Array<number>)`  or `Gcd(Array<number>, Array<number>)`
>
> Example:
>
>>
>>

Returns the least common multiple ( `lcm` ) of two integers using Euclid's algorithm.
>`Lcm(number, number)` or `Lcm(Array<number>, number)` or `Lcm(number, Array<number>)` or `Lcm(Array<number>, Array<number>)`
>
> Example:
>
>>
>>

Computes the dot product between two vectors.
>`DotProduct(Array<number>, Array<number>)`
>
> Example:
>
>>
>>

Computes the binomial coefficient: n choose k.
>`Binomial(number, number)` or `Binomial(Array<number>, number)` or `Binomial(number, Array<number>)` or `Binomial(Array<number>, Array<number>)`
>
> Example:
>
>>
>>

Trigonometric principal Arc Cotangent in radian
>`ACot(number)` or `ACot(Array<number>)`
>
> Example:
>
>>
>>

Hyperbolic Area Cotangent
>`ACotH(number)` or `ACotH(Array<number>)`
>
> Example:
>
>>
>>

Trigonometric principal Arc Cosecant of this `Complex` number.
>`ACsc(number)` or `ACsc(Array<number>)`
>
> Example:
>
>>
>>

Hyperbolic Area Cosecant
>`ACscH(number)` or `ACscH(Array<number>)`
>
> Example:
>
>>
>>

Trigonometric principal Arc Secant in radian
>`ASec(number)` or `ASec(Array<number>)`
>
> Example:
>
>>
>>

Hyperbolic Area Secant
>`ASecH(number)` or `ASecH(Array<number>)`
>
> Example:
>
>>
>>

Trigonometric Cotangent of an angle in radian, or adjacent / opposite. Reciprocal of the tangent.
>`Cot(number)` or `Cot(Array<number>)`
>
> Example:
>
>>
>>

Hyperbolic Cotangent
>`CotH(number)` or `CotH(Array<number>)`
>
> Example:
>
>>
>>

Trigonometric Cosecant of an angle in radian, or hypotenuse / opposite. Reciprocal of the sine.
>`Csc(number)` or `Csc(Array<number>)`
>
> Example:
>
>>
>>

Hyperbolic Cosecant
>`CscH(number)` or `CscH(Array<number>)`
>
> Example:
>
>>
>>

Trigonometric Secant of an angle in radian, or hypotenuse / adjacent. Reciprocal of the cosine.
>`Sec(number)` or `Sec(Array<number>)`
>
> Example:
>
>>
>>

Hyperbolic Secant
>`SecH(number)` or `SecH(Array<number>)`
>
> Example:
>
>>
>>

  
## Statistic Math Functions
Estimates the unbiased population covariance from the provided samples. On a dataset of size N will use an N-1 normalizer (Bessel's correction). Returns NaN if data has less than two entries or if any entry is NaN.
>`CoVariance(Array<number>, Array<number>)`
>
> Example:
>
>>
>>

Evaluates the sample mean, an estimate of the population mean. Returns NaN if data is empty or if any entry is NaN.
>`Mean(Array<number>)`
>
> Example:
>
>>
>>

Estimates the sample median from the provided samples.
>`Median(Array<number>)`
>
> Example:
>
>>
>>

Computes the Pearson Product-Moment Correlation coefficient.
>`Pearson(Array<number>, Array<number>)`
>
> Example:
>
>>
>>

Estimates the tau-th quantile from the provided samples. The tau-th quantile is the data value where the cumulative distribution function crosses tau. Approximately median-unbiased regardless of the sample distribution.
>`Quantil(Array<number>, number)`
>
> Example:
>
>>
>>

Computes the Spearman Ranked Correlation coefficient.
>`Spearman(Array<number>, Array<number>)`
>
> Example:
>
>>
>>

Estimates the unbiased population standard deviation from the provided samples. On a dataset of size N will use an N-1 normalizer (Bessel's correction). Returns NaN if data has less than two entries or if any entry is NaN.
>`Std(Array<number>)`
>
> Example:
>
>>
>>

Estimates the unbiased population variance from the provided samples. On a dataset of size N will use an N-1 normalizer (Bessel's correction). Returns NaN if data has less than two entries or if any entry is NaN.
>`Variance(Array<number>)`
>
> Example:
>
>>
>>

  

## Default Functions

>`Concat(string, string)`
>`Concat(Array<object>, Array<object>)`
>
> Example:
>
>>
>>


>`Count(string)`
>`Count(Array<object>)`
>
> Example:
>
>>
>>


>`Distinct(string)` or `Distinct(Array<object>)`
>
> Example:
>
>>
>>


>`Difference()`
>
> Example:
>
>>
>>


>`HasDuplicates(string)` or `HasDuplicates(Array<object>)`
>
> Example:
>
>>
>>


>`DateTime()`
>
> Example:
>
>>
>>


>`Except()`
>
> Example:
>
>>
>>


>`IndexOf()`
>
> Example:
>
>>
>>


>`Lower(string)` or `Lower(Array<string>)`
>
> Example:
>
>>
>>


>`Reverse(string)` or `Reverse(Array<object>)`
>
> Example:
>
>>
>>


>`Upper(string)` or `Upper(Array<string>)`
>
> Example:
>
>>
>>


>`HasAny(Array<object>)`
>
> Example:
>
>>
>>


>`Sort(string)` or `Sort(Array<object>)`
>
> Example:
>
>>
>>


>`Trim(string)` or `Trim(Array<object>)`
>
> Example:
>
>>
>>

## Check Type Functions

>`IsString(object)`
>
> Example:
>
>>
>>


>`IsNumber(object)`
>
> Example:
>
>>
>>


>`IsBoolean(object)`
>
> Example:
>
>>
>>


>`IsDatetime(object)`
>
> Example:
>
>>
>>


>`IsArray(object)`
>
> Example:
>
>>
>>


>`IsNull(object)`
>
> Example:
>
>>
>>


>`IsWhitespace(string)`
>
> Example:
>
>>
>>

## Converter Functions

>`ToNumber(object)`
>
> Example:
>
>>
>>


>`ToString(object)`
>
> Example:
>
>>
>>


>`ToBoolean(object)`
>
> Example:
>
>>
>>


>`ToArray(object)`
>
> Example:
>
>>
>>

Converts a degree (360-periodic) angle to a grad (400-periodic) angle.
>`DegreeToGrad(number)` or `DegreeToGrad(number)`
>
> Example:
>
>>
>>

Converts a degree (360-periodic) angle to a radian (2*Pi-periodic) angle.
>`DegreeToRadian(number)` or `DegreeToRadian(Array<number>)`
>
> Example:
>
>>
>>

Converts a grad (400-periodic) angle to a degree (360-periodic) angle.
>`GradToDegree(number)` or `GradToDegree(Array<number>)`
>
> Example:
>
>>
>>

Converts a grad (400-periodic) angle to a radian (2*Pi-periodic) angle.
>`GradToRadian(number)` or `GradToRadian(Array<number>)`
>
> Example:
>
>>
>>

Converts a radian (2*Pi-periodic) angle to a degree (360-periodic) angle.
>`RadianToDegree(number)` or `RadianToDegree(Array<number>)`
>
> Example:
>
>>
>>

Converts a radian (2*Pi-periodic) angle to a grad (400-periodic) angle.
>`RadianToGrad(number)` or `RadianToGrad(Array<number>)`
>
> Example:
>
>>
>>


## Random functions

>`RndDecimal(number)` or `RndDecimal(number, number)` or `RndDecimal(number, number, number)`
>
> Example:
>
>>
>>


>`RndInteger(number)` or `RndInteger(number, number)` or `RndInteger(number, number, number)`
>
> Example:
>
>>
>>


### Credits
Some of the descriptions are from the [Microsoft](https://docs.microsoft.com/de-de/dotnet/api/system.math) and [Math.Net](https://numerics.mathdotnet.com/api/MathNet.Numerics/) documentations, cause the functions based on their implementations.