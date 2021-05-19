# Test with PR (primary scenario)

Nicely shows the total diff as expected

https://github.com/trepmal/cautious-barnacle/pull/1/files

Same set of changes can be viewed using the hidden/hard-to-find compare hashes view:
https://github.com/trepmal/cautious-barnacle/compare/794070e5f18e1f60c7d46a990509bdfd35028fe2..6444553

# Simple test, straight to the main branch

Testing update of plugin by full remove and re-add

e.g. (_incomplete code_) :

```
git add plugins/alphabet
git commit -m "add plugin v1"

git rm -r plugins/alphabet
git commit -m "remove plugin"

git add plugins/alphabet
git commit -m "add plugin v2"
```

Diff can be seen here:
https://github.com/trepmal/cautious-barnacle/compare/581335117197a704dfb62316db2184533cb6c19d..4d48af7

But as far as I an determine, there's no UI to get to this view.

