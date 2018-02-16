VERSION 0.0.1

Boutiques descriptor for the slicer CLI module Resample Scalar/Vector/DWI Volume. The current version of the boutiques descriptor allows to apply a transformation to a volume.
## Boutiques descriptor

This tool has been described by a [Boutiques](https://github.com/boutiques/boutiques) descriptor with the following inputs:

| Name 	| Id 	| Type 	| Optional 	| Details 	|
|----------------------	|-----------------	|--------	|----------	|-------------------------------------------------------------------------------------------------------------	|
| Input  	| input 	| Path 	| No 	| Input image to resample 	|
| Centered transform 	| centered_flag 	| Flag 	| No 	| Set the center of the transformation to the center of the input image 	|
| Transformation 	| transform 	| Path 	| No 	| Path to the transformation file 	|
| Interpolation method 	| interpolation 	| String 	| No 	| Interpolation method to use ("linear", "nn" (nearest neighborhoor), "ws" (WindowedSinc)or "bs" (BSpline) ). 	|
| Output filename 	| output_filename 	| Path 	| No 	| Filename for the output 	|
| Log filename 	| log_file_name 	| Path 	| No 	| Log filename 	|

Example of JSON invocation scheme for this tool :
```JSON
{
    "input": "/media/gregory/Acer/Users/grego/Documents/CNI/Datasets/UConn_Gregory/Wolfson_cc_axonal-degen/sub-001/ses-01/sub-001_ses-01_MPRAGE.nii.gz",
    "output_filename": "/media/gregory/Acer/Users/grego/Documents/CNI/Datasets/UConn_Gregory/Wolfson_cc_axonal-degen-results/sub-001/ses-01/sub-001_ses-01_rTMS_MPRAGE_2.nii.gz",
    "centered_flag": true,
    "transform": "/media/gregory/Acer/Users/grego/Documents/CNI/Datasets/UConn_Gregory/Wolfson_cc_axonal-degen/sub-001/ses-01/sub-001_ses-01_T1w-transform.h5",
    "interpolation": "linear",
    "log_file_name":"/media/gregory/Acer/Users/grego/Documents/CNI/Datasets/UConn_Gregory/Wolfson_cc_axonal-degen-results/sub-001/ses-01/sub-001_ses-01_rTMS_MPRAGE_2.log"
}
```

## Launch it

The following bash script is an example of how to use this descriptor to resample 4 images (2 with 'nn' interpolation and two with 'linear' interpolation) for 100 subjects. The script create 4 invocation schemes per subject and then uses Bosh (Boutiques Shell) to launch the tool using the previously created invocation schemes

```{r, engine='bash', code_block_name}
#!/bin/bash
# -----------------------------------------------------------------------------
# Variables to be set by the user
# Working directory
cd /home/gregory/
# Path to the project
dropbox="/home/gregory/Dropbox (Partners HealthCare)/"
folnam_project=${dropbox}"/Katharina_Gregory_Wolfson-cc-project-data/"
ses="01" # session ID of the session to which apply the script
# Path to the boutiques descriptor of ResampleScalar/Vector/DWIVolume
#descriptor="/media/gregory/Acer/Users/grego/Documents/CNI/boutiques_tools/resamplescalarvectordwivolume/resamplescalarvectordwivolume-local.json"
descriptor="/home/gregory/Dropbox (Partners HealthCare)/Katharina_Gregory_Wolfson-cc-project-data/Descriptors/resamplescalarvectordwivolume/resamplescalarvectordwivolume-docker.json"

# Input images suffix
t1w="MPRAGE" # T1w in native space
t2w="rT1w_T2w" # T2w registered to T1w
icc="rT1w_ICC" # ICC mask in T1w space
brainseg="rT1w_WMH_brain_seg" # Brain mask in T1w space

# Transformation file suffix
tf="T1w-transform.h5"

# Output images suffix
t1w_tms="rTMS_MPRAGE" # T1w in TMS space
t2w_tms="rTMS_T2w" # T2w in TMS space
icc_tms="rTMS_ICC" # ICC in TMS space
brainseg_tms="rTMS_WMH_brain_seg" # Brain mask in TMS space

# Input and output folders
fromKatharina=${folnam_project}"fromKatharina/"
fromNicola=${folnam_project}"fromNicola/"
folnam_output=${folnam_project}"fromGregory/toTrueMidSag/"

# End of the variable to be set
# -----------------------------------------------------------------------------

# Create output folder
if [ ! -d "${folnam_output}" ]; then
	mkdir "${folnam_output}"
fi

# For each subject
for count in {1..100}
do
	# Format subject ID (variable $index)
	printf -v index "%03d" $count
	echo 'Starting pipeline for subject '$index 
	
	# Create output folder if does not exist
	# subject folder
	if [ ! -d "${folnam_output}"sub-"${index}" ]; then
	mkdir "${folnam_output}"sub-"${index}"
	fi
	# session folder
	if [ ! -d "${folnam_output}"sub-"${index}"/ses-"${ses}" ]; then
	mkdir "${folnam_output}"sub-"${index}"/ses-"${ses}"	
	fi
	
	# Creating the paths...
	# ... for the inputs
	filpat_t1w="${fromNicola}"sub-"${index}"/ses-"${ses}"/sub-"${index}"_ses-"${ses}"_"$t1w".nii.gz"" 
	filpat_t2w=${fromNicola}"sub-"${index}"/ses-"${ses}"/sub-"${index}"_ses-"${ses}"_"$t2w".nii.gz"
	filpat_icc=${fromNicola}"sub-"${index}"/ses-"${ses}"/sub-"${index}"_ses-"${ses}"_"$icc".nii.gz"
	filpat_brainseg=${fromNicola}"sub-"${index}"/ses-"${ses}"/sub-"${index}"_ses-"${ses}"_"$brainseg".nii.gz"
	filpat_tf=${fromKatharina}"sub-"${index}"/ses-"${ses}"/sub-"${index}"_ses-"${ses}"_"$tf
	# ... for the outputs
	filpat_t1w_tms="${folnam_output}"sub-"${index}"/ses-"${ses}"/sub-"${index}"_ses-"${ses}"_"$t1w_tms".nii.gz""
	filpat_t2w_tms=${folnam_output}"sub-"${index}"/ses-"${ses}"/sub-"${index}"_ses-"${ses}"_"$t2w_tms".nii.gz"
	filpat_icc_tms=${folnam_output}"sub-"${index}"/ses-"${ses}"/sub-"${index}"_ses-"${ses}"_"$icc_tms".nii.gz"
	filpat_brainseg_tms=${folnam_output}"sub-"${index}"/ses-"${ses}"/sub-"${index}"_ses-"${ses}"_"$brainseg_tms".nii.gz"
	# ... for the logs
	filpat_t1w_logs="${folnam_output}"sub-"${index}"/ses-"${ses}"/sub-"${index}"_ses-"${ses}"_"$t1w_tms".log""
	filpat_t2w_logs=${folnam_output}"sub-"${index}"/ses-"${ses}"/sub-"${index}"_ses-"${ses}"_"$t2w_tms".log"
	filpat_icc_logs=${folnam_output}"sub-"${index}"/ses-"${ses}"/sub-"${index}"_ses-"${ses}"_"$icc_tms".log"
	filpat_brainseg_logs=${folnam_output}"sub-"${index}"/ses-"${ses}"/sub-"${index}"_ses-"${ses}"_"$brainseg_tms".log"
	# ... for the invocation schemes
	filpat_t1w_scheme="${folnam_output}"sub-"${index}"/ses-"${ses}"/sub-"${index}"_ses-"${ses}"_"$t1w_tms"_invocation.json""
	filpat_t2w_scheme=${folnam_output}"sub-"${index}"/ses-"${ses}"/sub-"${index}"_ses-"${ses}"_"$t2w_tms"_invocation.json"
	filpat_icc_scheme=${folnam_output}"sub-"${index}"/ses-"${ses}"/sub-"${index}"_ses-"${ses}"_"$icc_tms"_invocation.json"
	filpat_brainseg_scheme=${folnam_output}"sub-"${index}"/ses-"${ses}"/sub-"${index}"_ses-"${ses}"_"$brainseg_tms"_invocation.json"
 	
	# Creating the invocation schemas
	# Liner interpolation for t1w and t2w
	echo -e "{\n\"input\":\"'$filpat_t1w'\",\n\"output_filename\":\"'$filpat_t1w_tms'\",\n\"transform\":\"'$filpat_tf'\",\n\"centered_flag\":true,\n\"interpolation\":\""linear"\",\n\"log_file_name\":\"'$filpat_t1w_logs'\"\n}" > "$filpat_t1w_scheme"
	echo -e "{\n\"input\":\"'$filpat_t2w'\",\n\"output_filename\":\"'$filpat_t2w_tms'\",\n\"transform\":\"'$filpat_tf'\",\n\"centered_flag\":true,\n\"interpolation\":\""linear"\",\n\"log_file_name\":\"'$filpat_t2w_logs'\"\n}" > "$filpat_t2w_scheme"
	# Nearest neighbor interpolation for ICC and brain segmentation
	echo -e "{\n\"input\":\"'$filpat_icc'\",\n\"output_filename\":\"'$filpat_icc_tms'\",\n\"transform\":\"'$filpat_tf'\",\n\"centered_flag\":true,\n\"interpolation\":\""nn"\",\n\"log_file_name\":\"'$filpat_icc_logs'\"\n}" > "$filpat_icc_scheme"
    echo -e "{\n\"input\":\"'$filpat_brainseg'\",\n\"output_filename\":\"'$filpat_brainseg_tms'\",\n\"transform\":\"'$filpat_tf'\",\n\"centered_flag\":true,\n\"interpolation\":\""nn"\",\n\"log_file_name\":\"'$filpat_brainseg_logs'\"\n}" > "$filpat_brainseg_scheme"

	# Execute with boutiques
	bosh exec launch "$descriptor" "$filpat_t1w_scheme"
	bosh exec launch "$descriptor" "$filpat_t2w_scheme"
	bosh exec launch "$descriptor" "$filpat_icc_scheme"
	bosh exec launch "$descriptor" "$filpat_brainseg_scheme"

done
```