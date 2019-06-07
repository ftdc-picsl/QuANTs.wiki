A number of different labeling systems are available for obtaining summary measures. 

* ~~mindboggle~~ braincolorLabels: labels obtained from the joint label fusion (JLF) pipeline, they include both cortical and non-cortical structures. The meta-info is found in the "braincolorLabels" and "braincolorLabelsExtended" data.frames that are included in QuANTs. The 'Extended' contains info for labels that do not appear in our pipeline, but are technically part of the pipeline.
* brain: this 'system' contains one measure, the volume of the generated brain mask image
* antsct: the classes from the 6-class segmentation step in the ANTs pipeline 
* jhuLabels: white matter labels defined in template space
* jhuTracts: white matter labels defined in template space
* midevel: deep gray labels defined in a template space

## ~~mindboggle~~ brainCOLOR
This is the "main" labeling system that we use. It includes 134 unique labels, 98 of which are cortical regions (homologous regions in right and left hemispheres have separate labels). The cortical labels are masked to only include voxels with a non-zero cortical thickness. 

Klein, Arno, et al. "Open labels: online feedback for a public resource of manually labeled brain images." 16th Annual Meeting for the Organization of Human Brain Mapping. 2010.

@inproceedings{klein2010open,
  title={Open labels: online feedback for a public resource of manually labeled brain images},
  author={Klein, Arno and Dal Canton, Tito and Ghosh, Satrajit S and Landman, Bennett and Lee, Joel and Worth, Andrew},
  booktitle={16th Annual Meeting for the Organization of Human Brain Mapping},
  year={2010}
}

## brain 
Not much to this one, just the volume of the brainmask

Tustison, Nicholas J., et al. "Large-scale evaluation of ANTs and FreeSurfer cortical thickness measurements." Neuroimage 99 (2014): 166-179.

@article{tustison2014large,
  title={Large-scale evaluation of ANTs and FreeSurfer cortical thickness measurements},
  author={Tustison, Nicholas J and Cook, Philip A and Klein, Arno and Song, Gang and Das, Sandhitsu R and Duda, Jeffrey T and Kandel, Benjamin M and van Strien, Niels and Stone, James R and Gee, James C and others},
  journal={Neuroimage},
  volume={99},
  pages={166--179},
  year={2014},
  publisher={Elsevier}
}


## antsct
Includes 6 labels
1. CSF
2. Cortex
3. White matter
4. Deep Gray
5. Brainstem
6. Cerebellum

A few notes
* The labels for deep gray and brainstem are really just different versions of "not-cortex" and should not be used to any analyses
* The values for cortex have been refined using the cortical thickness maps that the pipeline produces. Any voxel with zero thickness is excluded to obtain a more accurate cortical segmentation. 
* Volumes are reported for all regions and thickness is reported for the cortex label

Tustison, Nicholas J., et al. "Large-scale evaluation of ANTs and FreeSurfer cortical thickness measurements." Neuroimage 99 (2014): 166-179.

@article{tustison2014large,
  title={Large-scale evaluation of ANTs and FreeSurfer cortical thickness measurements},
  author={Tustison, Nicholas J and Cook, Philip A and Klein, Arno and Song, Gang and Das, Sandhitsu R and Duda, Jeffrey T and Kandel, Benjamin M and van Strien, Niels and Stone, James R and Gee, James C and others},
  journal={Neuroimage},
  volume={99},
  pages={166--179},
  year={2014},
  publisher={Elsevier}
}

## midevel
Need clarification on where these labels came from. I believe this is a hybrid of multiple protocols, but I don't know the official origin

## jhuLabels


## jhuTracts


## glasser360

Glasser, Matthew F., et al. "A multi-modal parcellation of human cerebral cortex." Nature 536.7615 (2016): 171.

@article{Glasser_2016,
	doi = {10.1038/nature18933},
	url = {https://doi.org/10.1038%2Fnature18933},
	year = 2016,
	month = {jul},
	publisher = {Springer Nature},
	volume = {536},
	number = {7615},
	pages = {171--178},
	author = {Matthew F. Glasser and Timothy S. Coalson and Emma C. Robinson and Carl D. Hacker and John Harwell and Essa Yacoub and Kamil Ugurbil and Jesper Andersson and Christian F. Beckmann and Mark Jenkinson and Stephen M. Smith and David C. Van Essen},
	title = {A multi-modal parcellation of human cerebral cortex},
	journal = {Nature}
}

## schaefer100


## schaefer200


## schaefer400






