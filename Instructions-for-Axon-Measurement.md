_# Note:_
_# 1. Resolution of images must be the same.__
_# 2. All operations can be done in the same folder (each code generates processed files with different names)._

1. Color_normalization.m
	Normalizes images
Prepare an image where the background signal is removed (on Photoshop, ImageJ, etc…) as a reference. 
	`ref = imread('reference image here.jpg');`
	Run with folder containing all ‘###.jpg’.
	You may need to delete the normalized image generated from the reference image.
The output is ‘normalized_###.jpg’

2. Padding_batch.m
	Normalizes image size
	Run with folder containing all ‘normalized_###.jgp’ produced from Color_normalization.m
The output is ‘padded_###.jpg’

3. Axon_detection_CannyEdge_activecontour_ver2.m
	Detects axons and makes binary images 
	Run with folder containing all ‘padded_###.jgp’ produced from Padding_batch.m
	Note: If the signal is Red, change line 14 from green: I = I(:, :, 2); to red: I = I(:, :, 1); 
			You may need to adjust parameters accordingly.
The output is ‘BW_###.jpg’
4. Merge_nissl_ver2.m
	Merges the binary images with DAPI/Nissl images to facilitate manual ROI detection.
Run with folder containing all ‘padded_###.jgp’ and ‘BW_###.jpg’ produced from Axon_detection_CannyEdge_activecontour_ver2.m.
The output is ‘merged_###.jpg’

5. Outside of Matlab
	ROI selection
	You must manually select an ROI and fill outside of the area with red.
	Run with folder containing all ‘merged_###.jpg’ produced from Merge_nissl_ver2.m.

6. Get_Values_from_ROIs_ver2_PC.m
	Counts the number of positive pixels and total pixels in ROIs.
	The output is Excel file.