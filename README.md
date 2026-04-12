# yolov5模型转换文档：

pt转onnx：

(1) 环境配置：任意yolov5环境即可

(2) 进入rk-yolov5目录在终端输入：

(3) python export.py --weights xxx.pt --img 640 --include onnx --opset 12 --batch-size 1（xxx.pt为你自己训练的模型文件，需放到rk-yolov5目录下）

(4) 得到所需的onnx模型（转换完后在netron中检验）

输入输出头如下：

![p1](./readme-image/p1.png)