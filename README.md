<h2>TensorFlow-FlexUNet-Image-Segmentation-REFUGE-Glaucoma-Fundus (2026/02/24)</h2>
Sarah T.  Arai<br>
Software Laboratory antillia.com<br><br>
This is the first experiment of Image Segmentation for <b>REFUGE-Glaucoma-Fundus</b> based on our <a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet</a> 
(TensorFlow Flexible UNet Image Segmentation Model for Multiclass), 
and a 1024x1024 pixels
<a href="https://drive.google.com/file/d/1tvPpy4p6X8IDbhHaRs3GdSghQq4LvKt7/view?usp=sharing">
<b>REFUGE-Glaucoma-Fundus-ImageMask-Dataset.zip</b></a> which was derived by us from <br><br>
<a href="https://www.kaggle.com/datasets/arnavjain1/glaucoma-datasets/data">
<b>Glaucoma Fundus Imaging Datasets</b> </a> on the kaggle.com.
<br><br>
<hr>
<b>Actual Image Segmentation for REFUGE-Glaucoma-Fundus Images of  1024x1024 pixels </b><br>
As shown below, the inferred masks predicted by our segmentation model trained by the dataset appear similar to the ground truth masks.
<br>
<b>rgb_map={Optic Disc:yellow,  Optic Cup:red}</b>
<br><br>
<table>
<tr>
<th>Input: image</th>
<th>Mask (ground_truth)</th>
<th>Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test/images/10005.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test/masks/10005.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test_output/10005.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test/images/10290.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test/masks/10290.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test_output/10290.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test/images/10395.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test/masks/10395.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test_output/10395.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>1  Dataset Citation</h3>
The dataset used here was derived from <br><br>
<a href="https://www.kaggle.com/datasets/arnavjain1/glaucoma-datasets/data">
<b>Glaucoma Fundus Imaging Datasets</b> </a> <br>
<b>Fundus images and OD/OC masks from ORIGA, REFUGE, and G1020 datasets</b> 
on the kaggle.com.
<br><br>
The following explanation was taken from the kaggle web site.
<br><br>
<b>About Dataset</b><br>
Contains fundus images and corresponding optic disc/cup segmentations and Glaucoma diagnosis information from three datasets: ORIGA, REFUGE, and G1020. <br>
Links to the corresponding papers are below.
<br>
ORIGA: <a href="https://pubmed.ncbi.nlm.nih.gov/21095735/">
https://pubmed.ncbi.nlm.nih.gov/21095735/</a><br>
REFUGE: <a href="https://ieee-dataport.org/documents/refuge-retinal-fundus-glaucoma-challenge">
https://ieee-dataport.org/documents/refuge-retinal-fundus-glaucoma-challenge</a><br>
G1020: <a href="https://arxiv.org/abs/2006.09158">https://arxiv.org/abs/2006.09158</a><br>
<br>
The datasets were modified to add fundus images cropped to the region of the optic disc and cup, and the corresponding masks (Images_Cropped and Masks_Cropped).
<br><br>
<b>License</b><br>
<a href="https://creativecommons.org/licenses/by-nc/4.0/">Attribution-NonCommercial 4.0 International</a>
<br>
<br>
<h3>
2 REFUGE-Glaucoma-Fundus ImageMask Dataset
</h3>
 If you would like to train this REFUGE-Glaucoma-Fundus Segmentation model by yourself,
please down load our dataset <a href="https://drive.google.com/file/d/1tvPpy4p6X8IDbhHaRs3GdSghQq4LvKt7/view?usp=sharing">
<b>REFUGE-Glaucoma-Fundus-ImageMask-Dataset.zip</b>
</a> on the google drive, expand the downloaded, and put it under <b>./dataset/</b> to be.
<pre>
./dataset
└─REFUGE-Glaucoma-Fundus
    ├─test
    │   ├─images
    │   └─masks
    ├─train
    │   ├─images
    │   └─masks
    └─valid
        ├─images
        └─masks
</pre>

<b>REFUGE-Glaucoma-Fundus Statistics</b><br>
<img src ="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/REFUGE-Glaucoma-Fundus_Statistics.png" width="512" height="auto"><br>
<br>
As shown above, the number of images of train and valid datasets is not enough to use for a training set of our segmentation model.
<br><br>

