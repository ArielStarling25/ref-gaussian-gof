# Ref-Gaussian: Reflective Gaussian Splatting
### [[Project]](https://fudan-zvg.github.io/ref-gaussian) [[Paper]](https://arxiv.org/abs/2412.19282)

> [**Reflective Gaussian Splatting**](https://arxiv.org/abs/2412.19282),            
> [Yuxuan Yao](https://yaoyuxuanyyds.github.io/), Zixuan Zeng, [Chun Gu](https://sulvxiangxin.github.io/), [Xiatian Zhu](https://surrey-uplab.github.io/), [Li Zhang](https://lzrobots.github.io)  
> **ICLR 2025**

**Official implementation of "Reflective Gaussian Splatting".** 

## 🎥 Video

https://github.com/user-attachments/assets/99a9b449-f7b0-4db0-8f97-2ce5a5f5639d


## 🛠️ Pipeline
<div align="center">
  <img src="assets/pipeline.png"/>
</div><br/>



## ⚙️ Get started
### Installation
```bash
# Note: Using a WSL Subsystem on Windows
# -  Distributor ID: Ubuntu
# -  Description:    Ubuntu 22.04.5 LTS
# -  Release:        22.04
# -  Codename:       jammy

# Clone the repo
git clone https://github.com/ArielStarling25/ref-gaussian-gof.git --recursive
cd ref-gaussian

# We use GCC-10 natively to avoid C++ standard library clashes with CUDA 11.7
sudo apt-get update
sudo apt-get install gcc-10 g++-10 build-essential -y

# Create and activate conda environment
conda create -n ref-gaussian python=3.8 -y
conda activate ref-gaussian

# Install the Hermetic Build Tools and CUDA Toolkit
conda install -c conda-forge ninja eigen -y
conda install -c nvidia cuda-toolkit=11.7 cuda-nvcc=11.7 cuda-cudart=11.7.99 cuda-cudart-dev=11.7.99 -y

# Force the Environment Variables
export CC=gcc-10
export CXX=g++-10
export CUDA_HOME=$CONDA_PREFIX
export PATH=$CONDA_PREFIX/bin:$PATH
export CUDACXX=$CONDA_PREFIX/bin/nvcc
export CPATH=$CONDA_PREFIX/include/eigen3:$CPATH

export CC=gcc-10
export CXX=g++-10
export CUDA_HOME=$CONDA_PREFIX
export PATH=$CONDA_PREFIX/bin:$PATH
export CUDACXX=$CONDA_PREFIX/bin/nvcc
export CPATH=$CONDA_PREFIX/include:$CONDA_PREFIX/include/eigen3:$CONDA_PREFIX/targets/x86_64-linux/include:$CPATH
export LIBRARY_PATH=$CONDA_PREFIX/lib:$CONDA_PREFIX/lib64:/usr/lib/wsl/lib:$LIBRARY_PATH
export LD_LIBRARY_PATH=$CONDA_PREFIX/lib:$CONDA_PREFIX/lib64:/usr/lib/wsl/lib:$LD_LIBRARY_PATH
export LDFLAGS="-L$CONDA_PREFIX/lib -L$CONDA_PREFIX/lib64 -L/usr/lib/wsl/lib"

# Install pytorch (Force CUDA 11.7 wheels)
pip install torch==2.0.0 torchvision==0.15.0 torchaudio==2.0.0 --index-url https://download.pytorch.org/whl/cu117

# Install submodules
pip install submodules/cubemapencoder
pip install submodules/diff-surfel-rasterization
pip install submodules/simple-knn
pip install submodules/raytracing

# Installing tetra-nerf for triangulation
cd submodules/tetra-triangulation

# Install the required dependencies via conda-forge
conda install -c conda-forge -c nvidia cmake gmp cgal cuda-cudart=11.7.99 cuda-cudart-dev=11.7.99 -y
conda install -c conda-forge cmake gmp cgal --freeze-installed -y

# Re-apply Environment Variables
export CC=gcc-10
export CXX=g++-10
export CUDA_HOME=$CONDA_PREFIX
export PATH=$CONDA_PREFIX/bin:$PATH
export CUDACXX=$CONDA_PREFIX/bin/nvcc

# Point CPATH to Conda's include directory (so it finds CUDA and Eigen headers)
export CPATH=$CONDA_PREFIX/include:$CONDA_PREFIX/include/eigen3:$CONDA_PREFIX/targets/x86_64-linux/include:$CPATH

# Point Linkers to Conda libs and WSL2 drivers
export LIBRARY_PATH=$CONDA_PREFIX/lib:$CONDA_PREFIX/lib64:$CONDA_PREFIX/lib/stubs:$LIBRARY_PATH
export LD_LIBRARY_PATH=$CONDA_PREFIX/lib:$CONDA_PREFIX/lib64:/usr/lib/wsl/lib:$LD_LIBRARY_PATH
export LDFLAGS="-L$CONDA_PREFIX/lib -L$CONDA_PREFIX/lib64 -L/usr/lib/wsl/lib"

# Run CMake using the native GCC-10 compilers
cmake . \
    -DCMAKE_C_COMPILER=gcc-10 \
    -DCMAKE_CXX_COMPILER=g++-10 \
    -DCMAKE_CUDA_HOST_COMPILER=g++-10 \
    -DCMAKE_POLICY_VERSION_MINIMUM=3.5

make 
pip install -e .

# Install other dependencies
cd ../..
pip install -r requirements.txt
pip install wheel

pip install git+https://github.com/NVlabs/nvdiffrast.git --no-build-isolation
```


### Dateset
We mainly test our method on [Shiny Blender Synthetic](https://storage.googleapis.com/gresearch/refraw360/ref.zip), [Shiny Blender Real](https://storage.googleapis.com/gresearch/refraw360/ref_real.zip), [Glossy Synthetic](https://liuyuan-pal.github.io/NeRO/) and [NeRF Synthetic dataset](https://drive.google.com/drive/folders/128yBriW1IG_3NJ5Rp7APSTZsJqdJdfc1). Please run the script `nero2blender.py` to convert the format of the Glossy Synthetic dataset.


###  Running
We provide the script to test our code on each scene of datasets. Just run:
```
sh train.sh
```
You may need to modify the path in `train.sh`

<details>
<summary><span style="font-weight: bold;">Command Line Arguments for train.py</span></summary>

  #### --iteration
  The number of total iteration for training.

  #### --lambda_normal_smooth 
  The strength of normal smooth loss.
  
</details>
<br>

### Evaluation
```
python eval.py --white_background --save_images --model_path output/NAME_OF_THE_SCENE
```
You will get PSNR/SSIM/LPIPS/FPS results.



## Acknowledgement

This work is built on many amazing research works:

- [3DGS-DR](https://github.com/gapszju/3DGS-DR)
- [2DGS](https://github.com/hbb1/2d-gaussian-splatting)
- [Raytracing](https://github.com/ashawkey/raytracing)



## 📜 BibTeX
```bibtex
@inproceedings{yao2025refGS,
  title={Reflective Gaussian Splatting},
  author={Yao, Yuxuan and Zeng, Zixuan and Gu, Chun and Zhu, Xiatian and Zhang, Li},
  booktitle={ICLR},
  year={2025},
}
```
