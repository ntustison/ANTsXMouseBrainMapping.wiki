[3rd Get Your Brain Together Hackathon - OME-Zarr Coordinate Transforms](https://insightsoftwareconsortium.github.io/GetYourBrainTogether/HCK03_2024_UNC_Hybrid/)

* Topical focus:  other possible transform considerations
    * Symmetric Normalization (SyN) transforms
    * Velocity Field transforms
    * [The ANTsX Ecosystem for Mapping the Mouse Brain](https://www.biorxiv.org/content/10.1101/2024.05.01.592056v1)

* ANTsX overview and tutorial (X minutes)

    * [Introductory slides](https://figshare.com/ndownloader/files/40673450)
    * ANTsX Ecosystem
        * [ANTs](https://github.com/ANTsX/ANTs)
        * [ANTsPy](https://github.com/ANTsX/ANTsPy) and [ANTsR](https://github.com/ANTsX/ANTsR)
        * [ANTsPyNet](https://github.com/ANTsX/ANTsPyNet) and [ANTsRNet](https://github.com/ANTsX/ANTsRNet)
    * [Tutorial](https://gist.github.com/ntustison/12a656a5fc2f6f9c4494c88dc09c5621) (with a focus on transform-based examples).
        * Image-based registration
        * [Pairwise weighted landmark-based registration](https://gist.github.com/ntustison/12a656a5fc2f6f9c4494c88dc09c5621#landmark-registration)
            * Linear:  'rigid', 'similarity', "affine', 
            * Deformable:  'bspline', 'tps', 'diffeo', 'syn', or 'time-varying (tv)'
                * 'syn' return dictionary provides transforms to "middle" space
                * 'tv' return dictionary provides velocity field with access to, e.g., ``ants.integrate_velocity_field(...)``
        * [Longitudinal weighted landmark-based registration](https://gist.github.com/ntustison/12a656a5fc2f6f9c4494c88dc09c5621#velocity-flows-across-point-sets)
        * Potential SimpleITK port
            * [itkBSplineScatteredDataPointSetToImageFilter](https://itk.org/Doxygen/html/classitk_1_1BSplineScatteredDataPointSetToImageFilter.html)
            * [itkTimeVaryingVelocityFieldIntegrationImageFilter](https://itk.org/Doxygen/html/classitk_1_1TimeVaryingVelocityFieldIntegrationImageFilter.html)
            * [itkInvertDisplacementImageFilter](https://itk.org/Doxygen/html/classitk_1_1InvertDisplacementFieldImageFilter.html)
            * [itkComposeDisplacementFieldsImageFilter](https://itk.org/Doxygen/html/classitk_1_1ComposeDisplacementFieldsImageFilter.html)
 
* ANTsPyNet for mouse brain parcellation (X minutes)
    * [Data augmentation](https://gist.github.com/ntustison/12a656a5fc2f6f9c4494c88dc09c5621#data-augmentation)
    * [ANTsXNet training](https://github.com/ntustison/ANTsXNetTraining)
    * [Paper](https://github.com/ntustison/ANTsXMouseBrainMapping/tree/main?tab=readme-ov-file#two--and-single-shot-learning-for-mouse-brain-cortical-thickness-measurements)
    * [Tutorial examples](https://gist.github.com/ntustison/12a656a5fc2f6f9c4494c88dc09c5621#mouse-applications)

* Velocity field-based transforms for longitudinal mappings (X minutes)
    * [Simple Tutorial Example](https://gist.github.com/ntustison/12a656a5fc2f6f9c4494c88dc09c5621#file-b_3_ants_velocity_flows-md)
    * [DevCCF Velocity Flow Model](https://github.com/ntustison/ANTsXMouseBrainMapping?tab=readme-ov-file#the-devccf-velocity-flow-transformation-model)
