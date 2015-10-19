When using the iPython notebook server inline plotting tends not to work without a few standard changes.

## Matplotlib plots
To force matplotlib plots to plot in the notebook and import matplotlib use the following.
```python
%matplotlib inline
import matplotlib as plt
```

##Graphlab plots
By default graphlab (dato) will not return the graphical results to the ipython notebook. This behaviour can be changed by running the lines.
```python
import graphlab as gl
graphlab.canvas.set_target('ipynb')
```