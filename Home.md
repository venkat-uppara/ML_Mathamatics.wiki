# Functions

- Relationship between input and output

$$f(x) = x2+3$$

- Select a function which represents a graph/dataset
- Calculus is the study of how these function change with respect to their input variables and allows to investigate and manipulate them

## Gradients

- Tangent at a point on a graph will give the rate of change of the function at that point. This rate of change is called gradient.
- Derivate at a particular point is called _local gradient_
- The gradient is not defined at points which are not smooth(eg: lowest point of the symbol 'V')
- Shifting a function up/down does not change the gradient
- If one function is a vertical shift of another function, they MAY have the same 

## Derivative

- _Rise_ => Increase in the vertical direction
- _Run_ => Distance along the horizontal axis
$$gradient=\frac{rise}{run}$$
- For calculating the gradient of more complex function, we will do the following
  - Choose a point on the function. Draw a line down to the x-axis. This point will be called $x$
  - Hence, the $y$ coordinate will be $f(x)$
  - For drawing our rise over run traingle, we need another point
  - Select a point which is $\Delta{x}$ away from our point $x$. $\Delta{x}$ represents the horizontal distance between $x$ and our new point. Used to express a small change in something
  - Hence, location of new point will be $x+\Delta{x}$.
  - The $y$ value at this point will be $f(x+\Delta{x})$.
$$gradient \approx \frac{rise}{run}=\frac{f(x+\Delta{x})-f(x)}{\Delta{x}}$$
  - As $\Delta{x}$ becomes smaller, the gradient at that point will become more accurate
  - In limit terms,

$$\frac{df}{dx}=f\prime(x) = \lim_{\Delta{x}->0} \frac{f(x+\Delta{x})-f(x)}{\Delta{x}}$$

### Sum rule
$$\frac{d}{dx}(f(x)+g(x)) = \frac{d}{dx}f(x)+\frac{d}{dx}g(x)$$
### Power rule
$$\frac{d}{dx}ab^{x}=xab^{x-1}$$

## Special derivatives

$$\frac{d}{dx}\bigg(\frac{1}{x}\bigg) = -\frac{1}{x^2}$$
$$\frac{d}{dx}e^x = e^x$$
$$\frac{d}{dx}\sin{x}=\cos{x}$$
$$\frac{d}{dx}\cos{x}=-\sin{x}$$
$$\frac{d}{dx}-\sin{x}=-\cos{x}$$
$$\frac{d}{dx}-\cos{x}=sin{x}$$

- We can see that in the case of trignometric function, there is a pattern. We return to the original function after every _4th_ derivative

## Product Rule

$$\frac{d}{dx}\bigg(f(x)g(x)\bigg)=f(x)g'(x)+f'(x)g(x)$$

## Chain Rule

$$\frac{dh}{dm}=\frac{dh}{dp}*\frac{dp}{dm}$$

# Approximations

## Taylor Series

- Approximate a complex function using a series of simple functions
- Also called _power series_ as it is expressed as they are expressed as coefficients in front of increasing powers of x
$$g(x) = a+bx+cx^2...$$

- $g_1$ will be called the first order series
$$g_0=a$$
$$g_1=a+bx$$
$$g_2=a+bx+cx^2$$
- Collectively, these series are called _Truncated Series_


## Power series derivation

