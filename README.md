# CS4277/CS5477: Structure from Motion and Bundle Adjustment

## Setting Up

If you are using Anaconda, you can run the following lines to setup:
```bash
conda create -n sfm python==3.7.6
conda activate sfm
pip  install -r requirements.txt
```

## Running Scripts
To run the scripts:
```bash
python preprocess.py --dataset temple  # performs preprocessing for temple dataset
python preprocess.py --dataset mini-temple  # performs preprocessing for mini-temple dataset
python sfm.py --dataset temple # performs structure from motion without bundle adjustment 
python sfm.py --dataset mini-temple --ba # performs structure from motion with bundle adjustment on mini-temple dataset
python sfm.py --dataset mini-temple # performs structure from motion without bundle adjustment on mini-temple dataset
```

To visualize, run:
```bash
python visualize.py --dataset mini-temple  # visualize 3d point cloud from reconstruction.
```





# 1.mini-temple三维重建

```
(sfmwork4) PS D:\Study\rh\workspace\multiView\homework-04-lab03-sfm-ba-anoldfarmar-master> python .\visualize.py  

FEngine (64 bits) created at 00000165E8F5A050 (threading is enabled)
FEngine resolved backend: OpenGL
```

![image-20260113094246695](README.assets/image-20260113094246695.png)

# 2.temple三维重建



![image-20260113094455308](README.assets/image-20260113094455308.png)



# 3.Bundle Adjuestment优化相位姿和3D点位置

![image-20260113103422339](README.assets/image-20260113103422339.png)

优化结果：

mini-temple

![image-20260113103630223](README.assets/image-20260113103630223.png)



新增attactchToPathVisualize.py，指定poiints3d_save_file路径
