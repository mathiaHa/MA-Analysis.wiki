# Python
* [Documentation IPython](http://ipython.readthedocs.io/en/stable/index.html)
* ```python
conda create -n py36 python=3.6
source activate py36
conda install notebook ipykernel
ipython kernel install --user
```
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