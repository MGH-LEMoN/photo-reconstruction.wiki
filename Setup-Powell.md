```
#!/bin/bash

mkdir test && cd test
git clone https://github.com/hvgazula/photo-reconstruction

cd photo-reconstruction && git checkout powell
export PYTHONPATH=`pwd` && echo $PYTHONPATH

/usr/bin/python3 -m venv ../powell-venv
source ../powell-venv/bin/activate

pip install --upgrade pip && pip install -r requirements.txt

python scripts/powell_test.py
python scripts/3d_photo_reconstruction.py

```