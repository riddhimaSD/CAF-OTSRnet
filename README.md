# **CAF-OTSRNET**
## Cross Attention Fusion Optical Guided Thermal Super Resolution Network

## Live Demo
CAF-OTSRNET live demo can be tested at https://huggingface.co/spaces/biconcavelens/civic-minds-demo

How to use the Demo:

    Upload: Click "Upload .npz file" and select a preprocessed data patch.

    Submit: Press the "Submit" button to run the model.

    Visualize: The interface will display the low-resolution input, the ground-truth thermal 
    image,and our model's high-resolution output side-by-side. Performance metrics like
    RMSE and PSNR are also calculated.



## Model Architecture
Enhanced CAF-OTSRNet v2

Enhanced CAF-OTSRNet v2 is a sophisticated, multi-branch neural network designed for thermal super-resolution. It intelligently fuses low-resolution thermal imagery with high-resolution optical and texture data to generate physically consistent and artifact-free high-resolution thermal maps.

The architecture is composed of five main stages:

1. Enhanced Geometric Alignment

This initial stage corrects misalignments between the optical and thermal sensor data. It uses a two-step process:

    Affine Transformation: A spatial transformer network learns global rotation, translation, and scaling for coarse alignment.

Deformable Adjustment: A dense displacement field is learned to correct local, non-rigid distortions, providing sub-pixel precision.

2. Three-Branch Modality-Specific Encoding

The model processes inputs through three parallel encoders to extract features specific to each modality.

    Thermal Encoder: A multi-scale residual encoder processes the low-resolution thermal input to capture its spatial features.

Optical Encoder: This branch processes 9 optical bands and 3 spectral indices (NDVI, NDWI, NDBI) using band-grouping and channel attention to create multi-scale optical features.

Texture Encoder: A lightweight network processes Sobel texture maps from the Red and NIR bands to generate global texture descriptors.

3. Safe Multi-Modal Fusion System

This stage intelligently combines the features from the three encoders.

    Cross-Attention Fusion: The deepest thermal features act as queries to attend to the optical features, transferring relevant details.

Texture Safety Net: An innovative feature of this model, this module generates per-pixel "safety scores" that are used to suppress optical texture artifacts, preventing them from being incorrectly transferred to the thermal output.

4. Progressive Super-Resolution Decoder

The fused features are progressively upscaled using a Laplacian Pyramid approach. The decoder predicts residual details at each level (32×32→64×64→128×128), which are added to the upsampled feature maps to enhance sharpness and preserve detail. It also integrates multi-scale features from the thermal encoder via skip connections.

5. Multi-Head Output System

The decoder feeds into multiple output heads for comprehensive analysis.

    Super-Resolution Head: Generates the final high-resolution thermal image.

Uncertainty Head: Produces a per-pixel map indicating the model's confidence in its predictions, which is crucial for reliability.

Emissivity Head (Optional): Predicts a per-pixel emissivity map, which can be used to enforce physics-based loss during training.


## Setup

🔧 Local Setup & Usage

To run this project on your local machine, follow these steps.

Prerequisites

`Python 3.8+
PyTorch
Git`

Installation

Clone the repository:

`git clone https://github.com/biconcavelens/CAF-OTSRNet.git
cd CAF-OTSRNet`

Install the required Python packages:

`pip install -r requirements.txt`

Running the Demo App

Launch the web application:
`streamlit run app.py`
