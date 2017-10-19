Plot type

```python
import ipywidgets as widgets
import plotly.plotly as py
import plotly.figure_factory as ff
from plotly.graph_objs import *
import plotly.graph_objs as go
import functools
import pandas as pd
import numpy as np

from IPython.html import widgets 
from IPython.display import display, clear_output
from plotly.widgets import GraphWidget
import ipywidgets as widgets


import seaborn as sns


df = pd.read_csv("indonesian.csv")

#seaborn
#violin plots================================================================

#order
sns_plot = sns.violinplot(x='vowel', y='f1', data=df, order=["a", "e", "o", "u", "i"])
```

[[https://github.com/simongonzalez/SummerScholarProject/blob/master/output_images/violin.png]]