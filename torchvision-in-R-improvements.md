## Background

torch is a popular package for machine learning, and specifically
torchvision provides direct access to computer-vision models and 
datasets, but R support is missing some features compared to python.

## Related work

keras/tensorflow in R interface with python, and so are even more
difficult to install, compared to torch (uses C/C++ code).

## Details of your coding project

* Implement all of the torchvision data sets: https://github.com/mlverse/torchvision/issues/104
* Implement torchvision models covering 5 new computer-vision tasks: 
   - Object Detection model like FasterRCNN : https://github.com/mlverse/torchvision/issues/54#issuecomment-885201975 and [SSD](https://pytorch.org/vision/stable/models/ssd.html)
   - Instance Segmentation model like [Mask R-CNN](https://pytorch.org/vision/stable/models/mask_rcnn.html)
   - Keypoint Detection model like [Keypoint R-CNN](https://pytorch.org/vision/stable/models/keypoint_rcnn.html)
   - Semantic segmentation model like [FCN](https://pytorch.org/vision/stable/models/fcn.html)
   - Quantized models providing low footprint image embedding like [Quantized ResNet](https://pytorch.org/vision/stable/models/resnet_quant.html)

## Expected impact

Torch and torchvision are extremely popular so this project could have a large impact.

## Mentors

Contributors, please contact mentors below after completing at least one
of the tests below.

- EVALUATING MENTOR: Christophe Regouby <christophe.regouby@free.fr> is the maintainer
  of one of the packages in the torch ecosystem, and contributor to many R packages. 
- Toby Hocking <toby.hocking@r-project.org> is the author of numerous
  R packages, and has been mentor/admin for R-GSOC since 2013.


## Tests

Contributors, please do one or more of the following tests before
contacting the mentors above.

- Easy: install torch, follow instructions in one of the vignettes to make a figure using Rmd, show us your Rmd source and output HTML/PDF.
- Medium: adapt the [Loading data vignette](https://cloud.r-project.org/web/packages/torch/vignettes/loading-data.html) to the case of the [spam data](https://hastie.su.domains/ElemStatLearn/datasets/spam.data).
- Hard: fork torch and write a PR that adds your data loader for the spam data, along with tests and documentation.

## Solutions of tests

Contributors, please post a link to your test results here.
- EXAMPLE CONTRIBUTOR 1 NAME, LINK TO GITHUB PROFILE, LINK TO TEST
  RESULTS.

- Prateek Kumar, [GitHub Profile](https://github.com/Prateek0xeo), [Test Results](https://github.com/Prateek0xeo/gsoc25/tree/master)
- Akanksha Koshti, [GitHub Profile](https://github.com/koshtiakanksha), [Test Results](https://github.com/koshtiakanksha/GSOC/tree/main/torchvision_in_R)
- Priyanshu Tiwari, [GitHub Profile](https://github.com/plato-12), [Test Results](https://github.com/plato-12/gsoc-25-torchvision)
- Vidhaan Khare, [Github Profile](https://github.com/Vidhaankhare16), [Test Results](https://github.com/Vidhaankhare16/GSOC-2025-Torchvision-in-R-improvements)