<b>Train_images_sample</b><br>
<img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/asset/train_images_sample.png" width="1024" height="auto">
<br>
<b>Train_masks_sample</b><br>
<img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/asset/train_masks_sample.png" width="1024" height="auto">
<br>
<h3>
3 Train TensorflowFlexUNet Model
</h3>
 We trained REFUGE-Glaucoma-Fundus TensorflowFlexUNet Model by using the following
<a href="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/train_eval_infer.config"> <b>train_eval_infer.config</b></a> file. <br>
Please move to ./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus, and run the following bat file.<br>
<pre>
>1.train.bat
</pre>
, which simply runs the following command.<br>
<pre>
>python ../../../src/TensorFlowFlexUNetTrainer.py ./train_eval_infer.config
</pre>
<hr>
<b>Model parameters</b><br>
Defined a small <b>base_filters=16</b> and a large <b>base_kernels=(11,11)</b> for the first Conv Layer of Encoder Block of 
<a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet.py</a> 
and a large num_layers (including a bridge between Encoder and Decoder Blocks).
<pre>
[model]
image_width    = 512
image_height   = 512
image_channels = 3
input_normalize = True
normalization  = False
num_classes    = 3
base_filters   = 16
base_kernels  = (11,11)
num_layers    = 8
dropout_rate   = 0.05
dilation       = (1,1)
</pre>
<b>Learning rate</b><br>
Defined a small learning rate.  
<pre>
[model]
learning_rate  = 0.00007
</pre>
<b>Loss and metrics functions</b><br>
Specified "categorical_crossentropy" and "dice_coef_multiclass".<br>
<pre>
[model]
loss           = "categorical_crossentropy"
metrics        = ["dice_coef_multiclass"]
</pre>
<b >Learning rate reducer callback</b><br>
Enabled learing_rate_reducer callback, and a small reducer_patience.
<pre> 
[train]
learning_rate_reducer = True
reducer_factor     = 0.5
reducer_patience   = 4
</pre>
<b>Early stopping callback</b><br>
Enabled early stopping callback with patience parameter.
<pre>
[train]
patience      = 10
</pre>
<b></b><br>
<b>RGB color map</b><br>
rgb color map dict for REFUGE-Glaucoma-Fundus 1+2 classes.<br>
<pre>
[mask]
mask_file_format = ".png"
;REFUGE-Glaucoma-Fundus 1+2
rgb_map = {(0,0,0):0, (255,255,0):1, (200,20,20):2,}
</pre>
<b>Epoch change inference callbacks</b><br>
Enabled epoch_change_infer callback.<br>
<pre>
[train]
epoch_change_infer       = True
epoch_change_infer_dir   =  "./epoch_change_infer"
epoch_changeinfer        = False
epoch_changeinfer_dir    = "./epoch_changeinfer"
num_infer_images         = 6
</pre>
By using this epoch_change_infer callback, on every epoch_change, the inference procedure can be called
 for 6 images in <b>mini_test</b> folder. This will help you confirm how the predicted mask changes 
 at each epoch during your training process.<br> <br> 
<b>Epoch_change_inference output at starting (1,2,3)</b><br>
<img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/asset/epoch_change_infer_at_start.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at middle-point (21,22,23)</b><br>
<img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/asset/epoch_change_infer_at_middlepoint.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at ending (44,45,46)</b><br>
<img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/asset/epoch_change_infer_at_end.png" width="1024" height="auto"><br>

<br>
In this experiment, the training process was stopped at epoch 46 by EarlyStoppingCallback.<br><br>
<img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/asset/train_console_output_at_epoch46.png" width="880" height="auto"><br>
<br>
<a href="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/eval/train_metrics.csv">train_metrics.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/eval/train_metrics.png" width="520" height="auto"><br>

<br>
<a href="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/eval/train_losses.csv">train_losses.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/eval/train_losses.png" width="520" height="auto"><br>
<br>
<h3>
4 Evaluation
</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus</b> folder, and run the following bat file to evaluate TensorflowFlexUNet model for REFUGE-Glaucoma-Fundus.<br>
<pre>
>./2.evaluate.bat
</pre>
This bat file simply runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetEvaluator.py  ./train_eval_infer.config
</pre>
Evaluation console output:<br>
<img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/asset/evaluate_console_output_at_epoch46.png" width="880" height="auto">
<br><br>Image-Segmentation-REFUGE-Glaucoma-Fundus

