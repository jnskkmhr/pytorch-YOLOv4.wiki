## Setup Environment 

```
conda create -n {env_name} python=3.7
pip install -r requirements.txt
```


## Convert Darknet (`weights` and `cfg`)to PyTorch `.pth`/ ONNX `.onnx`

Convert Darknet to PyTorch/ONNX format

```
python3 demo.py -weightfile weight/yolov4.weights -cfgfile yolov4.cfg -torch True
```

Convert `.onnx` file to OpenVINO IR format 

```
mo --input_model yolov4.onnx --output_dir models/IRs --model_name yolov4
```

## Convert OpenVINO IR to Myriad-X blob

```
python3 -m pip install blobconverter
```

```
python3 -m blobconverter --openvino-xml /path/to/face-detection-retail-0004.xml --openvino-bin /path/to/face-detection-retail-0004.bin --shaves 7
```