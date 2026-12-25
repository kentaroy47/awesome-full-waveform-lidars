# Awesome Full-Waveform LiDARs [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

A curated list of computer vision, computational imaging, and 3D perception research on **Full-Waveform LiDAR (FWL)**, **Transient Imaging**, **Single-Photon (SPAD) LiDAR**, and **Non-Line-of-Sight (NLOS) Sensing** — including papers, datasets, simulators, and open-source tools.

Unlike conventional discrete-return LiDARs that compress each laser shot into one or a few range peaks, full-waveform and time-resolved (transient) LiDARs record the complete temporal intensity profile (or photon-arrival histogram). This extra temporal dimension unlocks robust perception through glass, mirrors, fog, and foliage, enables neural rendering of light transport, and supports seeing around corners.

> Contributions are very welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) to add papers, datasets, codebases, or simulators.

## Contents

- [Full-Waveform LiDAR Perception, Learned DSP & Robustness](#full-waveform-lidar-perception-learned-dsp--robustness)
- [Transient Neural Rendering, NeRF & 3D Gaussian Splatting](#transient-neural-rendering-nerf--3d-gaussian-splatting)
- [Single-Photon LiDAR (SPAD) & dToF Histogram 3D Imaging](#single-photon-lidar-spad--dtof-histogram-3d-imaging)
- [Non-Line-of-Sight (NLOS) & Multi-Path Transient Imaging](#non-line-of-sight-nlos--multi-path-transient-imaging)
- [Scattering Media, Adverse Weather & Time-Gated Imaging](#scattering-media-adverse-weather--time-gated-imaging)
- [Datasets & Benchmarks](#datasets--benchmarks)
- [Simulators, Differentiable Renderers & Open-Source Tools](#simulators-differentiable-renderers--open-source-tools)
- [Surveys & Reviews](#surveys--reviews)
- [Active Research Groups](#active-research-groups)

---

## Full-Waveform LiDAR Perception, Learned DSP & Robustness

*Raw temporal waveforms for 3D scene understanding, multi-path ghost removal, real-time transformers, learned signal processing, semantic segmentation, and physical-layer security.*

- **Towards Real-Time Full-Waveform LiDAR Transformers via Intensity-Guided Token Reduction and Physics-Aware Augmentation** *(NeurIPS 2026)*  
  Kotaro Oishi\*, Kazuma Ikeda\*, Ryosei Hara, Ryo Yoshida, Mariko Isogawa, Kentaro Yoshioka  
  [[arXiv]](https://arxiv.org/abs/2611.07613) [[Code]](https://github.com/Keio-CSG/FWL-ToPM) [[Project]](https://keio-csg.github.io/FWL-ToPM/)  
  Introduces `FWL-ToPM` (intensity-guided token pruning and merging) and `FWLAug` (physics-aware waveform augmentation) to run full-waveform LiDAR transformers in real time while improving accuracy and OOD generalization.

- **Ghost-FWL: A Large-Scale Full-Waveform LiDAR Dataset for Ghost Detection and Removal** *(CVPR 2026)*  
  Kazuma Ikeda, Ryosei Hara, Rokuto Nagata, Ozora Sako, Zihao Ding, Takahiro Kado, Ibuki Fujioka, Taro Beppu, Mariko Isogawa, Kentaro Yoshioka  
  [[arXiv]](https://arxiv.org/abs/2603.28224) [[Code]](https://github.com/Keio-CSG/Ghost-FWL) [[Project]](https://keio-csg.github.io/Ghost-FWL/)  
  Presents the first large-scale mobile full-waveform LiDAR dataset (24K frames, 7.5B peak-level annotations) and `FWL-MAE` self-supervised pretraining to remove multi-path ghost points from glass and mirrors for SLAM and 3D detection.

- **Neural Reconstruction of LiDAR Point Clouds under Jamming Attacks via Full-Waveform Representation and Simultaneous Laser Sensing (PULSAR-Net)** *(arXiv 2026)*  
  Ryo Yoshida, Takami Sato, Wenlun Zhang, Yuki Hayakawa, Shota Nagai, Takahiro Kado, Taro Beppu, Ibuki Fujioka, Yunshan Zhong, Kentaro Yoshioka  
  [[arXiv]](https://arxiv.org/abs/2604.00371) [[Code]](https://github.com/Keio-CSG/PULSAR-Net) [[Project]](https://keio-csg.github.io/PULSAR_Net_project_page/)  
  Recovers authentic 3D point clouds under high-frequency laser jamming by exploiting intermediate full-waveform representations and simultaneous multi-laser patterns with an axial spatial-temporal attention U-Net.

- **MirrorDrift: Actuated Mirror-Based Attacks on LiDAR SLAM** *(IROS 2026)*  
  Rokuto Nagata, Kenji Koide, Kazuma Ikeda, Ozora Sako, Shion Horie, Kentaro Yoshioka  
  [[arXiv]](https://arxiv.org/abs/2603.11364)  
  Demonstrates injection-free physical attacks on LiDAR SLAM using an actuated planar mirror to synthesize multi-path ghost reflections that induce systematic localization drift.

- **Lidar Waveforms are Worth 40x128x33 Words** *(ICCV 2025)*  
  Dominik Scheuble, Hanno Holzhüter, Steven Peters, Mario Bijelic, Felix Heide  
  [[Paper]](https://openaccess.thecvf.com/content/ICCV2025/papers/Scheuble_Lidar_Waveforms_are_Worth_40x128x33_Words_ICCV_2025_paper.pdf) [[Code]](https://github.com/princeton-computational-imaging/NeuralLidarDSP) [[Project]](https://light.princeton.edu/publication/lidar-transformers/)  
  Replaces per-beam peak finding with a transformer-based Neural DSP that jointly attends across neighboring raw automotive LiDAR waveforms, substantially improving multi-echo reconstruction in fog and low-SNR regimes.

- **FWNet: Semantic Segmentation for Full-Waveform LiDAR Data Using Deep Learning** *(Sensors 2020)*  
  Takayuki Shinohara, Haoyi Xiu, Masashi Matsuoka  
  [[Paper]](https://doi.org/10.3390/s20123568)  
  Applies a PointNet-style neural architecture directly to raw airborne full-waveform signals paired with 3D coordinates for semantic segmentation without manual waveform decomposition.

- **Full-Waveform Airborne LiDAR Data Classification Using Convolutional Neural Networks** *(IEEE TGRS 2019)*  
  Stefano Zorzi, Eleonora Maset, Andrea Fusiello, Fabio Crosilla  
  [[Paper]](https://doi.org/10.1109/TGRS.2019.2919472)  
  Combines 1D waveform feature extraction with fully convolutional networks for dense classification of airborne full-waveform LiDAR scans.

---

## Transient Neural Rendering, NeRF & 3D Gaussian Splatting

*Coupling time-resolved light transport, SPAD photon histograms, and multi-return LiDAR physics with neural implicit fields and 3D Gaussian primitives.*

- **Non-Line-of-Sight Imaging via Transient Gaussian Field** *(arXiv 2026)*  
  Ruilin Ye, Feihu Xu, Jian-Wei Pan, et al.  
  [[arXiv]](https://arxiv.org/abs/2612.30769)  
  Introduces compact Transient Gaussian Fields with transient volume rendering to bypass dense voxel grids and enable panoramic NLOS 3D reconstruction.

- **Non-Line-of-Sight Imaging with Arbitrary Relay Surface Geometries via 3D Gaussian Transient Rendering** *(SIGGRAPH 2026)*  
  Yi Wang, Ziyu Zhan, Yuran Wang, Hao Wang, Qiang Liu, Zuoqiang Shi, Lingyun Qiu, Xing Fu  
  [[arXiv]](https://arxiv.org/abs/2606.21270)  
  Models hidden scenes as 3D Gaussian primitives with differentiable transient rendering to relax planar-wall and dense-sampling assumptions in NLOS reconstruction.

- **PhotonSplat: 3D Scene Reconstruction and Colorization from SPAD Sensors** *(ICCP 2025)*  
  Sai Sri Teja Kuppa, Vinayak Gupta, Kaushik Mitra, et al.  
  [[arXiv]](https://arxiv.org/abs/2506.21680) [[Code]](https://github.com/Vinayak-VG/PhotonSplat)  
  Adapts 3D Gaussian Splatting to high-speed SPAD binary photon frames to reconstruct sharp 3D geometry and color under rapid camera motion.

- **LiDAR-RT: Gaussian-Based Ray Tracing for Dynamic LiDAR Re-Simulation** *(CVPR 2025)*  
  Chenxu Zhou, Lvchang Fu, Sida Peng, Yunzhi Yan, Zhanhua Zhang, Yong Chen, Jiazhi Xia, Xiaowei Zhou  
  [[arXiv]](https://arxiv.org/abs/2412.15199) [[Code]](https://github.com/zju3dv/LiDAR-RT) [[Project]](https://zju3dv.github.io/lidar-rt)  
  Integrates Gaussian primitives with BVH-accelerated ray tracing to physically simulate dynamic automotive LiDAR sensors, intensities, and ray drop in real time.

- **Transientangelo: Few-Viewpoint Surface Reconstruction Using Single-Photon Lidar** *(WACV 2025)*  
  Weihan Luo, Anagh Malik, David B. Lindell  
  [[arXiv]](https://arxiv.org/abs/2408.12191) [[Code]](https://github.com/weihan1/transientangelo)  
  Combines multi-resolution hash grids and neural signed distance functions (SDFs) with single-photon transient measurements for accurate surface reconstruction from sparse viewpoints.

- **Flying with Photons: Rendering Novel Views of Propagating Light** *(ECCV 2024, Oral)*  
  Anagh Malik, Noah Juravsky, Ryan Po, Gordon Wetzstein, Kiriakos N. Kutulakos, David B. Lindell  
  [[arXiv]](https://arxiv.org/abs/2404.06493) [[Code]](https://github.com/anaghmalik/FlyingWithPhotons)  
  Synthesizes novel-viewpoint transient videos of propagating light pulses at picosecond resolution from multi-view single-photon captures, accounting for relativistic light-travel effects.

- **PlatoNeRF: 3D Reconstruction in Plato's Cave via Single-View Two-Bounce Lidar** *(CVPR 2024, Oral, Best Paper Finalist)*  
  Tzofi Klinghoffer, Xiaoyu Xiang, Siddharth Somasundaram, Yuchen Fan, Christian Richardt, Ramesh Raskar, Rakesh Ranjan  
  [[arXiv]](https://arxiv.org/abs/2312.14239) [[Project]](https://platonerf.github.io)  
  Reconstructs full 3D scene geometry — including occluded regions — from a single viewpoint by modeling two-bounce transient LiDAR shadows inside a neural radiance field.

- **Transient Neural Radiance Fields for Lidar View Synthesis and 3D Reconstruction** *(NeurIPS 2023, Spotlight)*  
  Anagh Malik, Parsa Mirdehghan, Sotiris Nousias, Kiriakos N. Kutulakos, David B. Lindell  
  [[arXiv]](https://arxiv.org/abs/2307.08936) [[Code]](https://github.com/anaghmalik/TransientNeRF)  
  Formulates time-resolved volume rendering directly over raw SPAD photon-count histograms for few-view 3D geometry recovery and transient LiDAR view synthesis.

- **Neural LiDAR Fields for Novel View Synthesis (NFL)** *(ICCV 2023)*  
  Shengyu Huang, Zan Gojcic, Zian Wang, Francis Williams, Yoni Kasten, Sanja Fidler, Konrad Schindler, Or Litany  
  [[arXiv]](https://arxiv.org/abs/2305.01643) [[Project]](https://research.nvidia.com/labs/toronto-ai/nfl/)  
  Models real-world LiDAR physics — including beam divergence, secondary returns, and ray drop — within a neural field for physically faithful novel-view LiDAR synthesis.

- **NLOS-NeuS: Non-Line-of-Sight Neural Implicit Surface** *(ICCV 2023)*  
  Yuki Fujimura, Takahiro Kushida, Takuya Funatomi, Yasuhiro Mukaigawa  
  [[arXiv]](https://arxiv.org/abs/2303.12280) [[Code]](https://github.com/yfujimura/nlos-neus)  
  Reconstructs continuous hidden 3D surfaces from transient NLOS measurements by optimizing a neural SDF with first-returning-photon geometric constraints.

- **Non-Line-of-Sight Imaging via Neural Transient Fields (NeTF)** *(CVPR 2021)*  
  Siyuan Shen, Zi Wang, Ping Liu, Zhengqing Pan, Ruiqian Li, Tian Gao, Shiying Li, Jingyi Yu  
  [[arXiv]](https://arxiv.org/abs/2101.00373) [[Code]](https://github.com/zeromakerplus/NeTF_public)  
  Pioneers neural implicit fields for transient light transport, recovering both 3D density and surface normals of hidden objects from spherical transient integrals.

---

## Single-Photon LiDAR (SPAD) & dToF Histogram 3D Imaging

*Photon-efficient depth estimation, compressive and equi-depth histogram representations, high-flux pile-up mitigation, and mobile/diffuse dToF fusion.*

- **SP-TransientBench: A Real-Captured Single Photon Perception Benchmark** *(ECCV 2026)*  
  Hongzhou Dong, Zili Zhang, Ziting Wen, et al.  
  [[arXiv]](https://arxiv.org/abs/2606.18952) [[Project]](https://shuinb.github.io/SP-TransientBench/) [[Dataset]](https://huggingface.co/datasets/shuinb/SP-TransientBench)  
  Provides a real-captured multi-task SPAD transient benchmark with full per-pixel time-of-flight histograms, calibrated poses, and 3D semantic annotations.

- **Dense Metric Depth Completion from Sparse Direct Time-of-Flight Sensors (dToF-DMDC)** *(CVPR 2026)*  
  Hakyeong Kim, Ruicheng Wang, Chengtang Yao, Jiaolong Yang, Min H. Kim  
  [[arXiv]](https://arxiv.org/abs/2608.04737) [[Code]](https://github.com/KAIST-VCLAB/dToF-DMDC)  
  Fuses RGB imagery with sparse, noisy dToF measurements using a dual-branch Vision Transformer with masked joint attention for zero-shot cross-sensor metric depth completion.

- **High-Flux Count-Free Single-Photon 3D Cameras** *(ICCP 2026)*  
  Kaustubh Sadekar, Vivek K. Goyal, David Maier, Atul Ingle  
  [[arXiv]](https://arxiv.org/abs/2608.18306) [[Project]](https://kaustubh-sadekar.github.io/High-Flux-Count-Free-Single-Photon-3D-Cameras/)  
  Co-designs count-free hardware sensing and statistical recovery to estimate accurate depth under severe high-flux ambient distortion without storing full photon histograms.

- **DEPTHOR: Depth Enhancement from a Practical Light-Weight dToF Sensor and RGB Image** *(ICCV 2025)*  
  Jijun Xiang, Longliang Liu, Xuan Zhu, Xianqi Wang, Min Lin, Xin Yang  
  [[arXiv]](https://arxiv.org/abs/2504.01596) [[Code]](https://github.com/ShadowBbBb/Depthor)  
  Enhances sparse, low-resolution mobile dToF measurements with RGB guidance to handle noisy indoor and outdoor ambient conditions.

- **Blurred LiDAR for Sharper 3D: Robust Handheld 3D Scanning with Diffuse LiDAR and RGB** *(CVPR 2025, Highlight)*  
  Nikhil Behari, Aaron Young, Siddharth Somasundaram, Tzofi Klinghoffer, Akshat Dave, Ramesh Raskar  
  [[arXiv]](https://arxiv.org/abs/2411.19474) [[Code]](https://github.com/NikhilBehari/bls3d)  
  Exploits raw temporal histograms from low-cost, wide-FoV diffuse dToF SPADs jointly with RGB frames to reconstruct crisp 3D geometry on textureless and low-light scenes.

- **FoveaSPAD: Exploiting Depth Priors for Adaptive and Efficient Single-Photon 3D Imaging** *(IEEE TCI 2024)*  
  Justin Folden, Atul Ingle, Sanjeev J. Koppal  
  [[arXiv]](https://arxiv.org/abs/2412.02052)  
  Uses spatial-temporal foveation guided by depth priors to adaptively allocate SPAD histogram bins, suppressing ambient noise and reducing bandwidth.

- **Single-Photon 3D Imaging with Equi-Depth Photon Histograms (DeePEDH)** *(ECCV 2024)*  
  Kaustubh Sadekar, David Maier, Atul Ingle  
  [[arXiv]](https://arxiv.org/abs/2408.16150)  
  Replaces fixed equi-width timing bins with online equi-depth histograms that concentrate resolution around signal peaks while slashing in-pixel memory.

- **Learned Compressive Representations for Single-Photon 3D Imaging** *(ICCV 2023)*  
  Felipe Gutierrez-Barragan, Fangzhou Mu, Andrei Ardelean, Atul Ingle, Claudio Bruschini, Edoardo Charbon, Yin Li, Mohit Gupta, Andreas Velten  
  [[arXiv]](https://arxiv.org/abs/2207.11643) [[Code]](https://github.com/felipegb94/learned-compressive-spad-histograms-iccv2023)  
  Jointly optimizes in-pixel linear histogram compression and downstream neural depth estimation end to end, reducing SPAD data rates by up to two orders of magnitude.

- **Count-Free Single-Photon 3D Imaging with Race Logic** *(IEEE TPAMI 2023)*  
  Atul Ingle, David Maier  
  [[Paper]](https://doi.org/10.1109/TPAMI.2023.3302822)  
  Introduces time-domain race logic circuits to estimate single-photon depth directly from photon arrival orders without building explicit histograms.

- **CASPI: Collaborative Photon Processing for Active Single-Photon Imaging** *(Nature Communications 2023)*  
  Jongho Lee, Atul Ingle, Jenu V. Chacko, Kevin W. Eliceiri, Mohit Gupta  
  [[Paper]](https://doi.org/10.1038/s41467-023-38893-9) [[Code]](https://github.com/JonghoLee0/CASPI)  
  Aggregates spatiotemporal photon statistics collaboratively across pixels to recover clean 3D depth and fluorescence lifetimes in extreme low-SNR regimes.

- **Compressive Single-Photon 3D Cameras** *(CVPR 2022)*  
  Felipe Gutierrez-Barragan, Atul Ingle, Trevor Seets, Mohit Gupta, Andreas Velten  
  [[Code]](https://github.com/felipegb94/compressive-spad-lidar-cvpr22) [[Project]](https://pages.cs.wisc.edu/~felipe/project-pages/2022-compressive-histograms/)  
  Analyzes compressive coding functions that project high-resolution SPAD transient histograms onto a handful of per-pixel measurements on sensor.

- **Low-Cost SPAD Sensing for Non-Line-Of-Sight Tracking, Material Classification and Depth Imaging** *(ACM TOG / SIGGRAPH 2021)*  
  Clara Callenberg, Zheng Shi, Felix Heide, Matthias B. Hullin  
  [[Paper]](https://doi.org/10.1145/3450626.3459824) [[Code]](https://github.com/ComputationalLightTransport/CheapSPAD)  
  Demonstrates how raw histograms read from commodity smartphone proximity SPADs enable depth imaging, material classification, and NLOS tracking.

- **Disambiguating Monocular Depth Estimation with a Single Transient** *(ECCV 2020)*  
  Mark Nishimura, David B. Lindell, Christopher A. Metzler, Gordon Wetzstein  
  [[Code]](https://github.com/computational-imaging/single_spad_depth) [[Project]](https://www.computationalimaging.org/publications/single_spad/)  
  Uses a single scene-wide transient histogram from a single-pixel SPAD to resolve global scale and shift ambiguities in monocular RGB depth networks.

- **Photon-Efficient 3D Imaging with a Non-Local Neural Network** *(ECCV 2020)*  
  Jiayong Peng, Zhiwei Xiong, Xin Huang, Zheng-Ping Li, Dong Liu, Feihu Xu  
  [[arXiv]](https://arxiv.org/abs/2007.13279) [[Code]](https://github.com/justliang/PENonLocal)  
  Captures long-range spatial-temporal correlations in raw SPAD volumes to reconstruct dense depth down to ~1 signal photon per pixel under strong background light.

- **Real-Time 3D Reconstruction from Single-Photon Lidar Data Using Plug-and-Play Point Cloud Denoisers** *(Nature Communications 2019)*  
  Julián Tachella, Yoann Altmann, Nicolas Mellado, Aongus McCarthy, Rachael Tobin, Gerald S. Buller, Jean-Yves Tourneret, Stephen McLaughlin  
  [[Paper]](https://doi.org/10.1038/s41467-019-12943-7) [[Code]](https://gitlab.com/tachella/real-time-single-photon-lidar)  
  Combines Poisson likelihood modeling with plug-and-play point cloud denoisers for multi-surface, long-range (320 m) single-photon LiDAR reconstruction at video rate.

- **Photon-Flooded Single-Photon 3D Cameras** *(CVPR 2019)*  
  Anant Gupta, Atul Ingle, Andreas Velten, Mohit Gupta  
  [[Paper]](https://openaccess.thecvf.com/content_CVPR_2019/html/Gupta_Photon-Flooded_Single-Photon_3D_Cameras_CVPR_2019_paper.html)  
  Derives the optimal operating photon flux for SPAD LiDARs under intense sunlight, balancing dead-time pile-up distortion against signal-to-background ratio.

- **Single-Photon 3D Imaging with Deep Sensor Fusion** *(ACM TOG / SIGGRAPH 2018)*  
  David B. Lindell, Matthew O'Toole, Gordon Wetzstein  
  [[Project]](https://www.computationalimaging.org/publications/single-photon-3d-imaging-with-deep-sensor-fusion/)  
  Fuses raw 3D SPAD photon-count volumes with conventional intensity images via deep CNNs for high-resolution depth recovery under severe ambient noise.

- **Reconstructing Transient Images from Single-Photon Sensors** *(CVPR 2017)*  
  Matthew O'Toole, Felix Heide, David B. Lindell, Kai Zang, Steven Diamond, Gordon Wetzstein  
  [[Paper]](https://openaccess.thecvf.com/content_cvpr_2017/html/OToole_Reconstructing_Transient_Images_CVPR_2017_paper.html)  
  Establishes an active SPAD scanning system and Poisson-aware convex deconvolution solver to reconstruct clean picosecond light-in-flight videos.

- **First-Photon Imaging** *(Science 2014)*  
  Ahmed Kirmani, Dheera Venkatraman, Dongeek Shin, Andrea Colaço, Franco N. C. Wong, Jeffrey H. Shapiro, Vivek K. Goyal  
  [[Paper]](https://doi.org/10.1126/science.1246775) [[Code]](https://github.com/dheera/first-photon-imaging)  
  Landmark demonstration that accurate 3D shape and reflectivity can be recovered from just the very first detected photon per pixel by exploiting spatial correlations.

---

## Non-Line-of-Sight (NLOS) & Multi-Path Transient Imaging

*Seeing around corners via time-resolved multi-bounce echoes, wave-based inversion, transformers, and physics-informed neural networks.*

- **Generalizable Non-Line-of-Sight Imaging with Learnable Physical Priors** *(ICCV 2025 / arXiv)*  
  Shida Sun, Yue Li, Yueyi Zhang, Zhiwei Xiong  
  [[arXiv]](https://arxiv.org/abs/2409.14011)  
  Combines Learnable Path Compensation (LPC) and Adaptive Phasor Fields (APF) to generalize deep NLOS reconstruction across different sensor geometries and low-SNR captures.

- **Toward Dynamic Non-Line-of-Sight Imaging with Mamba Enforced Temporal Consistency** *(NeurIPS 2024)*  
  Yue Li, et al.  
  [[Code]](https://github.com/Depth2World/Dynamic_NLOS)  
  Uses spatial-temporal state-space models (Mamba) to enforce temporal consistency across noisy transient sequences for dynamic NLOS video reconstruction.

- **NLOST: Non-Line-of-Sight Imaging With Transformer** *(CVPR 2023)*  
  Yue Li, Jiayong Peng, Juntian Ye, Yueyi Zhang, Feihu Xu, Zhiwei Xiong  
  [[Paper]](https://openaccess.thecvf.com/content/CVPR2023/papers/Li_NLOST_Non-Line-of-Sight_Imaging_With_Transformer_CVPR_2023_paper.pdf) [[Code]](https://github.com/Depth2World/NLOST)  
  Introduces a transformer encoder-decoder over 3D transient volumes to model both local and long-range spatiotemporal correlations in hidden-scene reconstruction.

- **Physics to the Rescue: Deep Non-Line-of-Sight Reconstruction for High-Speed Imaging** *(CVPR 2022)*  
  Fangzhou Mu, Sicheng Mo, Jiayong Peng, Xiaochun Liu, Ji Hyun Nam, Siddeshwar Raghavan, Andreas Velten, Yin Li  
  [[arXiv]](https://arxiv.org/abs/2205.01679) [[Code]](https://github.com/fmu2/nlos3d)  
  Embeds Rayleigh-Sommerfeld wave diffraction and transient volume rendering into a deep network for high-speed (~5 Hz) non-confocal NLOS imaging.

- **Learned Feature Embeddings for Non-Line-of-Sight Imaging and Recognition** *(ACM TOG / SIGGRAPH Asia 2020)*  
  Wenzheng Chen, Fangyin Wei, Kiriakos N. Kutulakos, Szymon Rusinkiewicz, Felix Heide  
  [[Code]](https://github.com/princeton-computational-imaging/NLOSFeatureEmbeddings) [[Project]](https://light.princeton.edu/publication/nlos-learnedfeatures/)  
  Learns unified 3D feature representations directly from transient measurements to support both hidden-scene reconstruction and semantic recognition.

- **Non-Line-of-Sight Surface Reconstruction Using the Directional Light-Cone Transform** *(CVPR 2020)*  
  Sean I. Young, David B. Lindell, Bernd Girod, David Taubman, Gordon Wetzstein  
  [[arXiv]](https://arxiv.org/abs/1911.13293) [[Code]](https://github.com/computational-imaging/nlos-dlct)  
  Extends the Light-Cone Transform to jointly estimate both hidden-object albedo and oriented surface normals via directional vector fields.

- **Non-Line-of-Sight Imaging Using Phasor-Field Virtual Wave Optics** *(Nature 2019)*  
  Xiaochun Liu, Ibón Guillén, Marco La Manna, Ji Hyun Nam, Syed Azer Reza, Toan Huu Le, Adrian Jarabo, Diego Gutierrez, Andreas Velten  
  [[arXiv]](https://arxiv.org/abs/1810.07535)  
  Recasts transient NLOS reconstruction as virtual line-of-sight diffraction imaging using phasor fields, handling complex non-Lambertian and multi-object scenes.

- **Wave-Based Non-Line-of-Sight Imaging Using Fast f-k Migration** *(ACM TOG / SIGGRAPH 2019)*  
  David B. Lindell, Gordon Wetzstein, Matthew O'Toole  
  [[Paper]](https://doi.org/10.1145/3306346.3323021) [[Code]](https://github.com/computational-imaging/nlos-fk)  
  Adapts seismic Stolt *f-k* wave migration to confocal transient captures for fast, memory-efficient reconstruction of both diffuse and specular hidden geometry.

- **A Theory of Fermat Paths for Non-Line-of-Sight Shape Reconstruction** *(CVPR 2019, Best Paper Award)*  
  Shumian Xin, Sotiris Nousias, Kiriakos N. Kutulakos, Aswin C. Sankaranarayanan, Srinivasa G. Narasimhan, Ioannis Gkioulekas  
  [[Paper]](https://openaccess.thecvf.com/content_CVPR_2019/html/Xin_A_Theory_of_Fermat_Paths_for_Non-Line-Of-Sight_Shape_Reconstruction_CVPR_2019_paper.html)  
  Proves that locally shortest/longest (Fermat) light paths correspond to specular discontinuities in transient measurements, enabling high-precision surface and normal recovery.

- **Confocal Non-Line-of-Sight Imaging Based on the Light-Cone Transform** *(Nature 2018)*  
  Matthew O'Toole, David B. Lindell, Gordon Wetzstein  
  [[Paper]](https://doi.org/10.1038/nature25489)  
  Introduces confocal SPAD scanning and the closed-form Light-Cone Transform (LCT), accelerating 3D NLOS reconstruction by orders of magnitude.

- **Recovering Three-Dimensional Shape Around a Corner Using Ultrafast Time-of-Flight Imaging** *(Nature Communications 2012)*  
  Andreas Velten, Thomas Willwacher, Otkrist Gupta, Ashok Veeraraghavan, Moungi G. Bawendi, Ramesh Raskar  
  [[Paper]](https://doi.org/10.1038/ncomms1747)  
  Seminal demonstration of 3D around-the-corner reconstruction using picosecond streak-camera transient captures and filtered backprojection.

---

## Scattering Media, Adverse Weather & Time-Gated Imaging

*Seeing through fog, smoke, diffusers, and adverse weather via time-resolved scattering models and range-gated active sensors.*

- **Three-Dimensional Imaging Through Scattering Media Based on Confocal Diffuse Tomography** *(Nature Communications 2020)*  
  David B. Lindell, Gordon Wetzstein  
  [[Paper]](https://doi.org/10.1038/s41467-020-18346-3) [[Code]](https://github.com/computational-imaging/confocal-diffuse-tomography)  
  Recovers 3D shape of macroscopic objects hidden behind thick scattering diffusers (~6 transport mean free paths) using confocal SPAD transients and diffusion-based inversion.

- **Seeing Through Fog Without Seeing Fog: Deep Multimodal Sensor Fusion in Unseen Adverse Weather** *(CVPR 2020)*  
  Mario Bijelic, Tobias Gruber, Fahim Mannan, Florian Kraus, Werner Ritter, Klaus Dietmayer, Felix Heide  
  [[arXiv]](https://arxiv.org/abs/1902.08913) [[Code]](https://github.com/princeton-computational-imaging/SeeingThroughFog)  
  Introduces an entropy-steered multimodal fusion network and real adverse-weather driving dataset combining gated active imaging, multi-echo LiDAR, radar, and thermal cameras.

- **Gated2Depth: Real-Time Dense Lidar From Gated Images** *(ICCV 2019, Oral)*  
  Tobias Gruber, Frank Julca-Aguilar, Mario Bijelic, Felix Heide  
  [[arXiv]](https://arxiv.org/abs/1902.04997) [[Code]](https://github.com/gruberto/Gated2Depth)  
  Estimates dense, long-range, adverse-weather-resistant depth maps in real time from three temporally gated active illumination slices.

*(See also [Lidar Waveforms are Worth 40x128x33 Words](#full-waveform-lidar-perception-learned-dsp--robustness) for full-waveform Neural DSP evaluation in heavy fog.)*

---

## Datasets & Benchmarks

- **Ghost-FWL** *(Keio-CSG, CVPR 2026)* — [[Project]](https://keio-csg.github.io/Ghost-FWL/) [[Code]](https://github.com/Keio-CSG/Ghost-FWL)  
  Large-scale annotated mobile full-waveform LiDAR dataset (24K frames across 10 indoor/outdoor scenes, 7.5B peak-level annotations) for multi-path ghost detection and removal.

- **SP-TransientBench (STB)** *(ECCV 2026)* — [[Project]](https://shuinb.github.io/SP-TransientBench/) [[HuggingFace]](https://huggingface.co/datasets/shuinb/SP-TransientBench)  
  Real-captured multi-task single-photon LiDAR benchmark with full per-pixel ToF histograms, calibrated multi-view poses, depth, and 3D semantic labels.

- **TransientNeRF SPAD Datasets** *(Malik et al., NeurIPS 2023)* — [[Code & Data]](https://github.com/anaghmalik/TransientNeRF)  
  Real and synthetic multi-view SPAD transient histogram captures for neural rendering and few-view 3D reconstruction.

- **Stanford Confocal NLOS & Diffuse Tomography Datasets** *(Stanford Computational Imaging Lab)* — [[nlos-fk]](https://github.com/computational-imaging/nlos-fk) [[nlos-dlct]](https://github.com/computational-imaging/nlos-dlct) [[diffuse-tomography]](https://github.com/computational-imaging/confocal-diffuse-tomography)  
  Standard real-world SPAD confocal transient datasets widely used to benchmark NLOS and scattering-media reconstruction algorithms.

- **Zaragoza NLOS Dataset (Z-NLOS)** *(Universidad de Zaragoza)* — [[Website]](https://graphics.unizar.es/nlos)  
  Synthetic time-resolved NLOS scenes rendered in HDF5 and Blender formats for reproducible benchmarking.

- **Seeing Through Fog (DENSE) Dataset** *(Bijelic et al., CVPR 2020)* — [[Code & Data]](https://github.com/princeton-computational-imaging/SeeingThroughFog)  
  Real adverse-weather automotive dataset featuring multi-echo LiDAR, gated active camera, RGB, radar, and FIR thermal sensors across fog, snow, and rain.

---

## Simulators, Differentiable Renderers & Open-Source Tools

- **mitransient** — [[GitHub]](https://github.com/diegoroyo/mitransient) [[Docs]](https://mitransient.readthedocs.io/) [[arXiv]](https://arxiv.org/abs/2510.25660)  
  Physically-based transient light transport extension for **Mitsuba 3**, supporting differentiable transient rendering, polarization, participating media, and NLOS simulations on CPU/GPU via Dr.JIT.

- **y-tal (TAL — Transient Auxiliary Library)** — [[GitHub]](https://github.com/diegoroyo/tal)  
  Companion Python library for generating, loading, visualizing, and running classical NLOS/transient reconstruction algorithms alongside `mitransient`.

- **Differentiable Transient Rendering** *(Yi et al., SIGGRAPH Asia 2021)* — [[GitHub]](https://github.com/KAIST-VCLAB/dtransient-rendering) [[arXiv]](https://arxiv.org/abs/2206.06193)  
  Differentiable transient path tracer computing gradients of time-resolved light transport with respect to scene geometry and reflectance parameters.

- **HELIOS++** *(3DGeo Heidelberg)* — [[GitHub]](https://github.com/3dgeo-heidelberg/helios)  
  Open-source C++/Python (`pyhelios`) laser scanning simulator featuring a dedicated full-waveform (FWF) mode with beam divergence and multi-return ray tracing.

- **waveformlidar** — [[GitHub]](https://github.com/tankwin08/waveformlidar)  
  R package for full-waveform LiDAR processing: Gaussian/Weibull decomposition, Gold and Richardson-Lucy deconvolution, and Hyper Point Cloud conversion.

- **PDAL (Point Data Abstraction Library)** — [[GitHub]](https://github.com/PDAL/PDAL)  
  C++/Python point cloud processing pipeline supporting LAS 1.3/1.4 Wave Packet Descriptors and waveform-carrying point formats.

- **laspy** — [[GitHub]](https://github.com/laspy/laspy)  
  Python library for reading, inspecting, and writing LAS/LAZ LiDAR files including waveform packet records.

---

## Surveys & Reviews

- **Non-Line-of-Sight Imaging** *(Nature Reviews Physics, 2020)*  
  Daniele Faccio, Andreas Velten, Gordon Wetzstein — [[arXiv]](https://arxiv.org/abs/2005.08026)  
  Comprehensive review of physical principles, single-photon hardware, and inverse algorithms for transient NLOS imaging.

- **Advances in Single-Photon Lidar for Autonomous Vehicles: Working Principles, Challenges, and Recent Advances** *(IEEE Signal Processing Magazine, 2020)*  
  Joshua Rapp, Julián Tachella, Yoann Altmann, Stephen McLaughlin, Vivek K. Goyal — [[Paper]](https://doi.org/10.1109/MSP.2020.2983772)  
  Signal-processing perspective on SPAD LiDAR physics, Poisson photon statistics, dead-time effects, and robust 3D reconstruction algorithms.

- **Recent Advances in Transient Imaging: A Computer Graphics and Vision Perspective** *(Visual Informatics, 2017)*  
  Adrián Jarabo, Belén Masiá, Julio Marco, Diego Gutiérrez — [[arXiv]](https://arxiv.org/abs/1611.00939)  
  Broad graphics and vision survey covering transient capture systems, time-resolved rendering, and inverse light-transport analysis.

- **Full-Waveform Topographic Lidar: State-of-the-Art** *(ISPRS Journal of Photogrammetry and Remote Sensing, 2009)*  
  Clément Mallet, Frédéric Bretar — [[Paper]](https://doi.org/10.1016/j.isprsjprs.2008.09.007)  
  Foundational review of full-waveform LiDAR physics, echo modeling, waveform decomposition, and radiometric calibration.

---

## Active Research Groups

- **[Keio Computing and Sensing Group (Yoshioka Lab)](https://keio-csg.github.io/)** & **[Isogawa Lab](https://isogawa.ics.keio.ac.jp/)** *(Keio University / [SecLab](https://seclab.jp/))* — Full-waveform LiDAR datasets, real-time FWL transformers, ghost removal, and LiDAR physical security (`Ghost-FWL`, `FWL-ToPM`, `PULSAR-Net`, `MirrorDrift`).
- **[Stanford Computational Imaging Lab](https://www.computationalimaging.org/)** *(Gordon Wetzstein)* — Single-photon 3D imaging, confocal NLOS, diffuse tomography, and transient light transport.
- **[Toronto Computational Imaging Lab](https://www.cs.toronto.edu/~lindell/)** *(David B. Lindell)* — Transient NeRF, Flying with Photons, Transientangelo, and single-photon vision.
- **[Princeton Computational Imaging Lab](https://light.princeton.edu/)** *(Felix Heide)* — Neural LiDAR DSP for automotive full waveforms, gated imaging, and learned NLOS embeddings.
- **[UW–Madison Wision Lab](https://wisionlab.com/)** *(Mohit Gupta)* — Single-photon cameras, compressive SPAD histograms, photon-flooded LiDAR, and collaborative photon processing.
- **[Graphics and Imaging Lab](https://graphics.unizar.es/)** *(Diego Gutierrez & Adrián Jarabo, Universidad de Zaragoza)* — Transient light transport, `mitransient`, `y-tal`, and Z-NLOS.
- **[CMU Computational Imaging](https://www.cs.cmu.edu/~motoole2/)** *(Matthew O'Toole, Ioannis Gkioulekas, et al.)* — Confocal NLOS, Fermat paths, and active time-of-flight sensing.
- **[MIT Camera Culture Group](https://www.media.mit.edu/groups/camera-culture/overview/)** *(Ramesh Raskar)* — Femto-photography, PlatoNeRF, diffuse/blurred LiDAR, and transient imaging.
- **[Portland State Computational Imaging Lab](https://vision.cs.pdx.edu/)** *(Atul Ingle)* — Equi-depth histograms, race logic, and count-free single-photon 3D cameras.

---

## Citation & License

If you find this repository helpful for your research, please consider starring it or opening a PR with missing works.  
Licensed under the [MIT License](LICENSE).