<a href="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/evaluation.csv">evaluation.csv</a><br>
The loss (categorical_crossentropy) to this REFUGE-Glaucoma-Fundus/test was very low, and dice_coef_multiclass  very high as shown below.
<br>
<pre>
categorical_crossentropy,0.0062
dice_coef_multiclass,0.9967
</pre>
<br>
<h3>5 Inference</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus</b> folder, and run the following bat file to infer segmentation regions for images by the Trained-TensorflowFlexUNet model for REFUGE-Glaucoma-Fundus.<br>
<pre>
>./3.infer.bat
</pre>
This simply runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetInferencer.py ./train_eval_infer.config
</pre>
<hr>
<b>mini_test_images</b><br>
<img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/asset/mini_test_images.png" width="1024" height="auto"><br>
<b>mini_test_mask(ground_truth)</b><br>
<img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/asset/mini_test_masks.png" width="1024" height="auto"><br>
<hr>
<b>Inferred test masks</b><br>
<img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/asset/mini_test_output.png" width="1024" height="auto"><br>
<br>
<hr>
<b>Enlarged images and masks for  REFUGE-Glaucoma-Fundus  Images of 1024x1024 pixels</b><br>
As shown below, the inferred masks predicted by our segmentation model trained by the dataset appear similar to the ground truth masks.
<br>
<b>rgb_map={Optic Disc:yellow,  Optic Cup:red}</b>
<br>
<br>
<table>
<tr>
<th>Input: image</th>
<th>Mask (ground_truth)</th>
<th>Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test/images/10020.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test/masks/10020.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test_output/10020.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test/images/10080.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test/masks/10080.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test_output/10080.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test/images/10138.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test/masks/10138.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test_output/10138.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test/images/10405.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test/masks/10405.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test_output/10405.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test/images/10447.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test/masks/10447.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test_output/10447.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test/images/10506.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test/masks/10506.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/REFUGE-Glaucoma-Fundus/mini_test_output/10506.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>
References
</h3>
<b>1. Segmentation and Classification of Glaucoma Using U-Net with Deep Learning Model</b><br>
M.B. Sudhan, M. Sinthuja, S. Pravinth Raja, J. Amutharaj, G. Charlyn Pushpa Latha, S. Sheeba Rachel, T. Anitha, T. Rajendran, Yosef Asrat Waji<br>
<a href="https://onlinelibrary.wiley.com/doi/10.1155/2022/1601354?msockid=3ec756cfd5d167d7342f47c9d4de66ff">
https://onlinelibrary.wiley.com/doi/10.1155/2022/1601354?msockid=3ec756cfd5d167d7342f47c9d4de66ff</a>
<br><br>
<b>2. Glaucoma detection from retinal fundus images using graph convolution based multi-task model</b><br>
Satyabrata Lenka, Zefree Lazarus Mayaluri, Ganapati Panda<br>
<a href="https://www.sciencedirect.com/science/article/pii/S2772671125000385">
https://www.sciencedirect.com/science/article/pii/S2772671125000385</a>
<br>
<br>
<b>3. Energetic Glaucoma Segmentation and Classification Strategies Using Depth Optimized Machine Learning Strategies</b><br>
V Elizabeth Jesi, Shabnam Mohamed Aslam, G Ramkumar, A Sabarivani, A K Gnanasekar, Prince Thomas<br>
<a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC8639261/">https://pmc.ncbi.nlm.nih.gov/articles/PMC8639261/</a>
<br><br>
<b>4. TensorFlow-FlexUNet-Image-Segmentation-Glaucoma-Fundus</b><br>
Toshiyuki Arai <br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Glaucoma-Fundus">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Glaucoma-Fundus</a>
<br><br>
<b>5. TensorFlow-FlexUNet-Image-Segmentation-Drishti-Glaucoma</b><br>
Toshiyuki Arai <br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Drishti-Glaucoma">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Drishti-Glaucoma</a>
<br>
<br>
<b>6. TensorFlow-FlexUNet-Image-Segmentation-Model</b><br>
Toshiyuki Arai <br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model
</a>
<br>
<br>
