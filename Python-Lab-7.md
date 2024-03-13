# Goal

The goal of this lab is to effectively model and implement the trapezoid method of integration.

# Overview

We create the function to calculate integrals using the trapezoid method and apply them to a few physical situations. We then compare them to some python built-in numerical integrators.

## Functions

The first function we made was to implement the Trapezoidal Integration Method which takes in arrays of x and y values and returns the integral between xmin and xmax.
```python
def trap(x,y):
  A=0
  for i in range(1,len(x)):
    A+=.5*(y[i-1]+y[i])*(-x[i-1]+x[i])
  return A
```

The second equation is to calculate the area under the half circle using the trapezoid method. We want to return the y values.
```python
def mycircle(x,r=2):
  y=np.sqrt(r**2-x**2)
  return y
```
We then used both of these functions to calculate the area under the half circle.
```python
x=np.linspace(-2,2,100)
y=mycircle(x,r=2)
A=trap(x,y)
print(f"The area under the curve is {A:.5f}")
```
Then we determined the percent error by using the following.
```python
actual= (1/2)*(np.pi)*(2**2)

pError=(abs(actual-A)/actual)*100
print(f"Our percent error is {pError:.4f}")
```
**It is import to note that the more steps you use in the linspace function the more accurate your number will be.**

We then make a function for the integral of the Gaussian distribution which takes in x values, mean, and $\sigma$.