- This works only for functions that are _well behaved_ i.e functions which are continous and can be diffferentiated as many times as needed
- At each level of differentiation, express the coefficients($a,b,etc$) as a result of the derivation. This will help approximate it
- See [this](https://www.coursera.org/learn/multivariate-calculus-machine-learning/lecture/C6x2C/power-series-derivation) video
- This series is called _MacLaurin series_

$$e^x=\sum_{n=0}^{\infty}\frac{f^{(n)}(0)}{n!}x^n$$
- It states that if we know everything about a function at a particular point, we can find out everything about the function at EVERY POINT
- *Taylor series* =>Extension of MacLaurin series. It states that if we know everything about the function at any point, then we can reconstruct the function anywhere.
- For eg

$$e^x=1+x+\frac{x^2}{2}+\frac{x^3}{6}...$$
$$=> e^x=\sum_{x=0}^{\infty}\frac{x^n}{n!}$$

- Instead of expanding at point $x=0$, we will try to approximate the function at a arbitary point $p$
- The first approximation will be a line through the point p i.e $f(p)$
- For the second approximation, it will be a tangent to the curve at point $p$. It will be expressed as a line
$$y=mx+c$$
- We know the gradient at point $p$ is m. It can be expressed as $f'(p)$. Hence,
$$y=f'(p)x+c$$
- To find the value of $c$, we need the values of $y$ and $x$. We already know the point $(p, f(p))$. Hence we get,
$$f(p)=f'(p)p+c$$
$$=> c=f(p)-f'(p)p$$
- Therefore,
$$y=f'(p)x+f(p)-f'(p)p$$
$$y=f(p)+f'(p)(x-p)$$

- When using the term $f'(p)$, rather than using the term around point $x$, we will apply it at point $x-p$ i.e how far are we away from $p$
- Therefore, we get

$$g_0(x)=f(p)$$
$$g_1(x)=f(p)+f'(p)(x-p)$$
- Hence, the Taylor series can be expressed as

$$g(x)=\sum_{n=0}^{\infty}\frac{f^{(n)}(p)}{n!}(x-p)^n$$
- 
# Hessians

- Extension of jacobian vector
- Collect all 2nd order derivates of a func $f$ into a matrix
$$\boldsymbol{H}=\begin{bmatrix}\frac{\partial^2{f}}{\partial{x_1^2}}&\frac{\partial^2{f}}{\partial{x_1x_2}}...&\frac{\partial^2{f}}{\partial{x_1x_n}}\\\frac{\partial^2{f}}{\partial{x_2x_1}}&\frac{\partial^2{f}}{\partial{x_2^2}}...&\frac{\partial^2{f}}{\partial{x_2x_n}}\\\frac{\partial^2{f}}{\partial{x_nx_1}}&\frac{\partial^2{f}}{\partial{x_nx_2}}...&\frac{\partial^2{f}}{\partial{x_n^2}}\end{bmatrix}$$
- It will be an $nxn$ square matrix, where $n$ is the number of variables

## Properties

- If $\det({\boldsymbol{H}})$ is positive, we know it is either a maximum or a minimum
- If first term in top left column i.e $\boldsymbol{H}[0,0]$ is ALSO positive, then it is a MINIMUM. If negative, then it is a MAXIMUM
- If $\det({\boldsymbol{H}})$ is negative, so it is not a maximum or a minimum. BUT, at point $(0,0)$, the gradient is flat i.e the slopes are coming down towards it in one direction and up towards it in the other direction(minute 5:08 [here](https://www.coursera.org/learn/multivariate-calculus-machine-learning/lecture/hyqnv/the-hessian)). This point is called a SADDLE POINT
- The column vectors in the Hessian are essentially the eigen vectors
# Jacobian

- Represents a vector where each entry is a partial derivative of the function $f(x_1,x_2,x_3..x_n)$ with respect to each of the variables in trun
- This is a ROW vector
- It represents a vector pointing in the direction of the steepest slope for a function
- Jacobian describes the gradient of a multivariate system
- Overall, it determines the direction and the magnitude of the gradient
$$f(x,y,z)=x^2y+3z$$
$$J = [2xy, x^2, 3]$$
$$J(0,0,0)=[0,0,3]$$

- Contour plot => Draw a map with lines around the regions that have the same height
- Largest jacobian vectors are found in areas where the contour lines are tightly packed


## Sandpit

- Optimization: Process of making something/a value as good as it can be
- Tallest Peaks of a contour plot are called maxima
- Deepest troughs of a contour plot are called minima

# Lagrange Multipliers

## Constrianed optimization

- This is used to find the minina/maxima subject to some constraint. These contraints are called lagrange multipliers
- For eg,

$$\text{maximize} f(x,y)=x^2y$$
$$\text{constraint} g(x,y)=x^2+y^2=a^2$$

- The above equation requires us the find the maximum value of the gradient in the circle specified by $g(x)$
$$\nabla f=\lambda \nabla g$$
- $\lambda$ is the lagrange multiplier
$$\nabla f=\begin{bmatrix}2xy\\x^2\end{bmatrix}$$
$$\lambda \nabla g=\lambda \begin{bmatrix}2x\\2y\end{bmatrix}$$
- Solving these equations, we get

$$2xy=\lambda 2x $$
$$=> y=\lambda$$
- Similarly
$$x^2=\lambda 2y $$
$$x^2=2y^2$$
$$x=\sqrt{2}y$$
- Further,

$$x^2+y^2=a^2$$
$$2y^2+y^2=a^2$$
$$y=\pm\frac{a}{\sqrt{3}}$$

- Hence, we have the following solutions for $y=1$
$$\frac{a}{\sqrt{}3}\begin{bmatrix}\sqrt{2}\\1\end{bmatrix},\frac{a}{\sqrt{}3}\begin{bmatrix}\sqrt{2}\\-1\end{bmatrix},
\frac{a}{\sqrt{}3}\begin{bmatrix}-\sqrt{2}\\1\end{bmatrix},
\frac{a}{\sqrt{}3}\begin{bmatrix}-\sqrt{2}\\-1\end{bmatrix}$$

- Hence, the value of $f(x,y)$ will be

$$$$
# Least Squares in Practice

- `scipy.optimize.curve_fit` optimizer can to used to find the curve that fits the data
- Not too much to add here tbh

# Linear Regression

- The equation for linear regression with a single variable is 

$$y=mx+c$$

- To measure the goodness of fit, we need a error function to minimize. Let's say for given values of $m$ and $c$ the prediction vector is $\hat{y}$

## Least Squares

- Error function used to measure the goodness of fit of a line.

$$\chi=\sum_{i=1}^{n}(y-\hat{y})^2$$

- To minimize this function, we can use the gradient of $\chi2$

$$\nabla \chi=\begin{bmatrix}\frac{\partial \chi}{\partial m}\\\frac{\partial \chi}{\partial c}\end{bmatrix}$$

- Solving this, we get
$$m=\frac{\sum_{i=1}^{n}(x_i-\bar{x})y_i}{\sum_{i=1}^n(x-\bar x)^2}$$
$$c=\bar{y}-m\bar{x}$$

# Linearisation

- Helps estimate the error in our approximations
- We know
$$g(x)=\sum_{n=0}^{\infty}\frac{f^{(n)}p}{n!}(x-p)^n$$
- When we use the first order approximation, we get

$$g_1(x)=f(p)+f'(p)(x-p)$$

- This expression imples that => Starting from the height $f(p)$, as we move away from p, the corresponding change in height is equal to distance away from $p$ times the gradient at $p$. Using the gradient formula, we get

$$rise=gradient*run$$
$$rise=f'(p)*(x-p)$$

- Lets call our distance $x-p$ as $\Delta p$ which represents a small step size away from $p$
- Hence, $x=p+\Delta p$
- Therefore, we can rewrite our expression as
$$g_1(p+\Delta p)=f(p)+f'(p)\Delta p$$
- We can swap all $p$ terms with $x$ 
$$g_1(x+\Delta x)=f(x)+f'(x)\Delta x$$
- Hence, the taylor series can now be expressed as

$$f(x+\Delta x)=\sum_{n=0}^{\infty}\frac{f^{(n)}x}{n!}\Delta x^n$$

- We know the above expression can help us represent any equation as a sum of the infinitely long series. What if we want to find the error in our approximation?
- Expanding the expression, we get
$$f(x+\Delta x)=f^{0}x+f^{1}x\Delta x+\frac{f^2x}{2}\Delta x^2...$$
- If $\Delta x$ is a small number, $\Delta x^2$ will be an even smaller number, $\Delta x^3$ will be further smaller
- Hence, we can include the order of the $\Delta x$ term in our first approximation i.e _on the order of $\Delta x^2$_
- Second order accurate => First order taylor series

$$f(x+\Delta x)=f(x)+f'(x)(\Delta x)+O(\Delta x^2)$$

- This process of taking a function and ignoring the terms above $\Delta x$ is called *Linearisation*
- After a bunch of equations and derivations, we get

$$f'(x)=\frac{f(x+\Delta x)-f(x)}{\Delta x}+O(\Delta x)$$


# Multivariate Chain Rule

- Total derivate of $f(x,y,z)$ where $x,y,z$ are function of a variable $t$ 

$$\frac{\partial f}{\partial t} = \frac{\partial f}{\partial x}*\frac{\partial x}{\partial t}+\frac{\partial f}{\partial y}*\frac{\partial y}{\partial t}+\frac{\partial f}{\partial z}*\frac{\partial z}{\partial t}$$

- We can represent $f(x_1,x_2,..,x_n)=f(\boldsymbol{x})$
- Therefore,

$$\frac{\partial f}{\partial \boldsymbol{x}} = \begin{bmatrix}\frac{\partial f}{\partial x_1}\\\frac{\partial f}{\partial x_2}\\.\\.\\\frac{\partial f}{\partial x_n}\end{bmatrix}$$
$$\frac{\partial \boldsymbol{x}}{\partial t}=\begin{bmatrix}\frac{\partial x_1}{\partial t}\\\frac{\partial x_2}{\partial t}\\.\\.\\\frac{\partial x_n}{\partial t}\end{bmatrix}$$
Hence, we get
$$\frac{\partial f}{\partial t} = \frac{\partial f}{\partial \boldsymbol{x}}.\frac{\partial \boldsymbol{x}}{\partial t}$$

- Here, $\frac{\partial f}{\partial \boldsymbol{x}}$ is the Jacobian vector by it is written as a column vector 
- Hence

$$\frac{\partial f}{\partial \boldsymbol{x}} = (\boldsymbol{J}_f)^T$$
- Dot product of two column vectors = Multiplying row vector with column vector
$$\frac{\partial f}{\partial t} = \boldsymbol{J}_f*\frac{\partial \boldsymbol{x}}{\partial t}$$

- Same chain rules works for multivariate function with variables which are vectors

$$\frac{\partial f}{\partial t} = \frac{\partial f}{dx}*\frac{\partial \boldsymbol{x}}{\partial \boldsymbol{u}}*\frac{\partial \boldsymbol{u}}{\partial t}$$
$$\frac{\partial f}{\partial t} = \bigg[\frac{\partial f}{\partial x_1},\frac{\partial f}{\partial x_2} \bigg]\begin{bmatrix}\frac{\partial x_1}{\partial u_1}&\frac{\partial x_2}{\partial u_2}\\\frac{\partial x_2}{\partial u_1}&\frac{\partial x_2}{\partial u_1}\end{bmatrix}\bigg[\frac{\partial \boldsymbol{u}}{\partial t}\bigg]$$

- Once we solve the equation above, we will get a scalar as expected(watch video [here](https://www.coursera.org/learn/multivariate-calculus-machine-learning/lecture/Ht9dM/more-multivariate-chain-rule))

# Multivariate Taylor Series

- Power series can be expressed in it's multivariate form
- Notational options

$$f(x)=\sum_{n=0}^{\infty}\frac{f^{n}p}{n!}(x-p)^n$$
$$f(x+\Delta x)=\sum_{n=0}^{\infty}\frac{f^{n}x}{n!}(\Delta x)^n$$

- For a two dimensional case, we will have

$$f(x+\Delta x, y + \Delta y)=?$$

$$f(x)=e^{-{x^2+y^2}}$$
For the above function, we have
- The zeroth order approximation for the above function will a plane surface passing through the point
- The first order approximation should have a height and a gradient. Hence, the straight surface will be at an angle
  - At the peak, the gradient is 0. Hence it would be a normal straight surface
  - At any other point, we would get a plane with the same height and gradient at the point
- The second order approximation will be some kind of a parabolic surface
  - At the peak, the parabola will be INSIDE the bell curve
  - At a point on the side of the bell curve(i.e the function $f(x)$), we would get a parabola with a saddle point. The gradient and the curvature will match up at this point. HOWEVER, this is not a very useful approximation as it matches only at that given point
## General expression
- The first order approximation will be

$f(x+\Delta x, y+ \Delta y)=f(x,y)+\partial_xf(x,y)\Delta x+\partial_yf(x,y)\Delta y$
- The second order approxmation will consist of double derivatives
$f(x+\Delta x, y+ \Delta y)=f(x,y)+\partial_xf(x,y)\Delta x+\partial_yf(x,y)\Delta y+\frac{1}{2}\big(\partial_{xx}f(x,y)\Delta x^2+\partial_{xy}f(x,y)\Delta x \Delta y+\partial_{yy}f(x,y)\Delta y^2\big)$

- First order approximation can be expressed in terms of the Jacobian(which consists of first derivatives) as

$$f(x+\Delta x,y+\Delta y)=[\partial_xf(x,y), \partial_yf(x,y)]\begin{bmatrix}\Delta x\\\Delta y\end{bmatrix}$$
$$=J_f\boldsymbol{\Delta x}$$

- Similary, the second order terms contains double derivatives. Hence, it can be expressed in terms of the _Hessian_ as follows

$$\frac{1}{2}\big(\partial_{xx}f(x,y)\Delta x^2+\partial_{xy}f(x,y)\Delta x \Delta y+\partial_{yy}f(x,y)\Delta y^2\big)$$
$$=\frac{1}{2}[\Delta x, \Delta y]\begin{bmatrix}\partial_{xx}f(x,y)&\partial_{xy}f(x,y)\\\partial_{yx}f(x,y)&\partial_{yy}f(x,y)\end{bmatrix}\begin{bmatrix}\Delta x\\\Delta y\end{bmatrix}$$
$$=\frac{1}{2}\boldsymbol{\Delta x}^TH_f\boldsymbol{\Delta x}$$

- Hence, our final compact expression for multivariate taylor series expansion is

$$f(x+\Delta x, y+\Delta y)=f(x)+J_f\boldsymbol{\Delta x}+\frac{1}{2}\boldsymbol{\Delta x}^TH_f\boldsymbol{\Delta x}...$$

- This expression can be extended to include any number of dimensions

  # Multivariate systems

- Helps represent more complex equations/spaces
- Independant variables are used for differentiation. Dependant variables(such as distance which is a dependant on time) are differentiated based on independant variables


# Neural Networks

- Takes a variable in and gives a variable out as output
- Both these variables could be VECTORS
- For the function given below

```flowchart
st=>start: a0
e=>end: a1
st->e
```
- Here, `a1` can be expressed as
$$a_1=\sigma(wa_0+b)$$
$$a \text{ terms => activities}$$
$$w \text{ => weights}$$
$$b \text{ => bias}$$
$$\sigma { => activation function}$$

- _activation function_ => It helps neural networks get their property of a brain
  - Once it receives inputs that pass a certain threshold value, the neuron gets activated. This starts simulating it's neighbours in turn
- Function with a characteristic _S_ shape are called sigmoids(hence the name _sigma_)
  - Tanh
  - Sigmoid

- Let's say we add an additional neuron to out input layer. Now the inputs are $a_0^{(0)}$ and $a_1^{(0)}$ and the output is $a^{1}$
- Hence, we get
$$a^{(1)} = \sigma(w_0a_0^{(0)}+w_1a_1^{(0)} + b)$$

- Therefore, for `n` inputs
$$\sigma \bigg(\sum_{i=0}^nw_ia_i^{(0)}\bigg)+b$$
$$=\sigma(\boldsymbol{w}.\boldsymbol{a}+b)$$

- When we add another output neuron, out outputs will be $a_0^{(1)}$ and $a_1^{(1)}$
- Hence, we get

$$a_0^{(1)} = \sigma(\boldsymbol{w}_0.\boldsymbol{a}+b_0)$$
$$a_1^{(1)} = \sigma(\boldsymbol{w}_1.\boldsymbol{a}+b_1)$$

- This can again be expressed using vector dot product
  - The outputs will each be a row of a column vector
  - Weight vectors will be in a weight matrix
  - Two biases in a bias vector
$$\boldsymbol{a}^{(1)} = \sigma(\boldsymbol{W}^{(1)}.\boldsymbol{a}^{(0)}+\boldsymbol{b}^{(1)})$$

- The neural network can have one or several layers of neurons between the input and the output layer. This layers are called HIDDEN LAYERS
$$\boldsymbol{a}^{(L)} = \sigma(\boldsymbol{W}^{(L)}.\boldsymbol{a}^{(L-1)}+\boldsymbol{b}^{(L)})$$


# Newton Raphson Method

- Method to find derivative/gradient 
- For the eq

$$y=x^3-2x+2$$

$$\frac{\partial f}{\partial x}=3x^2-2$$

- The derivative will have two solutions. Hence, there will be two points that exist(one at the maxima and one at the minima)

- If we don't know what the equation looks like or do not have the resources the visualize the equation at every point (because it has many dimensions) and we only need to find the solutions to the equation at $y=0$($x^3-2x+2=0$). We can see that it already has one solution but there could be more if the equation was different
- If we are trying to estimate the root of the equation from an initial guess value, we first
  - Evaluate the function at this guess value
  - Evaluate the gradient at this value. Extrapolate the gradient to intersect at the x-axis.
  - Take the intersect as the new value of the guess. Continue the process 
- Expression for newton method

$$f(x_{i+1}=f(x_i)-\frac{f(x_i)}{f'(x_i)}$$

## Edge cases

- Sometimes, if the initial guess value is incorrect, we will get a loop of guess values after using the newton raphson equation. Because of this the equation will not converge.
- If we are at a maxima/minima, the gradient at this point will be small. Hence, our next estimate will be huge. 

# Non-linear regression

- For a function $y$ with parameters $a_k$

$$y(x_i, a_k)=(x-a_1)^2+a_2$$
$$\text{for $x_i$ and $y_i$}$$
- We have an associated uncertanity for each $y_i$ denoted by $\sigma_i$ i.e more uncertain we are about the data point, the greater the value of $\sigma_i$ will be
- Hence, the error function $\chi^2$ will be

$$\chi^2=\frac{\sum_{i=1}^{n}[y_i-y(x_i, a_k)]^2}{\sigma^2}$$

- Here, we are penalizaing uncertain data points by a factor of $\sigma^2$ so that these points have a low weight in the sum(and so that they don't affect the fit too much).
- Minimum of $\chi^2$ will be when

$$\nabla \chi^2=0$$
$$a_{next}=a_{cur}-constant*\nabla \chi^2$$

- Here, the constant specifies how fast/slow we want to go down the hill(aka learning rate)

$$\frac{\partial \chi^2}{\partial a_k}=\text{calculate this}$$

- We can use the Jacobian to perform steepest gradient descent effectively
- 