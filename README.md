# 3D-Reconstruction-With-Drone-Images-Internal
A comparative evaluation of traditional photogrammetry (e.g. Agisoft Metashape) against other methods such as deep learning-based 3D reconstruction. The ultimate goal is to identify a cost efficient yet power tool for 3D reconstruction.

## About 
This project explores 3D reconstruction of buildings from drone-captured imagery using a range of traditional photogrammetry and modern machine learning /deep learning approaches.  

We investigate and compare different reconstruction methodologies, ranging from traditional Structure-from-Motion (SfM) and Multi-View Stereo (MVS) techniques implemented in software such as Agisoft Metashape, to deep learning-based approaches such as the Visual Geometry Grounded Transformer (VGGT).  

Our goal is to evaluate the capabilities, reconstruction quality, computational efficiency, and practical applications of these different methods, providing insights into the evolving landscape of 3D reconstruction and computer vision. The ultimate goal is to explore the cheaper / free / open source method to achieve similar outcome compare to that of the professional software like Agisoft Metashape, which is robust but rather expensive. To compare the reconstructed 3D scenes, we used the open source tool CloudCompare.

This is an on going project, we will be adding new methods, implementations, and comparative results as time goes.  


## Contact 
For any questions, feedback, or collaboration opportunities, please feel free to reach out to me via [LinkedIn](https://www.linkedin.com/in/y-stan-chen/).


## Data Source
Currently, we use an identical set of the drone images of BCIT Health Science Building, total counts 134, all in RGB, kindly provided by BCIT Faculty Dr. Eric Saczuk. The area being studied is around here ([link to Google Map](https://maps.app.goo.gl/qNuMXUT7322dqUQGA)). The building in the middle with red line pattern surrounding itself is the Health Science Building.  
<br>
(North up) 
![Area Being Studied](images/GMap_BCITHealthSciBd.png)  
<br>

Sample Raw Drone Images:

<table>
  <tr>
    <td align="center">
      <a href="SampleDroneImages/DJI_20231028120032_0007_W.JPG">
        <img src="SampleDroneImages/DJI_20231028120032_0007_W.JPG" width="400" height="300">
      </a>
      <br>
    </td>
    <td align="center">
      <a href="SampleDroneImages/DJI_20231028120101_0021_W.JPG">
        <img src="SampleDroneImages/DJI_20231028120101_0021_W.JPG" width="400" height="300">
      </a>
      <br>
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="SampleDroneImages/DJI_20231028120309_0083_W.JPG">
        <img src="SampleDroneImages/DJI_20231028120309_0083_W.JPG" width="400" height="300">
      </a>
      <br>
    </td>
    <td align="center">
      <a href="SampleDroneImages/DJI_20231028120326_0091_W.JPG">
        <img src="SampleDroneImages/DJI_20231028120326_0091_W.JPG" width="400" height="300">
      </a>
      <br>
    </td>
  </tr>
</table>
<br>


## Methodology
<strong>Traditional photogrammetry</strong>: [Agisoft Metashape](https://www.agisoft.com/), V2.3.2, build 22956 <br>
<strong>Deep learning-based reconstruction</strong>: Visual Geometry Grounded Transformer ([VGGT](https://arxiv.org/abs/2503.11651)) <br>
<strong>Comparing tool</strong>: [CloudCompare](https://www.cloudcompare.org/), V2.13.2 Kharkiv (7/08/2024) <br>


## Technical Environment 
All implementations and inferencings were done locally with the same PC.
<br>
CPU: Intel i7 13700K, RAM: DDR5 64GB, GPU: RTX 4070 FE 12G <br>
OS: Windows 11, WSL Ubuntu 24.04.5 LTS <br>
Python: 3.12.13 <br>
Pytorch: 2.13.0+cu130 <br>
<br>

## Evaluation
For now, our evaluation will be a comparison in terms of Cloud-to-Cloud Distance (C2C) between the point clouds produced from various methods using the open source tool CloudCompare. We are more focused on qualitative comparison instead of quantitative, because C2C is the calculation of nearest-neighbour distances that measures geometric consistency between reconstructions, not absolute accuracy against ground truth. In particular, without an independent ground-truth reference dataset, these measurements only indicate geometric agreement between the reconstruction methods rather than their actual accuracy. 

In this project, we will treat the 3D point cloud / mesh exported from Agisoft Metashape as the ground truth, since we want to find a good and cheaper alternative to the Agisoft. Do note that the 3D reconstruct exported from Agisoft Metashape itself may not be perfect. Moreover, in order to make use of the C2C calculation in CloudCompare, we first align and rescale the two point clouds being compared with the Align function of CloudCompare. In the Results section, we will illustrate the C2C differences, with color gradient scale, as calculated by CloudCompare.
<br>

## Results
First, let's present the DEM (Digital Elevation Model) and top down view of 3D reconstruction of the area being studied produced by Agisoft Metashape. <br>

DEM by Agisoft Metashape:  
<br>
(North up)  
![DEM Agisoft Metashape](images/BCIT_HealSciBd_AgiSoft_DEM.png "DEM Agisoft Metashape")  
<br>

Top down view of 3D reconstruction by Agisoft Metashape:  
<br>
(North up)  
![Top Down 3D Agisoft Metashape](images/AgiSoft_Export_3D_BCITHealthSciBd_TopDown.png "Top Down 3D Agisoft Metashape") 
<br>

Then the top down view of 3D reconstruction of the area being studied produced by VGGT. <br>
<br>
Top down view of 3D reconstruction by VGGT:  
<br>
(North up)  
![Top Down 3D VGGT](images/VGGT_Export_3D_BCITHealthSciBd_TopDown.png "Top Down 3D VGGT") 
<br>

<br>
Here is the top down view of the 3D map with Cloud-to-Cloud Distance (C2C) between the point clouds produced by Agisoft Metashape and VGGT, where the absolute C2C distance is the scalar field being color-coded. The color scale, Blue - Green - Yellow - Red, indicates the relative value of the absolute C2C distances. The more Blue indicating smaller difference, meaning the underlying region is similar between the two point clouds, while the more Red indicating larger difference of the underlying region.  <br>
<br>
(North up)

![Top Down Diff](images/VGGT_VS_Agisoft_Diff_V2.png "Top Down Diff") 
<br>

<br>
<strong>Link to the 3D models by Agisoft Metashape and VGGT: </strong> <br>

(View interactive 3D viewer [here](https://hosting-3d-reconstruction.onrender.com) or download the .PLY files in results folder of this repo) <br>
Link to 3D viewer: https://hosting-3d-reconstruction.onrender.com  

<br>
<br>
Inferencing with VGGT:  

![InferenceVGGT](images/InferenceVGGT_BCIT_HSc_mE.png "InferenceVGGT")  
<br>
Speaking of the time spent, with Agisoft Metashape, it took about 30 min to align the provided 134 images, then ~1.5hr to generate the DEM (Digital Elevation Model), and ~2hr to produce the 3D mesh/model. In total, the time spent for Agisoft Metashape to produce the 3D model would be about 4+ hrs. With VGGT, time spent was much reduced, where the data loading time (of all 134 images) was 39.6 sec, and the inferencing took about 12min 24 sec. Let's say about 15 min, or a quarter, in total for VGGT. 
<br>


## Discussion
By observing the images "AgiSoft_Export_3D_BCITHealthSciBd_TopDown.png", "VGGT_Export_3D_BCITHealthSciBd_TopDown.png" and "VGGT_VS_Agisoft_Diff_V2.png", the 3D reconstructions produced by VGGT have major issues where tall objects exist, such as tall trees and the billboard. For example, the building to the south of the Health Science Building, there is a tall billboard displaying "BCIT" logo. While this can be seen clearly from the 3D reconstruction of AgiSoft Metashape, it is missing in the one from VGGT. In addition, whenever there is presence of tall trees, the VGGT one would display a cavity. For the Health Science Building in the center, the short building to its north, the warehouse type building to its east, and the parking lot to its slight north, the VGGT is able to produce 3D structures that are similar to the ones produced by Agisoft Metashape. Note that the roof of the Health Science Building and other surrounding buildings are relatively flat, and does not have any sharply tall objects. This demonstrates the VGGT's capability when handling more flat areas.  

<br>
(Rotated 3D point cloud to show the billboard as produced by AgiSoft Metashape)  

![TheAngleShowingBillboard](images/TheAngleShowingBillboard.png "TheAngleShowingBillboard")  
<br>

<br>
(Rotated 3D point cloud to show the billboard and trees missing as produced by VGGT)  

![TheAngleShowingBillboardMissing_VGGT](images/TheAngleShowingBillboardMissing_VGGT.png "TheAngleShowingBillboardMissing_VGGT")  
<br>

In terms of the time spent, the VGGT has a clear advantage. The total time is ~15 min by VGGT and 4+ hr by Agisoft Metashape, as demonstrated earlier in Results section, which 16 times difference. In addition, the VGGT does not require human intervention and was able to produce the 3D model directly. With Agisoft Metashape, users would need to manually check the intermediate steps and products to proceed to the next stages of 3D reconstruction. This human intervention intermediate steps however, can be an advantage, because it allows the user to make adjustments or corrections to reduce errors. 

For the cost in money, VGGT is currently open source with source code available on [GitHub](https://github.com/facebookresearch/vggt), while Agisoft Metashape can be costly. From the official website (https://www.agisoft.com/buy/online-store/), the Agisoft Metashape Professional Edition is $3499, and Standard Edition is $179, with Educational license and SaaS options available.

In conclusion, the VGGT approach provides a cheaper and quicker way to produce 3D reconstruction of the site, while being less robust, comparing to the traditional photogrammetry method with Agisoft Metashape.

## Future Work
For future work, we will continue to explore other methods as well as different datasets for 3D reconstruction. In the near future, we will give a try on the VGGT Omega (2026), which is a follow-up of original VGGT in 2025.


## References

(1) Agisoft Metashape, V2.3.2, build 22956, https://www.agisoft.com/ <br>
(2) Visual Geometry Grounded Transformer(VGGT), https://arxiv.org/abs/2503.11651 <br>
(3) CloudCompare, V2.13.2 Kharkiv (7/08/2024), https://www.cloudcompare.org/  <br>


