If you would like to make a contribution to Robolectric, we generally require the code to be run through google-java-format. To do so, you can run the following commands.

```sh
curl -L -o $HOME/google-java-format.jar https://github.com/google/google-java-format/releases/download/google-java-format-1.9/google-java-format-1.9-all-deps.jar
curl -L -o $HOME/google-java-format-diff.py https://raw.githubusercontent.com/google/google-java-format/google-java-format-1.9/scripts/google-java-format-diff.py
cd $ROBOLECTRIC_ROOT
git fetch origin master
git diff -U0  $(git merge-base HEAD origin/master) | python $HOME/google-java-format-diff.py --google-java-format-jar=$HOME/google-java-format.jar -p1 -i
# commit the changes
```

