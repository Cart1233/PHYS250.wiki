# Goal
Effectively model simple harmonic motion using the Euler method compared to actual data. 
# Overview
In this lab we collected data from a spring oscillating when a mass is applied to it, and used the data to model it using plots. We also used the Euler method to model this as well to see its effectiveness.

# Part 1: Evaluating using data

## Data Collection and uploading
To collect our data we used a ring stand with a spring attached to it, we then added a 100g weight to the spring and oscillated it. We collected the data using a censor and it was recorded on our computer.

![IMG_2353](https://github.com/Cart1233/PHYS250/assets/156952415/af06c30f-8724-4b61-82cf-8b004654a32a)

After collecting the data we then ran it in python using the following code.
```python
from google.colab import files

uploaded = files.upload()

for fn in uploaded.keys():
  print('User uploaded file "{name}" with length {length} bytes'.format(
      name=fn, length=len(uploaded[fn])))
```
Then to read in our data we used this code.
```python
from astropy.table import Table
data = Table.read("csv-export.csv")
data.colnames
```
And assigned the time and position arrays using our data.
```python
time = data['Data Set 1:Time(s)']
position = data['Data Set 1:Position(m)']

# subtract the mean of the position from the position
position_sub=position-np.mean(position)
```
## Visualizing and Analyzing the data

To start we made a plot of position vs time which as shown below.
![image](https://github.com/Cart1233/PHYS250/assets/156952415/a9bc4c51-a7f7-496c-a09e-57cc1a2a6843)
We estimated our amplitude and period to be .82m and 1.2s, respectively, by looking at our plot and roughly estimating where they appeared to be. 

We had to calculate $\omega$ using the equation $\omega=\frac{2\pi}{T}$
