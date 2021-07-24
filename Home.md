# Experimental Features listings

## 24 July 2021
- On branch `dev2` there are some support for TensorFlow EfficientDet models. However, these models might not be able to predict on GPU, causing them to be very laggy. The particular reason for this is PyTorch's and TensorFlow's CUDA do not match on CUDA 11. TensorFlow 2.4 requires 11.0, TF 2.5 requires 11.2, while PyTorch requires 11.1. 
- While one am not downgrading version to 10.2, TF and PyTorch might both support CUDA 10.2, requiring checking of history to confirm (for TF). 