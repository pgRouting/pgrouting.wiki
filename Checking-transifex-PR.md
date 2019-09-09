Instructions

git fetch upstream

git checkout upstream/translations...

git checkout -b "filename"

*python environment activate*

 source py-env/bin/activate

pip install -r requirements.txt

mkdir -p build
rm -rf build/*

cd build

Building the documentation to look like in the web page
```
cmake  -DDOC_USE_BOOTSTRAP=ON -DWITH_DOC=ON -DES=ON ..
```
If bootstrap is not installed
```
cmake -DWITH_DOC=ON -DES=ON ..
```

If there are not errors, aproove the pr