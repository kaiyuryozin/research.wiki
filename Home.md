# Welcome to the research wiki!
# the people's comma
## the paper
[Learning a Driving Simulator](http://arxiv.org/abs/1608.01230)
## the comma.ai driving dataset
[Bloomberg](http://www.bloomberg.com/features/2015-george-hotz-self-driving-car/)での7時間余りの高速道路運転データであり、深層学習による訓練に十分なものです。
## Examples
このデータセットを使用する方法を示すために、2つの機械学習実験を行います。 (https://github.com/commaai/research/raw/master/images/selfsteer.gif)
[Training a steering angle predictor](https://github.com/commaai/research/blob/master/SelfSteering.md) 
![Training a steering angle predictor](https://github.com/commaai/research/raw/master/images/selfsteer.gif)   
[Training a generative image model](https://github.com/commaai/research/blob/master/DriveSim.md)  
![Training a generative image model](https://github.com/commaai/research/raw/master/images/drive_simulator.gif)  

## Downloading the dataset
```
./get_data.sh
```