# Goal
The goal of this lab is to use the Euler method to model system that are changing with time. If we can describe how the system changes with time, then we can determine how the system changes by stepping it forward in time using small intervals of time.
# Overview
In this lab we practiced using the Euler method by modeling it using 2D projectile motion.
## Functions
We first did a practice function to calculate our course grade according to their respective weights.

```python 
def my_grades(grades, weight):
  """This function takes in a list of grades and their weights and returns the course grades"""
  cat_grade=grades*weight
  course_grade=0

  for i in cat_grade:
    course_grade+=i
  return course_grade
```
We then created two lists and assigned one with weights and another with grades.

Now into the Euler method, we first created a function to calculate acceleration in the y and x direction using air resistance with a loop to make sure it was a negative value. I will only show the y acceleration since the equations are the same besides the use of $v_x$ instead of $v_y$
```python
def acceleration_y(v_y,m,myB2):
  g=9.8
  if v_y<0:
    a_y=-g+(myB2/m)*v_y**2
  else:
    a_y=-g-(myB2/m)*v_y**2
  return a_y
```

We then created a function to calculate our velocity and position arrays with a loop that will give us only 0 and positive numbers for position.
```python
def calculate(x0,y0,v0x,v0y,dt,myB2,m):
  v_x=[v0x]
  v_y=[v0y]
  x=[x0]
  y=[y0]
  t=[0]
  i=1
  while y[i-1]>=0:
    t.append(t[i-1]+dt)
    x.append(x[i-1] + v_x[i-1]*dt)
    v_x.append(v_x[i-1] + acceleration_x(v_x[i-1],m,myB2)*dt)
    y.append(y[i-1] + v_y[i-1]*dt)
    v_y.append(v_y[i-1] + acceleration_y(v_y[i-1],m,myB2)*dt)
    i=i+1
  return v_x,v_y,x,y,t
```

Finally we called our function so that we would be able to graph our results.
```python
v_x_calc,v_y_calc,x_calc,y_calc,t_calc=calculate(x0,y0,v0x,v0y,dt,myB2,m)
```
# Graphs and Plots
