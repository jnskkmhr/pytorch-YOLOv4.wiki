Convert Darknet (`weights` and `cfg`)to PyTorch `.pth`/`.onnx`

`python3 demo.py -weightfile weight/yolov4.weights -cfgfile yolov4.cfg -torch True`

Convert `.onnx` file to OpenVINO IR format 
`mo --input_model yolov4.onnx --output_dir models/IRs --model_name yolov4`