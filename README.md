<h1>GenTrack: A Modular Hybrid Framework for Consistent Multi-Object Tracking</h1>

This repository presents an overview of the source code released for GenTrack family, including multiple GenTrack versions, tracking evaluation tools, and custom implementations of other fully online and real-time trackers to facilitate reproducibility and future development. The GenTrack source code and the implementations of accompanying trackers are designed for practical deployment, supporting fully online operation in real-world scenarios. The tracking evaluation code is provided separately to ensure modularity and ease of use. The released GenTrack framework is lightweight, with minimal dependencies, and includes variants optimized for debugging, real-time execution, and ablation studies. Both GenTrack and the accompanying tracker implementations are configured to run across Ubuntu and Windows environments without requiring platform-specific local configurations, enabling straightforward adaptation and customization for diverse applications.

<h1>GenTrack Implementation</h1>

GenTrack has been developed through three successive versions: GenTrack, GenTrack2, and GenTrack3, as summarized in the below figure. The GenTrack serves as the baseline, including three variants with disabled modules are indicated by dashed rectangles and ellipses. GenTrack2 and GenTrack3 extends the baseline by adding alternative methods for different modules within the proposed framework.

![Overview of GenTrack developments](Overview.jpg)

GenTrack versions are provided in separate repositories. For reproducibility, the GenTrack repository also provides our custom implementations of other online real-time trackers alongside the GenTrack source code, with each tracker configured independently.

<h1>Source-Code Repositories</h1>

