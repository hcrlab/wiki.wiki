To install Tensorflow Lite on Kuri, we must use a custom wheel created for Python 3.4 and numpy 1.8 (which is required for ROS Indigo). Run the following command:

```
sudo python3 -m pip install https://mmurray-static.s3-us-west-1.amazonaws.com/misc/tflite_runtime-2.3.0-cp34-cp34m-linux_x86_64.whl
```

To test it, you must download a pre-trained model and code to load it. One such piece of code is in the [active-listening](https://github.com/hcrlab/active_listening) repository. Run the following:

```
wget https://mmurray-static.s3-us-west-1.amazonaws.com/misc/benchmark_models.zip
unzip benchmark_models.zip
git clone https://github.com/hcrlab/active_listening
cd active_listening
python3 models/run_benchmarks.py ../benchmark_models
```