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

[4] [[AutoMOTEvaluation Source-code](https://github.com/SDU-VelKoTek/AutoMOTEvaluation)]: This repository present a configurable benchmark framework for running and evaluating multiple multi-object tracking algorithms on MOT-style datasets under fair and comparable configurations. The pipeline is configured in the same manner of a fully online tracker. 

[5] [[SODA Source-code](https://github.com/SDU-VelKoTek/SODA)]: This repository provides a clean source-code of GenTrack variants, with better configurations to adapt real-world applications. Besides, several KFC-SODA (Kalman Filter Cascade SODA) trackers are provided by cascading Kalman filter-based state prediction of some other trackers, and SODA, providing more variants for ablation study. It is noted that SODA includes novel track-to-detection association methods proposed within GenTrack family. This repository also provides a lightweight tracking evaluation, supporting debugging and developments. 

<h1>Notes</h1>

The developments are divided into different phases:

[Phase 1]

[Phase 2]

[Phase 3]

[Phase 4]

[Phase 5]



<h1>Publications</h1>

**_Documents released:_**

[1] Toan Van Nguyen, Rasmus Gjerlund K. Christiansen, Dirk Kraft, and Leon Bodenhagen, "_GenTrack: A New Generation of Multi-Object Tracking_," arXiv:2510.24399, 2025. _Available at_: [[GenTrack Preprint](
https://doi.org/10.48550/arXiv.2510.24399)]  

[2] Toan Van Nguyen, Rasmus Gjerlund K. Christiansen, Dirk Kraft, and Leon Bodenhagen, "_GenTrack2: An Improved Hybrid Approach for Multi-Object Tracking_," arXiv:2510.24410, 2025. _Available at_: [[GenTrack2 Preprint](
https://doi.org/10.48550/arXiv.2510.24410)] 

[3] Toan Van Nguyen, Rasmus Gjerlund K. Christiansen, Dirk Kraft, and Leon Bodenhagen, "_GenTrack3: Hybrid Stochastic–Deterministic Online Multi-Object Tracking with Cluster-Aware Association_," 2026. _Available at_: [**GenTrack3_Preprint (Coming soon)**]

[4] Rasmus Gjerlund K. Christiansen, Toan Van Nguyen, Leon Bodenhagen, and Dirk Kraft, "_AutoMOTEvaluation_," 2026. _Available at_: [[AutoMOT Source-code](https://github.com/SDU-VelKoTek/AutoMOTEvaluation)]

[5] Toan Van Nguyen, Rasmus Gjerlund K. Christiansen, Dirk Kraft, and Leon Bodenhagen, "_SODA: Simple and Online Data Association for Efficient Multi-Object Tracking_," 2026. _Available at_: [[SODA Source-code](https://github.com/SDU-VelKoTek/SODA)]

