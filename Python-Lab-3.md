# Goal

The goal of this lab is to use the Euler method to model a system that is changing with time. To describe how the system changes with time, then we can determine how the system changes by stepping it forward in time using tiny intervals of time. This is the basic idea behind the Euler method.

# Overview

I created a series a functions to use the Euler method to model a system that changes with time, and plotted my results.

# Background

## Ordinary Differential Equation

An ordinary differential equation (ODE) is a mathematical equation that relates a function of one variable to its derivatives with respect to that variable. The "ordinary" in "ordinary differential equation" distinguishes it from partial differential equations.

## Taylor Expansion

A Taylor expansion is a math technique used to approximate a function using a polynomial series around a specific point. The usefulness of Taylor expansions lies in their ability to approximate complex functions with simpler polynomial functions, near a specific point.

## Euler Method

The Euler Method is a numerical technique used to approximate the solution of an ordinary differential equation (ODE) with an initial value problem. The general form for the Euler Method for solving a first-order ODE is given as:
$y_[n+1]=y_n+h*f(x_n,y_n)$

This method is particularly useful for approximating solutions to differential equations because it provides a simple way to obtain numerical solutions to ODEs, especially when analytical solutions are difficult or impossible to find.

# Lab

## How the Euler method was applied

We used the Euler method to calculate how many radioactive nuclei survive as a function of time. We first started by solving the ODE by separating the variables and integrating each side. This end up giving an analytic solution, which means we do not have to solve it using the Euler method but, it provides a nice way to introduce us to the Euler method and how it affects the accuracy of our result.

## How the Euler method affected the accuracy

Our calculated values for the Euler method were very similar to those of the analytic solution as shown is the graphs below

```
"""This is the code for our Euler method plot"""
plt.plot(calc[0],calc[1],color='black',marker='s')
plt.title('Number of nuclei vs. Time')
plt.xlabel('Time')
plt.ylabel('Number of Nuclei')
"""Below is the code for the analytic solution plot"""
tline=np.linspace(0,tmax,100)
N_t=N0*np.exp(-(tline/tau))

plt.figure()
plt.plot(tline,N_t,'k')
plt.title('Number of nuclei vs. Time with the analytical solution')
plt.xlabel('Time')
plt.ylabel('Number of Nuclei')

```