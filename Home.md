## Setup Environment 

```
conda create -n {env_name} python=3.7
pip install -r requirements.txt
```

## Get pre-trained darknet model from [here](https://github.com/AlexeyAB/darknet#pre-trained-models)

## Convert Darknet (`.weights` and `.cfg`)to PyTorch `.pth`/ ONNX `.onnx`

After running this command, Darknet model is converted to PyTorch/ONNX format

```
python3 demo.py -weightfile weight/yolov4.weights -cfgfile yolov4.cfg -torch True
```

## Method to convert `.onnx` model to Myriad-X `.blob`

### Method1. (Not recommended) Convert `.onnx` file to OpenVINO IR format 

```
mo --input_model yolov4.onnx --output_dir models/IRs --model_name yolov4
```

### Convert OpenVINO IR to Myriad-X blob

```
python3 -m pip install blobconverter
```

```
python3 -m blobconverter --openvino-xml /path/to/xml --openvino-bin /path/to/bin --shaves 7
```

### Method2. Convert `.onnx` file to Myriad-X `.blob` format 

```
python3 -m blobconverter --onnx-model /path/to/onnx --shaves 6
```

