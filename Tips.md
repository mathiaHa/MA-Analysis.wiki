# Python
* [Documentation IPython](http://ipython.readthedocs.io/en/stable/index.html)
* [install beside py2 and py3](https://stackoverflow.com/questions/30492623/using-both-python-2-x-and-python-3-x-in-ipython-notebook)
```
conda create -n py36 python=3.6
source activate py36
conda install notebook ipykernel
ipython kernel install --user
```
* [Error Management](https://code.tutsplus.com/tutorials/professional-error-handling-with-python--cms-25950)
* [Cheat sheet](https://www.datacamp.com/community/data-science-cheatsheets)
* [Datacamp](https://www.datacamp.com/community/tutorials)
## Vizualisation 
* [Notebook](http://shichaoji.com/)
* [saborn](https://seaborn.pydata.org/index.html)
* [tomaugspurger.github.io](https://tomaugspurger.github.io/modern-6-visualization.html)
* [stats.stackexchange](https://stats.stackexchange.com)
* [datacamp.com/community](https://www.datacamp.com/community/)
* [insight](https://blog.insightdatascience.com/data-visualization-in-python-advanced-functionality-in-seaborn-20d217f1a9a6)
# CSharp
The JToken hierarchy looks like this:
```yarn
JToken             - abstract base class     
   JContainer      - abstract base class of JTokens that can contain other JTokens
       JArray      - represents an JSON array (contains an ordered list of JTokens)
       JObject     - represents an JSON object (contains a collection of JProperties)
       JProperty   - represents a JSON property (a name/JToken pair inside a JObject)
   JValue          - represents a primitive JSON value (string, number, boolean, null)
```
# Git
* [Manage git branch](https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches)