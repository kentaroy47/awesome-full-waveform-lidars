# Awesome Full-Waveform LiDARs [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

A curated list of computer vision, computational imaging, and 3D perception research on **Full-Waveform LiDAR (FWL)**, **Transient Imaging**, **Single-Photon (SPAD) LiDAR**, and **Non-Line-of-Sight (NLOS) Sensing** — including papers, datasets, simulators, and open-source tools.

Unlike conventional discrete-return LiDARs that compress each laser shot into one or a few range peaks, full-waveform and time-resolved (transient) LiDARs record the complete temporal intensity profile (or photon-arrival histogram). This extra temporal dimension unlocks robust perception through glass, mirrors, fog, and foliage, enables inverse rendering of propagating light, and supports seeing around corners.

> Contributions are very welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) to add papers, datasets, codebases, or simulators.

## Contents

- [Full-Waveform LiDAR Perception, Learned DSP & Robustness](#full-waveform-lidar-perception-learned-dsp--robustness)
- [Transient Neural Rendering, NeRF & 3D Gaussian Splatting](#transient-neural-rendering-nerf--3d-gaussian-splatting)
- [Single-Photon LiDAR (SPAD), Transient & dToF 3D Imaging](#single-photon-lidar-spad-transient--dtof-3d-imaging)
- [Non-Line-of-Sight (NLOS) & Multi-Path Transient Imaging](#non-line-of-sight-nlos--multi-path-transient-imaging)
- [Scattering Media, Adverse Weather & Time-Gated Imaging](#scattering-media-adverse-weather--time-gated-imaging)
- [Datasets & Benchmarks](#datasets--benchmarks)
- [Simulators, Differentiable Renderers & Open-Source Tools](#simulators-differentiable-renderers--open-source-tools)
- [Surveys & Reviews](#surveys--reviews)
- [Active Research Groups](#active-research-groups)

---

## Full-Waveform LiDAR Perception, Learned DSP & Robustness

*Raw temporal waveforms and transient histograms for 3D scene understanding, multi-path ghost and glare removal, real-time transformers, learned signal processing, semantic segmentation, and waveform-level physical security.*

- **Towards Real-Time Full-Waveform LiDAR Transformers via Intensity-Guided Token Reduction and Physics-Aware Augmentation (FWL-ToPM)** *(NeurIPS 2026)*  
  Kotaro Oishi, Kazuma Ikeda, Ryosei Hara, Ryo Yoshida, Mariko Isogawa, Kentaro Yoshioka  
  [[arXiv]](https://arxiv.org/abs/2611.07613) [[Code]](https://github.com/Keio-CSG/FWL-ToPM) [[Dataset]](https://huggingface.co/datasets/keio-csg/FWL-ToPM-OOD) [[Project]](https://keio-csg.github.io/FWL-ToPM/)  
  Introduces `FWL-ToPM` (intensity-guided token pruning and merging) and `FWLAug` (physics-aware waveform augmentation) to run full-waveform LiDAR transformers in real time while improving accuracy and OOD generalization.

- **Neural Reconstruction of LiDAR Point Clouds under Jamming Attacks via Full-Waveform Representation and Simultaneous Laser Sensing (PULSAR-Net)** *(NeurIPS 2026)*  
  Ryo Yoshida, Takami Sato, Wenlun Zhang, Yuki Hayakawa, Shota Nagai, Takahiro Kado, Taro Beppu, Ibuki Fujioka, Yunshan Zhong, Kentaro Yoshioka  
  [[arXiv]](https://arxiv.org/abs/2604.00371) [[Code]](https://github.com/Keio-CSG/PULSAR-Net) [[Project]](https://keio-csg.github.io/PULSAR_Net_project_page/)  
  Recovers authentic 3D point clouds under high-frequency laser jamming by exploiting intermediate full-waveform representations and simultaneous multi-laser patterns with an axial spatial-temporal attention U-Net.

- **Learning to Suppress SPAD-based LiDAR Flare (PILF)** *(ECCV 2026)*  
  Xuanya Zhu, Linghao Shen  
  [[Paper]](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/4302.pdf) [[arXiv]](https://arxiv.org/abs/2607.03247)  
  Reformulates SPAD LiDAR flare suppression as semantic segmentation (`PILF`), treating first/second echoes and ambient illumination as distinct physical modalities to remove retroreflector pile-up flare on a real-world SPAD flare dataset.

- **Ghost-FWL: A Large-Scale Full-Waveform LiDAR Dataset for Ghost Detection and Removal** *(CVPR 2026)*  
  Kazuma Ikeda, Ryosei Hara, Rokuto Nagata, Ozora Sako, Zihao Ding, Takahiro Kado, Ibuki Fujioka, Taro Beppu, Mariko Isogawa, Kentaro Yoshioka  
  [[arXiv]](https://arxiv.org/abs/2603.28224) [[Code]](https://github.com/Keio-CSG/Ghost-FWL) [[Dataset]](https://huggingface.co/datasets/ryhara/Ghost-FWL) [[Project]](https://keio-csg.github.io/Ghost-FWL/)  
  Presents the first large-scale mobile full-waveform LiDAR dataset (24K frames, 7.5B peak-level annotations) and `FWL-MAE` self-supervised pretraining to remove multi-path ghost points from glass and mirrors for SLAM and 3D detection.

- **Ghosts in the Point Clouds: De-glaring LiDAR in the Transient Domain** *(CVPR 2026)*  
  Avery Gump, Connor Henley, Sungjin Cheong, Akarsh Prabhakara, Mohit Gupta  
  [[arXiv]](https://arxiv.org/abs/2605.24753)  
  Models internal optical multipath glare via a Transient Glare Spread Function directly over raw SPAD transient histogram cubes to remove retroreflector glare and ghost points.

- **A Secure dToF LiDAR SoC with Dual-Domain Fingerprinting and Event-Driven AFE Circuit Achieving Sensor-Level Attack Resilience** *(arXiv 2026)*  
  Risa Nonaka, Ryoya Matsuno, Shota Nagai, Satomi Miyagi, Yuki Hayakawa, Ryo Suzuki, Kazuma Ikeda, Ozora Sako, Rokuto Nagata, Ryo Yoshida, Shimpei Ando, Wenlun Zhang, Kentaro Yoshioka  
  [[arXiv]](https://arxiv.org/abs/2610.03562)  
  Co-designs a 1 GHz event-driven analog front end capturing local waveform amplitude and pulse-interval signatures on chip to reject spoofing and jamming attacks at the sensor level.

- **Lidar Waveforms are Worth 40x128x33 Words** *(ICCV 2025)*  
  Dominik Scheuble, Hanno Holzhüter, Steven Peters, Mario Bijelic, Felix Heide  
  [[Paper]](https://openaccess.thecvf.com/content/ICCV2025/papers/Scheuble_Lidar_Waveforms_are_Worth_40x128x33_Words_ICCV_2025_paper.pdf) [[Code]](https://github.com/princeton-computational-imaging/NeuralLidarDSP) [[Project]](https://light.princeton.edu/publication/lidar-transformers/)  
  Replaces per-beam peak finding with a transformer-based Neural DSP that jointly attends across neighboring raw automotive LiDAR waveforms, substantially improving multi-echo reconstruction in fog and low-SNR regimes.

- **Robust 3D Object Detection Using Probabilistic Point Clouds from Single-Photon LiDARs** *(ICCV 2025)*  
  Bhavya Goyal, Felipe Gutierrez-Barragan, Wei Lin, Andreas Velten, Yin Li, Mohit Gupta  
  [[arXiv]](https://arxiv.org/abs/2508.00169) [[Code]](https://github.com/bhavyagoyal/ppc) [[Project]](https://bhavyagoyal.github.io/ppc/)  
  Introduces Probabilistic Point Clouds derived from raw single-photon LiDAR histograms and uncertainty-aware sampling/filtering modules to boost long-range and low-albedo 3D object detection under strong ambient light.

- **Polarization Wavefront Lidar: Learning Large Scene Reconstruction from Polarized Wavefronts** *(CVPR 2024)*  
  Dominik Scheuble, Chenyang Lei, Seung-Hwan Baek, Mario Bijelic, Felix Heide  
  [[Paper]](https://openaccess.thecvf.com/content/CVPR2024/html/Scheuble_Polarization_Wavefront_Lidar_Learning_Large_Scene_Reconstruction_from_Polarized_Wavefronts_CVPR_2024_paper.html) [[arXiv]](https://arxiv.org/abs/2406.03461) [[Code]](https://github.com/princeton-computational-imaging/PolLidar) [[Project]](https://light.princeton.edu/publication/pollidar/)  
  Captures time-resolved polarimetric LiDAR wavefronts over long automotive ranges and learns joint reconstruction of dense depth, surface normals, and material cues.

- **Multi-Echo LiDAR for 3D Object Detection** *(ICCV 2021)*  
  Yunze Man, Xinshuo Weng, Prasanna Kumar Sivakumar, Matthew O'Toole, Kris M. Kitani  
  [[Paper]](https://openaccess.thecvf.com/content/ICCV2021/html/Man_Multi-Echo_LiDAR_for_3D_Object_Detection_ICCV_2021_paper.html)  
  Proposes `MSLiD`, a 3D object detector that fuses multi-echo returns with reflectance and ambient light intensity to better localize occluded and partially transmissive objects.

- **PixSet: An Opportunity for 3D Computer Vision to Go Beyond Point Clouds With a Full-Waveform LiDAR Dataset** *(IEEE ITSC 2021)*  
  Jean-Luc Déziel, Pierre Merriaux, Francis Tremblay, Dave Lessard, Dominique Plourde, Julien Stanguennec, Pierre Goulet, Pierre Olivier  
  [[Paper]](https://doi.org/10.1109/ITSC48978.2021.9565047) [[arXiv]](https://arxiv.org/abs/2102.12010) [[Code]](https://github.com/leddartech/pioneer.das.api)  
  Introduces an open urban autonomous driving dataset pairing full-waveform solid-state flash LiDAR (Leddar Pixell) captures with 3D bounding-box annotations across ~29K frames.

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

*Coupling time-resolved light transport, SPAD photon histograms, and continuous LiDAR beam physics with neural implicit fields, inverse rendering, and 3D Gaussian primitives.*

- **Non-Line-of-Sight Imaging with Arbitrary Relay Surface Geometries via 3D Gaussian Transient Rendering** *(SIGGRAPH 2026)*  
  Yi Wang, Ziyu Zhan, Yuran Wang, Hao Wang, Qiang Liu, Zuoqiang Shi, Lingyun Qiu, Xing Fu  
  [[arXiv]](https://arxiv.org/abs/2606.21270)  
  Models hidden scenes as 3D Gaussian primitives with differentiable transient rendering to relax planar-wall and dense-sampling assumptions in NLOS reconstruction.

- **Non-Line-of-Sight Imaging via Transient Gaussian Field** *(arXiv 2026)*  
  Ruilin Ye, Wenwen Li, Yutao Chen, Zheng-Ping Li, Yi Sun, Yijun Zhou, Zhong-Pei Xiao, Wen-Long Ye, Wei Li, Xin Huang, Yifan Peng, Yunfeng Song, Xin Yuan, Feihu Xu, Jian-Wei Pan  
  [[arXiv]](https://arxiv.org/abs/2612.30769)  
  Introduces compact Transient Gaussian Fields with transient volume rendering to bypass dense voxel grids and enable panoramic NLOS 3D reconstruction.

- **Shoot-Bounce-3D: Single-Shot Occlusion-Aware 3D from Lidar by Decomposing Two-Bounce Light** *(ACM TOG / SIGGRAPH Asia 2025)*  
  Tzofi Klinghoffer, Siddharth Somasundaram, Xiaoyu Xiang, Yuchen Fan, Christian Richardt, Akshat Dave, Ramesh Raskar, Rakesh Ranjan  
  [[arXiv]](https://arxiv.org/abs/2512.06080) [[Code]](https://github.com/facebookresearch/shoot-bounce-3d) [[Project]](https://shoot-bounce-3d.github.io)  
  Decomposes single-shot flash LiDAR transients into direct and two-bounce indirect components to reconstruct occluded 3D geometry behind foreground objects.

- **Transient LASSO: Transient Large-Scale Scene Reconstruction** *(SIGGRAPH Asia 2025)*  
  Dominik Scheuble, Andrea Ramazzina, Hanno Holzhüter, Stefano Gasperini, Steven Peters, Federico Tombari, Mario Bijelic, Felix Heide  
  [[Paper]](https://doi.org/10.1145/3757377.3763911) [[Project]](https://light.princeton.edu/publication/transient-lasso/)  
  Reconstructs large-scale outdoor driving scenes (up to 200 m) directly from raw picosecond transient LiDAR trajectories by jointly modeling back-reflected and high-flux ambient components into geometry, normals, and reflectivity.

- **Neural Inverse Rendering from Propagating Light** *(CVPR 2025, Best Student Paper Award)*  
  Anagh Malik, Benjamin Attal, Andrew Xie, Matthew O'Toole, David B. Lindell  
  [[arXiv]](https://arxiv.org/abs/2506.05347) [[Project]](https://anaghmalik.com/InvProp/)  
  Performs neural inverse rendering directly from multi-view picosecond transient captures, jointly recovering 3D geometry and spatially varying BRDFs under complex interreflections.

- **Transientangelo: Few-Viewpoint Surface Reconstruction Using Single-Photon Lidar** *(WACV 2025)*  
  Weihan Luo, Anagh Malik, David B. Lindell  
  [[arXiv]](https://arxiv.org/abs/2408.12191) [[Code]](https://github.com/weihan1/transientangelo)  
  Combines multi-resolution hash grids and neural signed distance functions (SDFs) with single-photon transient measurements for accurate surface reconstruction from sparse viewpoints.

- **Flying with Photons: Rendering Novel Views of Propagating Light** *(ECCV 2024, Oral)*  
  Anagh Malik, Noah Juravsky, Ryan Po, Gordon Wetzstein, Kiriakos N. Kutulakos, David B. Lindell  
  [[arXiv]](https://arxiv.org/abs/2404.06493) [[Code]](https://github.com/anaghmalik/FlyingWithPhotons)  
  Synthesizes novel-viewpoint transient videos of propagating light pulses at picosecond resolution from multi-view single-photon captures, accounting for relativistic light-travel effects.

- **HOLI-1-to-3: Transient-Enhanced Holistic Image-to-3D Generation** *(IEEE TPAMI 2024)*  
  Siyuan Shen, Suan Xia, Xingyue Peng, Ziyu Wang, Yingsheng Zhu, Shiying Li, Jingyi Yu  
  [[Paper]](https://doi.org/10.1109/TPAMI.2024.3463875)  
  Augments single-image 3D generation with multi-bounce transient measurements to recover geometrically accurate back-facing and occluded object regions.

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
  Models continuous beam-integrated LiDAR physics — including beam divergence, secondary returns, and ray drop — within a neural field, bridging discrete automotive LiDAR and waveform modeling.

- **NLOS-NeuS: Non-Line-of-Sight Neural Implicit Surface** *(ICCV 2023)*  
  Yuki Fujimura, Takahiro Kushida, Takuya Funatomi, Yasuhiro Mukaigawa  
  [[arXiv]](https://arxiv.org/abs/2303.12280) [[Code]](https://github.com/yfujimura/nlos-neus)  
  Reconstructs continuous hidden 3D surfaces from transient NLOS measurements by optimizing a neural SDF with first-returning-photon geometric constraints.

- **Non-Line-of-Sight Imaging via Neural Transient Fields (NeTF)** *(IEEE TPAMI 2021)*  
  Siyuan Shen, Zi Wang, Ping Liu, Zhengqing Pan, Ruiqian Li, Tian Gao, Shiying Li, Jingyi Yu  
  [[Paper]](https://doi.org/10.1109/TPAMI.2021.3076062) [[arXiv]](https://arxiv.org/abs/2101.00373) [[Code]](https://github.com/zeromakerplus/NeTF_public)  
  Pioneers neural implicit fields for transient light transport, recovering both 3D density and surface normals of hidden objects from spherical transient integrals.

- **TöRF: Time-of-Flight Radiance Fields for Dynamic Scene View Synthesis** *(NeurIPS 2021)*  
  Benjamin Attal, Eliot Laidlaw, Aaron Gokaslan, Changil Kim, Christian Richardt, James Tompkin, Matthew O'Toole  
  [[arXiv]](https://arxiv.org/abs/2109.15271) [[Code]](https://github.com/benattal/torf)  
  Replaces depth-only supervision with physically modeled raw time-of-flight phasor measurements inside neural radiance fields for accurate dynamic scene view synthesis and geometry.

- **Non-Line-of-Sight Reconstruction Using Efficient Transient Rendering** *(ACM TOG / SIGGRAPH 2020)*  
  Julian Iseringhausen, Matthias B. Hullin  
  [[Paper]](https://doi.org/10.1145/3368314) [[arXiv]](https://arxiv.org/abs/1809.08044)  
  Solves non-line-of-sight inverse problems via analysis-by-synthesis with an efficient transient renderer handling arbitrary non-confocal geometries and complex occlusions.

---

## Single-Photon LiDAR (SPAD), Transient & dToF 3D Imaging

*Foundational transient photography, photon-efficient SPAD depth estimation, compressive and equi-depth histograms, high-flux pile-up mitigation, and mobile/diffuse dToF fusion.*

- **SP-TransientBench: A Real-Captured Single Photon Perception Benchmark** *(ECCV 2026)*  
  Hongzhou Dong, Zili Zhang, Ziting Wen, Yiheng Qiang, Runrong Deng, Wenle Dong, Ziwen Jiang, Xinyang Li, Rui Lu, Shuoyao Sun, Wenyu Wang, Ziyi Xia, Haitao Zheng, Guodong Shi, Xiaoqiang Ren  
  [[arXiv]](https://arxiv.org/abs/2606.18952) [[Dataset]](https://huggingface.co/datasets/shuinb/SP-TransientBench) [[Project]](https://shuinb.github.io/SP-TransientBench/)  
  Provides a real-captured multi-task SPAD transient benchmark with full per-pixel time-of-flight histograms, calibrated poses, and 3D semantic annotations.

- **Dense Metric Depth Completion from Sparse Direct Time-of-Flight Sensors (dToF-DMDC)** *(CVPR 2026)*  
  Hakyeong Kim, Ruicheng Wang, Chengtang Yao, Jiaolong Yang, Min H. Kim  
  [[arXiv]](https://arxiv.org/abs/2608.04737) [[Code]](https://github.com/KAIST-VCLAB/dToF-DMDC)  
  Fuses RGB imagery with peak-extracted sparse dToF depth measurements (trained with histogram-derived dToF sensor simulation) via a masked joint-attention ViT for zero-shot metric depth completion.

- **High-Flux Count-Free Single-Photon 3D Cameras** *(ICCP 2026, Best Paper Award)*  
  Kaustubh Sadekar, Vivek K. Goyal, David Maier, Atul Ingle  
  [[arXiv]](https://arxiv.org/abs/2608.18306) [[Project]](https://kaustubh-sadekar.github.io/High-Flux-Count-Free-Single-Photon-3D-Cameras/)  
  Co-designs count-free hardware sensing and statistical recovery to estimate accurate depth under severe high-flux ambient distortion without storing full photon histograms.

- **DEPTHOR: Depth Enhancement from a Practical Light-Weight dToF Sensor and RGB Image** *(ICCV 2025)*  
  Jijun Xiang, Longliang Liu, Xuan Zhu, Xianqi Wang, Min Lin, Xin Yang  
  [[arXiv]](https://arxiv.org/abs/2504.01596) [[Code]](https://github.com/ShadowBbBb/Depthor)  
  Enhances peak-extracted sparse, low-resolution mobile dToF depth maps with RGB guidance to handle noisy indoor and outdoor ambient conditions.

- **Blurred LiDAR for Sharper 3D: Robust Handheld 3D Scanning with Diffuse LiDAR and RGB** *(CVPR 2025, Highlight)*  
  Nikhil Behari, Aaron Young, Siddharth Somasundaram, Tzofi Klinghoffer, Akshat Dave, Ramesh Raskar  
  [[arXiv]](https://arxiv.org/abs/2411.19474) [[Code]](https://github.com/NikhilBehari/bls3d)  
  Exploits raw temporal histograms from low-cost, wide-FoV diffuse dToF SPADs jointly with RGB frames to reconstruct crisp 3D geometry on textureless and low-light scenes.

- **Opportunistic Single-Photon Time of Flight** *(CVPR 2025, Oral)*  
  Sotiris Nousias, Mian Wei, Howard Xiao, Maxx Wu, Shahmeer Athar, Kevin J. Wang, Anagh Malik, David A. Barmherzig, David B. Lindell, Kiriakos N. Kutulakos  
  [[Paper]](https://openaccess.thecvf.com/content/CVPR2025/papers/Nousias_Opportunistic_Single-Photon_Time_of_Flight_CVPR_2025_paper.pdf)  
  Recovers transient time-of-flight profiles passively from existing uncoordinated, unsynchronized pulsed ambient illumination sources using high-speed SPAD sensing.

- **FoveaSPAD: Exploiting Depth Priors for Adaptive and Efficient Single-Photon 3D Imaging** *(IEEE TCI 2024)*  
  Justin Folden, Atul Ingle, Sanjeev J. Koppal  
  [[arXiv]](https://arxiv.org/abs/2412.02052)  
  Uses spatial-temporal foveation guided by depth priors to adaptively allocate SPAD histogram bins, suppressing ambient noise and reducing bandwidth.

- **Single-Photon 3D Imaging with Equi-Depth Photon Histograms (DeePEDH)** *(ECCV 2024)*  
  Kaustubh Sadekar, David Maier, Atul Ingle  
  [[arXiv]](https://arxiv.org/abs/2408.16150)  
  Replaces fixed equi-width timing bins with online equi-depth histograms that concentrate resolution around signal peaks while slashing in-pixel memory.

- **Photon Inhibition for Energy-Efficient Single-Photon Imaging** *(ECCV 2024, Oral)*  
  Lucas Koerner, Shantanu Gupta, Atul N. Ingle, Mohit Gupta  
  [[arXiv]](https://arxiv.org/abs/2409.18337) [[Code]](https://github.com/lucask07/spad_photon_inhibition) [[Project]](https://wisionlab.com/project/inhibition)  
  Introduces adaptive spatial-temporal SPAD pixel inhibition policies that selectively disable redundant photon detections to slash power and bandwidth while maintaining 3D accuracy.

- **Time-Resolved MNIST Dataset for Single-Photon Recognition** *(ECCV 2024 Workshop)*  
  Aleksi Suonsivu, Lauri Salmela, Edoardo Peretti, Leevi Uosukainen, Radu Ciprian Bilcu, Giacomo Boracchi  
  [[arXiv]](https://arxiv.org/abs/2410.16744)  
  Provides a physically simulated SPAD photon-stream benchmark (`TR-MNIST`) for studying recognition directly from asynchronous time-resolved photon arrivals.

- **Learned Compressive Representations for Single-Photon 3D Imaging** *(ICCV 2023)*  
  Felipe Gutierrez-Barragan, Fangzhou Mu, Andrei Ardelean, Atul Ingle, Claudio Bruschini, Edoardo Charbon, Yin Li, Mohit Gupta, Andreas Velten  
  [[arXiv]](https://arxiv.org/abs/2207.11643) [[Code]](https://github.com/felipegb94/learned-compressive-spad-histograms-iccv2023)  
  Jointly optimizes in-pixel linear histogram compression and downstream neural depth estimation end to end, reducing SPAD data rates by up to two orders of magnitude.

- **Consistent Direct Time-of-Flight Video Depth Super-Resolution (DVSR)** *(CVPR 2023)*  
  Zhanghao Sun, Wei Ye, Jinhui Xiong, Gyeongmin Choe, Jialiang Wang, Shuochen Su, Rakesh Ranjan  
  [[Paper]](https://openaccess.thecvf.com/content/CVPR2023/html/Sun_Consistent_Direct_Time-of-Flight_Video_Depth_Super-Resolution_CVPR_2023_paper.html) [[arXiv]](https://arxiv.org/abs/2211.08658) [[Code]](https://github.com/facebookresearch/DVSR) [[Project]](https://zhsun0357.github.io/consistent_dtof_video/)  
  Performs temporally consistent video depth super-resolution by fusing mobile RGB frames with raw coarse-zone dToF histograms.

- **Boosting Photon-Efficient Image Reconstruction with a Unified Deep Neural Network** *(IEEE TPAMI 2023)*  
  Jiayong Peng, Zhiwei Xiong, Hao Tan, Xin Huang, Zheng-Ping Li, Feihu Xu  
  [[Paper]](https://doi.org/10.1109/TPAMI.2022.3200745)  
  Unifies single-photon reflectivity and depth recovery under a single multi-scale neural architecture resilient to extreme low-photon and high-background regimes.

- **Count-Free Single-Photon 3D Imaging with Race Logic** *(IEEE TPAMI 2023)*  
  Atul Ingle, David Maier  
  [[Paper]](https://doi.org/10.1109/TPAMI.2023.3302822)  
  Introduces time-domain race logic circuits to estimate single-photon depth directly from photon arrival orders without building explicit histograms.

- **CASPI: Collaborative Photon Processing for Active Single-Photon Imaging** *(Nature Communications 2023)*  
  Jongho Lee, Atul Ingle, Jenu V. Chacko, Kevin W. Eliceiri, Mohit Gupta  
  [[Paper]](https://doi.org/10.1038/s41467-023-38893-9) [[Code]](https://github.com/JonghoLee0/CASPI)  
  Aggregates spatiotemporal photon statistics collaboratively across pixels to recover clean 3D depth and fluorescence lifetimes in extreme low-SNR regimes.

- **DELTAR: Depth Estimation from a Light-Weight ToF Sensor and RGB Image** *(ECCV 2022)*  
  Yijin Li, Xinyang Liu, Wenqi Dong, Han Zhou, Hujun Bao, Guofeng Zhang, Yinda Zhang, Zhaopeng Cui  
  [[arXiv]](https://arxiv.org/abs/2209.13362) [[Code]](https://github.com/zju3dv/deltar)  
  Fuses raw multi-zone commodity dToF histograms (ST VL53L5CX) with monocular RGB via attention-based point-to-region matching and introduces the `ZJU-L5` benchmark.

- **3D Scene Inference from Transient Histograms** *(ECCV 2022)*  
  Sacha Jungerman, Atul Ingle, Yin Li, Mohit Gupta  
  [[arXiv]](https://arxiv.org/abs/2211.05094)  
  Infers room layouts, object poses, and human activity directly from a single spatially unresolving SPAD transient histogram without spatial scanning or lenses.

- **Adaptive Gating for Single-Photon 3D Imaging** *(CVPR 2022)*  
  Ryan Po, Adithya Pediredla, Ioannis Gkioulekas  
  [[Paper]](https://openaccess.thecvf.com/content/CVPR2022/html/Po_Adaptive_Gating_for_Single-Photon_3D_Imaging_CVPR_2022_paper.html) [[arXiv]](https://arxiv.org/abs/2111.15047) [[Code]](https://github.com/cmu-ci-lab/adaptive-gating-spad)  
  Formulates closed-loop time-gating schedules for SPAD arrays that mitigate dead-time pile-up distortion and dynamically focus measurements onto scene depths of interest.

- **Compressive Single-Photon 3D Cameras** *(CVPR 2022)*  
  Felipe Gutierrez-Barragan, Atul Ingle, Trevor Seets, Mohit Gupta, Andreas Velten  
  [[Code]](https://github.com/felipegb94/compressive-spad-lidar-cvpr22) [[Project]](https://pages.cs.wisc.edu/~felipe/project-pages/2022-compressive-histograms/)  
  Analyzes compressive coding functions that project high-resolution SPAD transient histograms onto a handful of per-pixel measurements on sensor.

- **Pixels2Pose: Super-Resolution Time-of-Flight Imaging for 3D Pose Estimation** *(Science Advances 2022)*  
  Alice Ruget, Max Tyler, Germán Mora Martín, Stirling Scholes, Feng Zhu, Istvan Gyongy, Brent Hearn, Steve McLaughlin, Abderrahim Halimi, Jonathan Leach  
  [[Paper]](https://doi.org/10.1126/sciadv.ade0123)  
  Reconstructs high-resolution depth maps and 3D human body poses directly from ultra-low-resolution (32×32) SPAD time-of-flight histograms at high frame rates.

- **Low-Cost SPAD Sensing for Non-Line-Of-Sight Tracking, Material Classification and Depth Imaging** *(ACM TOG / SIGGRAPH 2021)*  
  Clara Callenberg, Zheng Shi, Felix Heide, Matthias B. Hullin  
  [[Paper]](https://doi.org/10.1145/3450626.3459824) [[Code]](https://github.com/ComputationalLightTransport/CheapSPAD)  
  Demonstrates how raw histograms read from commodity smartphone proximity SPADs enable depth imaging, material classification, and NLOS tracking.

- **High-Flux Single-Photon Lidar** *(Optica 2021)*  
  Joshua Rapp, Yanting Ma, Robin M. A. Dawson, Vivek K. Goyal  
  [[Paper]](https://doi.org/10.1364/OPTICA.403190)  
  Models SPAD dead-time statistics as a Markov chain to accurately invert severe pile-up distortions and extend single-photon LiDAR to high-flux daylight operation.

- **iToF2dToF: A Robust and Flexible Representation for Data-Driven Time-of-Flight Imaging** *(IEEE TCI 2021)*  
  Felipe Gutierrez-Barragan, Huaijin Chen, Mohit Gupta, Andreas Velten, Jinwei Gu  
  [[Paper]](https://doi.org/10.1109/TCI.2021.3126533) [[arXiv]](https://arxiv.org/abs/2103.07087)  
  Bridges indirect and direct ToF modalities by lifting multi-frequency correlation measurements into unified transient-like dToF representations for learned multipath removal.

- **Disambiguating Monocular Depth Estimation with a Single Transient** *(ECCV 2020)*  
  Mark Nishimura, David B. Lindell, Christopher A. Metzler, Gordon Wetzstein  
  [[Code]](https://github.com/computational-imaging/single_spad_depth) [[Project]](https://www.computationalimaging.org/publications/single_spad/)  
  Uses a single scene-wide transient histogram from a single-pixel SPAD to resolve global scale and shift ambiguities in monocular RGB depth networks.

- **Photon-Efficient 3D Imaging with a Non-Local Neural Network** *(ECCV 2020)*  
  Jiayong Peng, Zhiwei Xiong, Xin Huang, Zheng-Ping Li, Dong Liu, Feihu Xu  
  [[arXiv]](https://arxiv.org/abs/2007.13279) [[Code]](https://github.com/JiayongO-O/PENonLocal)  
  Captures long-range spatial-temporal correlations in raw SPAD volumes to reconstruct dense depth down to ~1 signal photon per pixel under strong background light.

- **SPADnet: Deep RGB-SPAD Sensor Fusion Assisted by Monocular Depth Estimation** *(Optics Express 2020)*  
  Zhanghao Sun, David B. Lindell, Olav Solgaard, Gordon Wetzstein  
  [[Paper]](https://doi.org/10.1364/OE.392386)  
  Fuses noisy SPAD photon histograms with monocular RGB depth priors for high-resolution 3D reconstruction under extreme ambient light and low photon counts.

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

- **A Few Photons Among Many: Unmixing Signal and Noise for Photon-Efficient Active Imaging** *(IEEE TCI 2017)*  
  Joshua Rapp, Vivek K. Goyal  
  [[Paper]](https://doi.org/10.1109/TCI.2017.2706028) [[arXiv]](https://arxiv.org/abs/1609.07407)  
  Introduces statistical signal-noise censoring and superpixel aggregation to recover accurate 3D depth and reflectivity even when background photons outnumber signal photons by 25×.

- **Photon-Efficient Imaging with a Single-Photon Camera** *(Nature Communications 2016)*  
  Dongeek Shin, Feihu Xu, Dheera Venkatraman, Rudi Lussana, Federica Villa, Franco Zappa, Vivek K. Goyal, Franco N. C. Wong, Jeffrey H. Shapiro  
  [[Paper]](https://doi.org/10.1038/ncomms12046)  
  Demonstrates high-accuracy 3D depth and reflectivity reconstruction from an average of ~1 detected photon per pixel using a SPAD camera array and regularized maximum-likelihood estimation.

- **First-Photon Imaging** *(Science 2014)*  
  Ahmed Kirmani, Dheera Venkatraman, Dongeek Shin, Andrea Colaço, Franco N. C. Wong, Jeffrey H. Shapiro, Vivek K. Goyal  
  [[Paper]](https://doi.org/10.1126/science.1246775) [[Code]](https://github.com/dheera/first-photon-imaging)  
  Landmark demonstration that accurate 3D shape and reflectivity can be recovered from just the very first detected photon per pixel by exploiting spatial correlations.

- **Temporal Frequency Probing for 5D Transient Analysis of Global Light Transport** *(ACM TOG / SIGGRAPH 2014)*  
  Matthew O'Toole, Felix Heide, Lei Xiao, Matthias B. Hullin, Wolfgang Heidrich, Kiriakos N. Kutulakos  
  [[Paper]](https://doi.org/10.1145/2601097.2601103)  
  Synchronizes spatial light modulation with temporal ToF probing to directly isolate individual time-of-flight and multi-bounce light-transport components.

- **Femto-Photography: Capturing and Visualizing the Propagation of Light** *(ACM TOG / SIGGRAPH 2013)*  
  Andreas Velten, Di Wu, Adrián Jarabo, Belén Masiá, Christopher Barsi, Chinmaya Joshi, Everett Lawson, Moungi Bawendi, Diego Gutierrez, Ramesh Raskar  
  [[Paper]](https://doi.org/10.1145/2461912.2461928)  
  Pioneering light-in-flight imaging system capturing trillion-frame-per-second transient videos of light pulses propagating across macroscopic scenes.

- **Low-Budget Transient Imaging Using Photonic Mixer Devices** *(ACM TOG / SIGGRAPH 2013)*  
  Felix Heide, Matthias B. Hullin, James Gregson, Wolfgang Heidrich  
  [[Paper]](https://doi.org/10.1145/2461912.2461945)  
  Reconstructs multi-path transient light responses from inexpensive continuous-wave ToF cameras via multi-frequency modulation and sparsity-regularized inverse recovery.

---

## Non-Line-of-Sight (NLOS) & Multi-Path Transient Imaging

*Seeing around corners via time-resolved multi-bounce echoes, wave-based inversion, transformers, and physics-informed perception.*

- **Imaging Hidden Objects with Consumer LiDAR via Motion-Induced Sampling** *(Nature 2026)*  
  Siddharth Somasundaram, Aaron Young, Akshat Dave, Adithya Pediredla, Ramesh Raskar  
  [[Paper]](https://doi.org/10.1038/s41586-026-10502-x)  
  Demonstrates practical non-line-of-sight reconstruction using off-the-shelf consumer dToF LiDARs by harnessing natural sensor motion to synthesize dense transient apertures.

- **DENALI: A Dataset Enabling Non-Line-of-Sight Spatial Reasoning with Low-Cost LiDARs** *(arXiv 2026)*  
  Nikhil Behari, Diego Rivero, Luke Apostolides, Suman Ghosh, Paul Pu Liang, Ramesh Raskar  
  [[arXiv]](https://arxiv.org/abs/2604.16201) [[Project]](https://nikhilbehari.github.io/denali/)  
  Introduces a 72,000-histogram dataset captured with low-cost dToF LiDARs to benchmark data-driven non-line-of-sight spatial reasoning and hidden-object localization.

- **Generalizable Non-Line-of-Sight Imaging with Learnable Physical Priors** *(ICCV 2025)*  
  Shida Sun, Yue Li, Yueyi Zhang, Zhiwei Xiong  
  [[Paper]](https://openaccess.thecvf.com/content/ICCV2025/html/Sun_Generalizable_Non-Line-of-Sight_Imaging_with_Learnable_Physical_Priors_ICCV_2025_paper.html) [[arXiv]](https://arxiv.org/abs/2409.14011) [[Code]](https://github.com/ssd1051/NLOS-LPP)  
  Combines Learnable Path Compensation (LPC) and Adaptive Phasor Fields (APF) to generalize deep NLOS reconstruction across different sensor geometries and low-SNR captures.

- **TransiT: Transient Transformer for Non-Line-of-Sight Videography** *(ICCV 2025)*  
  Ruiqian Li, Siyuan Shen, Suan Xia, Ziheng Wang, Xingyue Peng, Chengxuan Song, Yingsheng Zhu, Tao Wu, Shiying Li, Jingyi Yu  
  [[arXiv]](https://arxiv.org/abs/2503.11328) [[Code]](https://github.com/wangzh1/TransiT)  
  Learns spatiotemporal transient attention over sparse measurements to reconstruct crisp dynamic non-line-of-sight videos of moving hidden scenes.

- **Toward Dynamic Non-Line-of-Sight Imaging with Mamba Enforced Temporal Consistency** *(NeurIPS 2024)*  
  Yue Li, Yi Sun, Shida Sun, Juntian Ye, Yueyi Zhang, Feihu Xu, Zhiwei Xiong  
  [[Paper]](https://openreview.net/forum?id=nLSLbJgL7f) [[Code]](https://github.com/Depth2World/Dynamic_NLOS)  
  Uses spatial-temporal state-space models (Mamba) to enforce temporal consistency across noisy transient sequences for dynamic NLOS video reconstruction.

- **Real-Time Non-Line-of-Sight Computational Imaging Using Spectrum Filtering and Motion Compensation** *(Nature Computational Science 2024)*  
  Jun-Tian Ye, Yi Sun, Wenwen Li, Jian-Wei Zeng, Yu Hong, Zheng-Ping Li, Xin Huang, Xianghui Xue, Xin Yuan, Feihu Xu, Xiankang Dou, Jian-Wei Pan  
  [[Paper]](https://doi.org/10.1038/s43588-024-00722-4)  
  Combines frequency-domain wave spectrum filtering with interleaved motion compensation to enable live, room-scale non-line-of-sight video reconstruction at 4 fps.

- **NLOST: Non-Line-of-Sight Imaging With Transformer** *(CVPR 2023)*  
  Yue Li, Jiayong Peng, Juntian Ye, Yueyi Zhang, Feihu Xu, Zhiwei Xiong  
  [[Paper]](https://openaccess.thecvf.com/content/CVPR2023/papers/Li_NLOST_Non-Line-of-Sight_Imaging_With_Transformer_CVPR_2023_paper.pdf) [[Code]](https://github.com/Depth2World/NLOST)  
  Introduces a transformer encoder-decoder over 3D transient volumes to model both local and long-range spatiotemporal correlations in hidden-scene reconstruction.

- **Non-Line-of-Sight Snapshots and Background Mapping with an Active Corner Camera** *(Nature Communications 2023)*  
  Sheila Seidel, Hoover Rueda-Chacón, Iris Cusini, Federica Villa, Franco Zappa, Christopher Yu, Vivek K. Goyal  
  [[Paper]](https://doi.org/10.1038/s41467-023-39327-2)  
  Exploits vertical corner edges as natural optical apertures with active SPAD illumination to map hidden room layouts and track moving subjects in single snapshots.

- **Physics to the Rescue: Deep Non-Line-of-Sight Reconstruction for High-Speed Imaging** *(CVPR 2022)*  
  Fangzhou Mu, Sicheng Mo, Jiayong Peng, Xiaochun Liu, Ji Hyun Nam, Siddeshwar Raghavan, Andreas Velten, Yin Li  
  [[arXiv]](https://arxiv.org/abs/2205.01679) [[Code]](https://github.com/fmu2/nlos3d)  
  Embeds Rayleigh-Sommerfeld wave diffraction and transient volume rendering into a deep network for high-speed (~5 Hz) non-confocal NLOS imaging.

- **Learned Feature Embeddings for Non-Line-of-Sight Imaging and Recognition** *(ACM TOG / SIGGRAPH Asia 2020)*  
  Wenzheng Chen, Fangyin Wei, Kiriakos N. Kutulakos, Szymon Rusinkiewicz, Felix Heide  
  [[Code]](https://github.com/princeton-computational-imaging/NLOSFeatureEmbeddings) [[Project]](https://light.princeton.edu/publication/nlos-learnedfeatures/)  
  Learns unified 3D feature representations directly from transient measurements to support both hidden-scene reconstruction and semantic recognition.

- **Optical Non-Line-of-Sight Physics-Based 3D Human Pose Estimation** *(CVPR 2020)*  
  Mariko Isogawa, Ye Yuan, Matthew O'Toole, Kris M. Kitani  
  [[Paper]](https://openaccess.thecvf.com/content_CVPR_2020/html/Isogawa_Optical_Non-Line-of-Sight_Physics-Based_3D_Human_Pose_Estimation_CVPR_2020_paper.html)  
  Estimates 3D human skeletal poses around corners directly from transient SPAD histograms by combining deep transient features with a physics-based human dynamics model.

- **Non-Line-of-Sight Surface Reconstruction Using the Directional Light-Cone Transform** *(CVPR 2020)*  
  Sean I. Young, David B. Lindell, Bernd Girod, David Taubman, Gordon Wetzstein  
  [[arXiv]](https://arxiv.org/abs/1911.13293) [[Code]](https://github.com/computational-imaging/nlos-dlct)  
  Extends the Light-Cone Transform to jointly estimate both hidden-object albedo and oriented surface normals via directional vector fields.

- **Imaging Behind Occluders Using Two-Bounce Light** *(ECCV 2020)*  
  Connor Henley, Tomohiro Maeda, Tristan Swedish, Ramesh Raskar  
  [[Paper]](https://doi.org/10.1007/978-3-030-58526-6_34)  
  Reconstructs the 3D shape of hidden objects behind foreground occluders by analyzing shadows cast in two-bounce transient LiDAR returns.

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

- **Diffuse Mirrors: 3D Reconstruction from Diffuse Indirect Illumination Using Inexpensive Time-of-Flight Sensors** *(CVPR 2014)*  
  Felix Heide, Lei Xiao, Wolfgang Heidrich, Matthias B. Hullin  
  [[Paper]](https://doi.org/10.1109/CVPR.2014.418)  
  Demonstrates non-line-of-sight 3D localization and reconstruction using low-cost photonic mixer device (PMD) ToF sensors instead of ultrafast streak cameras.

- **Recovering Three-Dimensional Shape Around a Corner Using Ultrafast Time-of-Flight Imaging** *(Nature Communications 2012)*  
  Andreas Velten, Thomas Willwacher, Otkrist Gupta, Ashok Veeraraghavan, Moungi G. Bawendi, Ramesh Raskar  
  [[Paper]](https://doi.org/10.1038/ncomms1747)  
  Seminal demonstration of 3D around-the-corner reconstruction using picosecond streak-camera transient captures and filtered backprojection.

*(See also [Transient Neural Rendering, NeRF & 3D Gaussian Splatting](#transient-neural-rendering-nerf--3d-gaussian-splatting) for neural implicit and 3D Gaussian NLOS reconstructions including `NeTF`, `NLOS-NeuS`, `3D Gaussian Transient Rendering`, and `Transient Gaussian Field`.)*

---

## Scattering Media, Adverse Weather & Time-Gated Imaging

*Seeing through fog, smoke, diffusers, and adverse weather via full-waveform LiDAR, time-resolved scattering models, and range-gated active sensors.*

- **Enhancing LiDAR Performance under Fog with Adaptive Multi-Echo and Feature-Based Filtering** *(SAE WCX 2026)*  
  Seiya Kaito, Shengchao Zheng, Ibuki Fujioka, Taro Beppu  
  [[Paper]](https://doi.org/10.4271/2026-01-0011)  
  Combines adaptive multi-echo waveform processing with feature-based filtering to suppress dense-fog backscatter while preserving distant automotive targets.

- **Fog-FWL: A Large-Scale Full-Waveform LiDAR Dataset for Recovering Fog-Hidden Objects** *(arXiv 2026)*  
  Kazuma Ikeda, Kotaro Oishi, Ryosei Hara, Ryo Yoshida, Takahiro Kado, Ibuki Fujioka, Taro Beppu, Mariko Isogawa, Kentaro Yoshioka  
  [[arXiv]](https://arxiv.org/abs/2611.16742)  
  Introduces a large-scale real and simulated foggy full-waveform LiDAR dataset (7,527 real frames + 12,000 simulated frames) and physically grounded SPAD fog simulator for recovering fog-occluded objects.

- **Gated2Gated: Self-Supervised Depth Estimation from Gated Images** *(CVPR 2022)*  
  Amanpreet Walia, Stefanie Walz, Mario Bijelic, Fahim Mannan, Frank Julca-Aguilar, Michael Langer, Werner Ritter, Felix Heide  
  [[arXiv]](https://arxiv.org/abs/2112.02416) [[Code]](https://github.com/princeton-computational-imaging/Gated2Gated)  
  Trains dense depth estimation from temporally gated active illumination slices self-supervised using range-intensity gate profiles without LiDAR ground-truth labels.

- **Full Waveform LiDAR for Adverse Weather Conditions** *(IEEE TVT 2020)*  
  Andrew M. Wallace, Abderrahim Halimi, Gerald S. Buller  
  [[Paper]](https://doi.org/10.1109/TVT.2020.2989148)  
  Analyzes full-waveform and time-correlated single-photon LiDAR echo modeling to separate distributed fog/rain backscatter from solid target reflections.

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

- **Three-Dimensional Single-Photon Imaging Through Obscurants** *(Optics Express 2019)*  
  Rachael Tobin, Abderrahim Halimi, Aongus McCarthy, Martin Laurenzis, Frank Christnacher, Gerald S. Buller  
  [[Paper]](https://doi.org/10.1364/OE.27.004590)  
  Demonstrates long-range 3D single-photon LiDAR imaging through dense fog, smoke, and water spray using time-correlated photon histograms and Bayesian multi-surface reconstruction.

- **Towards Photography Through Realistic Fog** *(IEEE ICCP 2018)*  
  Guy Satat, Matthew Tancik, Ramesh Raskar  
  [[Paper]](https://doi.org/10.1109/ICCPHOT.2018.8368463)  
  Uses picosecond SPAD time-resolved measurements and gamma-distribution backscatter modeling to separate ballistic target photons from volumetric fog scattering.

- **Object Classification Through Scattering Media with Deep Learning on Time Resolved Measurement** *(Optics Express 2017)*  
  Guy Satat, Matthew Tancik, Otkrist Gupta, Barmak Heshmat, Ramesh Raskar  
  [[Paper]](https://doi.org/10.1364/OE.25.017466)  
  Shows that deep neural networks trained directly on raw SPAD time-resolved histograms classify objects hidden behind varying turbid diffusers without knowing diffuser properties.

*(See also [Lidar Waveforms are Worth 40x128x33 Words](#full-waveform-lidar-perception-learned-dsp--robustness) for full-waveform Neural DSP evaluation in heavy fog.)*

---

## Datasets & Benchmarks

- **FWL-ToPM-OOD** *(Keio-CSG, NeurIPS 2026)* — [[Dataset]](https://huggingface.co/datasets/keio-csg/FWL-ToPM-OOD) [[Code]](https://github.com/Keio-CSG/FWL-ToPM)  
  Out-of-distribution evaluation split for benchmarking real-time full-waveform LiDAR transformers under novel sensor geometries and environments.

- **SP-TransientBench (STB)** *(ECCV 2026)* — [[Dataset]](https://huggingface.co/datasets/shuinb/SP-TransientBench) [[Project]](https://shuinb.github.io/SP-TransientBench/)  
  Real-captured multi-task single-photon LiDAR benchmark with full per-pixel ToF histograms, calibrated multi-view poses, depth, and 3D semantic labels.

- **Ghost-FWL** *(Keio-CSG, CVPR 2026)* — [[Dataset]](https://huggingface.co/datasets/ryhara/Ghost-FWL) [[Code]](https://github.com/Keio-CSG/Ghost-FWL) [[Project]](https://keio-csg.github.io/Ghost-FWL/)  
  Large-scale annotated mobile full-waveform LiDAR dataset (24K frames across 10 indoor/outdoor scenes, 7.5B peak-level annotations) for multi-path ghost detection and removal.

- **Fog-FWL** *(Keio-CSG, arXiv 2026)* — [[arXiv]](https://arxiv.org/abs/2611.16742)  
  7,527 real foggy mobile full-waveform LiDAR frames and 12,000 simulated frames with histogram-level object/fog/noise annotations and 3D bounding boxes.

- **DENALI** *(MIT, arXiv 2026)* — [[arXiv]](https://arxiv.org/abs/2604.16201) [[Project]](https://nikhilbehari.github.io/denali/)  
  72,000 full time-resolved histograms captured with low-cost dToF LiDARs in multi-bounce scenes for non-line-of-sight spatial reasoning.

- **Time-Resolved MNIST (TR-MNIST)** *(ECCV 2024 Workshop)* — [[arXiv]](https://arxiv.org/abs/2410.16744)  
  Physically simulated SPAD timestamped photon-stream benchmark for single-photon recognition algorithms.

- **TransientNeRF SPAD Datasets** *(Malik et al., NeurIPS 2023)* — [[Dataset & Code]](https://github.com/anaghmalik/TransientNeRF)  
  Real and synthetic multi-view SPAD transient histogram captures for neural rendering and few-view 3D reconstruction.

- **ZJU-L5 Dataset (DELTAR)** *(Li et al., ECCV 2022)* — [[Dataset & Code]](https://github.com/zju3dv/deltar)  
  Real-world indoor benchmark pairing raw multi-zone commodity dToF histograms (ST VL53L5CX) with calibrated RGB-D ground truth.

- **PixSet** *(LeddarTech, IEEE ITSC 2021)* — [[Paper]](https://doi.org/10.1109/ITSC48978.2021.9565047) [[arXiv]](https://arxiv.org/abs/2102.12010) [[Code]](https://github.com/leddartech/pioneer.das.api)  
  ~29K urban autonomous driving frames combining full-waveform solid-state flash LiDAR (Leddar Pixell), cameras, radar, IMU, and 3D bounding boxes.

- **Seeing Through Fog (DENSE) Dataset** *(Bijelic et al., CVPR 2020)* — [[Dataset & Code]](https://github.com/princeton-computational-imaging/SeeingThroughFog)  
  Real adverse-weather automotive dataset featuring multi-echo LiDAR, gated active camera, RGB, radar, and FIR thermal sensors across fog, snow, and rain.

- **Stanford Confocal NLOS & Diffuse Tomography Datasets** *(Stanford Computational Imaging Lab)* — [[nlos-fk]](https://github.com/computational-imaging/nlos-fk) [[nlos-dlct]](https://github.com/computational-imaging/nlos-dlct) [[diffuse-tomography]](https://github.com/computational-imaging/confocal-diffuse-tomography)  
  Standard real-world SPAD confocal transient datasets widely used to benchmark NLOS and scattering-media reconstruction algorithms.

- **Zaragoza NLOS Dataset (Z-NLOS)** *(Universidad de Zaragoza)* — [[Dataset]](https://graphics.unizar.es/nlos)  
  Synthetic time-resolved NLOS scenes rendered in HDF5 and Blender formats for reproducible benchmarking.

- **DublinCity Full-Waveform Aerial LiDAR Dataset** *(Laefer et al., 2017)* — [[Dataset]](https://geo.nyu.edu/catalog/nyu_2451_38623) [[DOI]](https://doi.org/10.17609/N8MQ0N)  
  High-density urban airborne full-waveform LiDAR dataset (RIEGL LMS-Q680i) widely used for full-waveform 3D semantic segmentation and classification.

---

## Simulators, Differentiable Renderers & Open-Source Tools

- **mitransient** *(Royo et al., arXiv 2025)* — [[GitHub]](https://github.com/diegoroyo/mitransient) [[Docs]](https://mitransient.readthedocs.io/) [[arXiv]](https://arxiv.org/abs/2510.25660)  
  Physically-based transient light transport extension for **Mitsuba 3**, supporting differentiable transient rendering, polarization, participating media, and NLOS simulations on CPU/GPU via Dr.JIT.

- **y-tal (TAL — Transient Auxiliary Library)** *(Royo et al.)* — [[GitHub]](https://github.com/diegoroyo/tal)  
  Companion Python library for generating, loading, visualizing, and running classical NLOS/transient reconstruction algorithms alongside `mitransient`.

- **HELIOS++** *(Winiwarter et al., Remote Sensing of Environment 2022)* — [[GitHub]](https://github.com/3dgeo-heidelberg/helios)  
  Open-source C++/Python (`pyhelios`) laser scanning simulator featuring a dedicated full-waveform (FWF) mode with beam divergence and multi-return ray tracing.

- **Differentiable Transient Rendering** *(Yi et al., ACM TOG / SIGGRAPH Asia 2021)* — [[GitHub]](https://github.com/KAIST-VCLAB/dtransient-rendering) [[arXiv]](https://arxiv.org/abs/2206.06193)  
  Differentiable transient path tracer computing gradients of time-resolved light transport with respect to scene geometry and reflectance parameters.

- **Ellipsoidal Path Connections for Time-Gated Rendering** *(Pediredla et al., ACM TOG / SIGGRAPH 2019)* — [[Paper]](https://doi.org/10.1145/3306346.3323016)  
  Introduces unbiased ellipsoidal path-space sampling for orders-of-magnitude faster Monte Carlo transient and time-gated rendering.

- **A Framework for Transient Rendering (MitsubaToF)** *(Jarabo et al., ACM TOG / SIGGRAPH Asia 2014)* — [[Paper]](https://doi.org/10.1145/2661229.2661251)  
  Foundational physically-based transient path tracing framework and density estimation techniques for time-resolved light transport simulation.

- **waveformlidar** *(Zhou et al.)* — [[GitHub]](https://github.com/tankwin08/waveformlidar)  
  R package for full-waveform LiDAR processing: Gaussian/Weibull decomposition, Gold and Richardson-Lucy deconvolution, and Hyper Point Cloud conversion.

- **PDAL (Point Data Abstraction Library)** — [[GitHub]](https://github.com/PDAL/PDAL)  
  C++/Python point cloud processing pipeline supporting LAS 1.3/1.4 Wave Packet Descriptors and waveform-carrying point formats.

- **laspy** — [[GitHub]](https://github.com/laspy/laspy)  
  Python library for reading, inspecting, and writing LAS/LAZ LiDAR files including waveform packet records.

---

## Surveys & Reviews

- **A Tutorial and Review of Automobile Direct ToF LiDAR SoCs: Evolution of Next-Generation LiDARs** *(IEICE Transactions on Electronics, 2022)*  
  Kentaro Yoshioka — [[Paper]](https://doi.org/10.1587/transele.2021CTI0002)  
  Hardware-to-sensing tutorial bridging SPAD arrays, TDCs, and waveform-digitizing ADC architectures in modern automotive direct ToF LiDARs.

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

- **[Keio Computing and Sensing Group (Yoshioka Lab)](https://keio-csg.github.io/)** & **[Isogawa Lab](https://isogawa.ics.keio.ac.jp/)** *(Keio University / [SecLab](https://seclab.jp/))* — Full-waveform LiDAR datasets, real-time FWL transformers, ghost/fog recovery, waveform-level jamming resilience, and NLOS human pose estimation (`Ghost-FWL`, `FWL-ToPM`, `PULSAR-Net`, `Fog-FWL`).
- **[Stanford Computational Imaging Lab](https://www.computationalimaging.org/)** *(Gordon Wetzstein)* — Single-photon 3D imaging, confocal NLOS, diffuse tomography, and transient light transport.
- **[Toronto Computational Imaging Lab](https://www.cs.toronto.edu/~lindell/)** *(David B. Lindell)* — Transient NeRF, Flying with Photons, Neural Inverse Rendering from Propagating Light, Transientangelo, and single-photon vision.
- **[Princeton Computational Imaging Lab](https://light.princeton.edu/)** *(Felix Heide)* — Neural LiDAR DSP for automotive full waveforms, gated imaging, and learned NLOS embeddings.
- **[UW–Madison Wision Lab](https://wisionlab.com/)** *(Mohit Gupta)* — Single-photon cameras, transient de-glaring, compressive SPAD histograms, photon inhibition, and collaborative photon processing.
- **[USTC Single-Photon & NLOS Imaging Group](https://quantum.ustc.edu.cn/)** *(Feihu Xu & Zhiwei Xiong, USTC)* — Long-range single-photon LiDAR, non-local SPAD reconstruction, `NLOST`, dynamic NLOS, and Transient Gaussian Fields.
- **[Graphics and Imaging Lab](https://graphics.unizar.es/)** *(Diego Gutierrez & Adrián Jarabo, Universidad de Zaragoza)* — Transient light transport, `mitransient`, `y-tal`, `MitsubaToF`, and Z-NLOS.
- **[CMU Computational Imaging](https://www.cs.cmu.edu/~motoole2/)** *(Matthew O'Toole, Ioannis Gkioulekas, et al.)* — Confocal NLOS, Fermat paths, and active time-of-flight sensing.
- **[MIT Camera Culture Group](https://www.media.mit.edu/groups/camera-culture/overview/)** *(Ramesh Raskar)* — Femto-photography, PlatoNeRF, Shoot-Bounce-3D, diffuse/blurred LiDAR, and consumer-LiDAR NLOS imaging.
- **[Heriot-Watt University Single-Photon Group](https://single-photon.com/)** *(Gerald S. Buller, Stephen McLaughlin, Yoann Altmann)* — Long-range, multi-surface, and real-time single-photon LiDAR hardware and statistical reconstruction.
- **[Portland State Computational Imaging Lab](https://vision.cs.pdx.edu/)** *(Atul Ingle)* — Equi-depth histograms, race logic, and count-free single-photon 3D cameras.
- **[KAIST Visual Computing Lab](https://vclab.kaist.ac.kr/)** *(Min H. Kim)* — Differentiable transient rendering and dToF depth completion.

---

## Citation & License

If you find this curated list helpful for your research, please consider starring the repository or citing it:

```bibtex
@misc{yoshioka2026awesomefwl,
  title        = {Awesome Full-Waveform LiDARs},
  author       = {Yoshioka, Kentaro},
  year         = {2026},
  howpublished = {\url{https://github.com/kentaroy47/awesome-full-waveform-lidars}}
}
```

Licensed under the [MIT License](LICENSE).
