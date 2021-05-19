## adding fresh new code/plugin

```
#!/bin/bash

git clone git@github.com:trepmal/cautious-barnacle.git
cd cautious-barnacle

git checkout -b add/favorite-animal

# add
mkdir plugins/favorite-animal
echo 'giraffe' > plugins/favorite-animal/index.txt
git add plugins/favorite-animal
git commit -m "add favorite-animal plugin v1"

git push origin add/favorite-animal

gh pr create -B main -t "Bundle Add: favorite-animal" -b "bundle info/docs" 

git checkout main
```
-> https://github.com/trepmal/cautious-barnacle/pull/2

## update existing code 

```
#!/bin/bash


git clone git@github.com:trepmal/cautious-barnacle.git
cd cautious-barnacle

git checkout -b update/favorite-animal-v2

# remove
git rm -r plugins/favorite-animal
git commit -m "remove existing favorite-animal plugin"

# update
mkdir plugins/favorite-animal
echo 'platypus' > plugins/favorite-animal/index.txt
git add plugins/favorite-animal
git commit -m "add favorite-animal plugin v2"

git push origin update/favorite-animal-v2

gh pr create -B main -t "Bundle Update: favorite-animal" -b "bundle info/docs"

git checkout main
```
-> https://github.com/trepmal/cautious-barnacle/pull/3