[1] [[GenTrack Source-code](https://github.com/SDU-VelKoTek/GenTrack/tree/main)]: This repository provides source-code reference implementation of GenTrack baseline variants - GenTrack Simple, Strengthen, and Super. This repository also provides custom settings for other tracker (SORT, Deep-SORT, ByteTrack, BoT-SORT, OC-SORT, SMILEtrack, and ConfTrack) implementations. Some additional scripts are also provided for debugging.  

[2] [[GenTrack2 Source-code](https://github.com/SDU-VelKoTek/GenTrack2/tree/main)]: This repository provides a source-code reference implementation of GenTrack2, with concentrations on handling occlusions and smooth trajectories. Here, a new scheme for updating weak tracks is proposed. Besides, a velocity regression is conducted to deal with noises during tracking.  

[3] [[GenTrack3 Source-code](https://github.com/SDU-VelKoTek/GenTrack3/tree/main)]: This repository provides a source-code reference implementation of GenTrack3, with concentrations on handling scalable numbers of targets, and reduce latencies to approach real-time runtimes. Here, vectorized versions are provided to reduce the latencies of processings. Furthermore, a clustering-based tracklet-detection is proposed, which can be leveraged for group tracking. GenTrack3 also provides a tentative version to handle track initiation in another approach, as well as a reference implementation guiding how to switch appearance representation between HoG descriptors and other appearance representation (such as DINO).

[4] [[AutoMOTEvaluation Source-code](https://github.com/SDU-VelKoTek/AutoMOTEvaluation)]: This repository presents a configurable benchmark framework for running and evaluating multiple multi-object tracking algorithms on MOT-style datasets under fair and comparable configurations. The pipeline is configured in the same manner of a fully online tracker. 

[5] [[SODA Source-code](https://github.com/SDU-VelKoTek/SODA)]: This repository provides a clean source-code of GenTrack variants, with better configurations to adapt real-world applications. Besides, several KFC-SODA (Kalman Filter Cascade SODA) trackers are provided by cascading Kalman filter-based state prediction of some other trackers, and SODA, providing more variants for ablation study. It is noted that SODA includes novel track-to-detection association methods proposed within GenTrack family. This repository also provides a lightweight tracking evaluation, supporting debugging and developments. 

<h1>Notes</h1>

The details related to repositories are provided along with their source-code, and can be found in their README.md. Here, some notes and recommendations are provided to help you get started more easily.  

[1] [GenTrack Source-code]: The source-code consists of scalar versions, is mainly for debugging and re-development. State of a target in GenTrack is defined as [u, v, w, h] with (u,v) is the center, and width w and height h of its bounding box. And, the detection bounding box should be inputted in the same format.  

[2] [GenTrack2 Source-code]: The source-code also consists of scalar versions. State of a target in GenTrack as well as the detection bounding box are defined the same as in GenTrack repository. In this repository, only source-code of GenTrack2 is provided. 

[3] [GenTrack3 Source-code]: This repository provides both scalar and vectorized versions of modules within GenTrack, GenTrack2, and GenTrack3. State of a target in GenTrack3 as well as the detection bounding box are defined the same as GenTrack and GenTrack2.  

[4] [AutoMOTEvaluation Source-code]: This repository is designed to make it easy to run several MOT-trackers using the same detection inputs, evaluate tracker performance with TrackEval, compare results across datasets, trackers, and detector models, export MOTChallenge-style submission files, and test new detection models by generating new MOT det.txt files.    

[5] [SODA Source-code]: This repository offers source-code reference implementations of SODA (novel track-to-detection association methods proposed within GenTrack family); re-construction of GenTrack variants, named as GenTrack-SODA methods, as well as standardize the state interfaces of GenTrack trackers; several KFC-SODA (Kalman Filter Cascade SODA) trackers; and a lightweight tracking evaluation, leveraging detections provided by TrackTrack (pickle files). In this repository, states of input detections and track outputs of GenTrack variants are standardized to be equivalent to other real-time online trackers. This repository removed scalar functions of modules, and provided better configurations for real-world executions. The detections are loaded from saved files, but not online predicted using detectors as in [[AutoMOTEvaluation Source-code](https://github.com/SDU-VelKoTek/AutoMOTEvaluation)].     

<h1>Getting Started</h1>

The software settings of [[GenTrack Source-code](https://github.com/SDU-VelKoTek/GenTrack/tree/main)] and [[SODA Source-code](https://github.com/SDU-VelKoTek/SODA)] are similar. If you don't want to spend time to debug everything in detail, you may skip "Step 1" and immediately work with the source-code of GenTrack and lightweight tracking evaluation in the "Step 2".

- Step 1: You can quickly run [[GenTrack Source-code](https://github.com/SDU-VelKoTek/GenTrack/tree/main)] to have initiatives, and then try to replace genTrack.py in [[GenTrack Source-code](https://github.com/SDU-VelKoTek/GenTrack/tree/main)] by equivalent files in [[GenTrack2 Source-code](https://github.com/SDU-VelKoTek/GenTrack2/tree/main)] and [[GenTrack3 Source-code](https://github.com/SDU-VelKoTek/GenTrack3/tree/main)] to see the differences. The source-code of GenTrack is with minimal dependencies, so you can quickly git and run following the guidelines in provided repositories. The scalar functions in these versions are more readable but higher latencies.

- Step 2: You can git and try with [[SODA Source-code](https://github.com/SDU-VelKoTek/SODA)] because the source-code in this repository is clean-up, and a lightweight tracking evaluation is provided which is straightforward to set-up and run, making the developments faster. The states of detection inputs and track outputs of GenTrack in this repository are standardized same as other online real-time trackers, reducing confusions when you test different trackers. The source-code in this repository is therefore recommended to used by then.

- Step 3: Try with [[AutoMOTEvaluation Source-code](https://github.com/SDU-VelKoTek/AutoMOTEvaluation)]. This repository is configured to run evaluation pipeline in the same manner with online camera livestream, loading detector, predicting detections, passing through the trackers, and evaluating performance. But it requires greater resources. Besides, the configuration supports auto tracking performance for multi trackers, and many other options, making it more complicated than [[SODA Source-code](https://github.com/SDU-VelKoTek/SODA)] to start with, but meaningful for experienced engineers/researchers.      

<h1>Publications</h1>

**_Documents released:_**

[1] Toan Van Nguyen, Rasmus Gjerlund K. Christiansen, Dirk Kraft, and Leon Bodenhagen, "_GenTrack: A New Generation of Multi-Object Tracking_," arXiv:2510.24399, 2025. _Available at_: [[GenTrack Preprint](
https://doi.org/10.48550/arXiv.2510.24399)]  

[2] Toan Van Nguyen, Rasmus Gjerlund K. Christiansen, Dirk Kraft, and Leon Bodenhagen, "_GenTrack2: An Improved Hybrid Approach for Multi-Object Tracking_," arXiv:2510.24410, 2025. _Available at_: [[GenTrack2 Preprint](
https://doi.org/10.48550/arXiv.2510.24410)] 

[3] Toan Van Nguyen, Rasmus Gjerlund K. Christiansen, Dirk Kraft, and Leon Bodenhagen, "_GenTrack3: Hybrid Stochastic–Deterministic Online Multi-Object Tracking with Cluster-Aware Association_," 2026. _Available at_: [[GenTrack3 Preprint](https://arxiv.org/abs/2608.09581)]

[4] Rasmus Gjerlund K. Christiansen, Toan Van Nguyen, Leon Bodenhagen, and Dirk Kraft, "_AutoMOTEvaluation_," 2026. _Available at_: [[AutoMOT Source-code](https://github.com/SDU-VelKoTek/AutoMOTEvaluation)]

[5] Toan Van Nguyen, Rasmus Gjerlund K. Christiansen, Dirk Kraft, and Leon Bodenhagen, "_SODA: A Simple Online Data Association Method for Multi-Object Tracking-by-Detection_," 2026. _Available at_: [[SODA Source-code](https://github.com/SDU-VelKoTek/SODA)]

