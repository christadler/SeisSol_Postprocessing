# SeisSol_Postprocessing

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25746301.svg)](https://doi.org/10.5281/zenodo.25746301)
[![License](https://img.shields.io/badge/License-BSD%203--Clause-blue.svg)](https://opensource.org/licenses/BSD-3-Clause)

Postprocessing steps for DT-Geo workflow

## Step3.sh: Postprocessing scripts
Run script on the outputs directory of SeisSol_ParamStudies

Depending on your setup, you might need to:
* adjust the path to SeisSol
* adjust the conditions of the for-loop for fewer/more catalog entries
* adjust the path of the directory in which the outputs from the previous block are stored

## PrepareData4SDLUpload.sh: Select data for SDL upload
The script will copy all necessary files in a new directory 

Adjust:
* input_dir: Directory with all input parameters (typically in /work)
* output_dir: Directory with all SeisSol outputs  (typically in /scratch)
* sdl_dir: Directory that will be uploaded to the SDL (typically in /scratch)

## UploadSDL.sh: Install and Upload data to the SDL
This file explains how to install the SDL and how the SDL wizard can be used to upload the data. So far we are using the SDL Command Line Interface, we might later shift to the Python SDK (https://sdlctl.readthedocs.io/latest/sdk/overview/).
