# Experimental Features listings

## 07 August 2021
- Edge detection model added. Using Canny edge detection from https://github.com/DCurro/CannyEdgePytorch/blob/master/canny.py
- Considering removing unneeded features as the code is a little bit stuffed. Perhaps removing EfficientDet as it might not be required (heavy GPU required for computation, model size (much) larger than Yolov5 another reason). Otherwise, consider removing FNST as it doesn't give good results. 

## 04 August 2021
- Included Fast Neural Style Transfer (FNST) model. Note the output is funny but not quite beautiful in one's viewpoint (whom one isn't very artistic hah)!
- Moved `show_frame` and their equivalent functions to another file `show_frame_utils`. Now, **additional value might be available to change in that file. E.g. EfficientDet's detection threshold**. 
### Known Issues: 
- cv2 Assertion Error. **How to solve? Unknown. Try another model or restart the program (no guarantee will solve the problem)** . 

## 26 July 2021
- New development branch with added PyTorch implementation (taken from [Yet-Another-EfficientDet-Pytorch](https://github.com/zylo117/Yet-Another-EfficientDet-Pytorch/tree/master)). After some changes to use PyTorch for most calculations, while somewhat laggy (due to CPU constraint running at 100%, one believes), it works! 
- CPU is running at 100% due to `efficientnet.utils_extra` using CPU to calculate some values. One tries to implement it in PyTorch putting calculations on CUDA. This does decrease CPU usage, yet adds (perhaps unnecessary) overhead, perhaps even worse, converting back to CPU is a must to get the integer value. Hence, memory bandwidth transferring between GPU and CPU further restraint, hence the calculation is left on CPU. If required, could uncomment the code that one wrotes for putting on CUDA (and test, make changes until one find a way to make it sufficiently effective and/or efficient). 

## 24 July 2021
- On branch `dev2` there are some support for TensorFlow EfficientDet models. However, these models might not be able to predict on GPU, causing them to be very laggy. The particular reason for this is PyTorch's and TensorFlow's CUDA do not match on CUDA 11. TensorFlow 2.4 requires 11.0, TF 2.5 requires 11.2, while PyTorch requires 11.1. 
- While one am not downgrading version to 10.2, TF and PyTorch might both support CUDA 10.2, requiring checking of history to confirm (for TF). 