```
#!/bin/bash

mkdir test && cd test
git clone -b powell https://github.com/hvgazula/photo-reconstruction

cd photo-reconstruction && export PYTHONPATH=`pwd` && echo $PYTHONPATH

/usr/bin/python3 -m venv ../powell-venv
source ../powell-venv/bin/activate

pip install --upgrade pip && pip install -r requirements.txt

python scripts/powell_test.py
python scripts/3d_photo_reconstruction.py

```