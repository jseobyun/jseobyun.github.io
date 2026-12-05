---
title: About
layout: single
ShowReadingTime: false
ShowBreadCrumbs: false
ShowPostNavLinks: false
---

<img class="about-profile" src="/images/profile.jpg" alt="Jongseob Yun">

Hello, I'm Jongseob Yun. Thanks to visit this page! I've focused on computer vision and computer graphics that handle human stuffs(face, body pose/shape) and 3D geometric tasks (SfM, MVS, surface reconstruction, neural rendering). Please contact me if you need through e-mail!

- **Curriculum Vitae** : [link](/docs/Simple_short_CV___2023_01_01_.pdf)
- **LinkedIn** : [link](https://www.linkedin.com/in/%EC%A2%85%EC%84%AD-%EC%9C%A4-5b4193260/)
- **Blog (Korean only)** : [link](https://jseobyun.tistory.com)
- **Contact** : jseob.y@naverlabs.com

## Education

1. Ph.D. Candidate in [VILAB](http://vi.kaist.ac.kr/) advised by Prof. [Kuk-Jin Yoon](https://scholar.google.ca/citations?user=1NvBj_gAAAAJ&hl=en), Korea Advanced Institute of Science and Technology(KAIST) from 2024 ~ .
2. Master degree from [VILAB](http://vi.kaist.ac.kr/) advised by Prof. [Kuk-Jin Yoon](https://scholar.google.ca/citations?user=1NvBj_gAAAAJ&hl=en), Korea Advanced Institute of Science and Technology(KAIST)
3. Baschelor's degree at Pohang University of Science and Technology(POSTECH)

## Expertise

1. Camera intrinsic/extrinsic calibration(both pinhole, fisheye) and Image warping
2. Optimization based on [CERES](https://github.com/ceres-solver/ceres-solver) (e.g. 6DOF pose estimation)
3. Neural rendering / surface reconstruction
4. 2D/3D Human pose and shape estimation
5. Omnidirectional image handling
6. Structure from motion and Multiview Stereo, Feature matching

## Skills

| | |
|---|---|
| Python (numpy, torch, opencv, etc.) | 👍👍👍👍👍 |
| C++ (boost, tbb, opencv, ceres, etc.) | 👍👍👍 |
| Docker/Git/Linux | 👍👍👍 |
| Calibration tools (camodocal, basalt) | 👍👍👍 |

## Publication (Conference)

<div class="entry">
  <div class="entry-media"><img src="/images/spherephd_video.gif" alt=""></div>
  <div class="entry-body">
    <p class="entry-title">SpherePHD: Applying CNNs on a Spherical PolyHeDron Representation of 360° Images</p>
    <p>Yeonkun Lee*, Jaeseok Jeong*, <b>Jongseob Yun*</b>, Wonjune Cho*, Kuk-Jin Yoon</p>
    <p><b>published in CVPR2019, co-1st author</b></p>
    <p>[<a href="https://openaccess.thecvf.com/content_CVPR_2019/papers/Lee_SpherePHD_Applying_CNNs_on_a_Spherical_PolyHeDron_Representation_of_360deg_CVPR_2019_paper.pdf">PAPER</a>]</p>
  </div>
</div>

## Publication (Journal)

<div class="entry">
  <div class="entry-media"><img src="/images/spherephd_journal.jpg" alt=""></div>
  <div class="entry-body">
    <p class="entry-title">SpherePHD: Applying CNNs on 360° Images With Non-Euclidean Spherical PolyHeDron Representation</p>
    <p>Yeonkun Lee*, Jaeseok Jeong*, <b>Jongseob Yun*</b>, Wonjune Cho*, Kuk-Jin Yoon</p>
    <p><b>published in IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI 2020), co-2nd author</b></p>
    <p>[<a href="https://ieeexplore.ieee.org/document/9099466">PAPER</a>]</p>
  </div>
</div>

## Experience

<div class="entry">
  <div class="entry-media"><img src="/images/human2d_pose.png" alt=""><img src="/images/human2d_bbox.png" alt=""></div>
  <div class="entry-body">
    <p class="entry-title">Reproducing and Extending OpenPIFPAF</p>
    <p>I reproduced 2D HPE algorithm, OpenPIFPAF and extended it by adding bounding box module and absolute human distance module.</p>
  </div>
</div>

<div class="entry">
  <div class="entry-media"><img src="/images/human3d_result_compressed.gif" alt=""></div>
  <div class="entry-body">
    <p class="entry-title">Making 3D human pose annotation tools</p>
    <p>I made 3D human annotaion tool(GUI) based on epipolar geometry.</p>
  </div>
</div>

<div class="entry">
  <div class="entry-media"><img src="/images/human3d_fit_compressed.gif" alt=""></div>
  <div class="entry-body">
    <p class="entry-title">Fitting SMPL to RGBD images</p>
    <p>I made optimization based SMPL fitting algorithm on RGBD images. The pipeline follows SMPLify and VideoAvatar.</p>
  </div>
</div>

<div class="entry">
  <div class="entry-media"><img src="/images/everybodydancenow2.gif" alt=""></div>
  <div class="entry-body">
    <p class="entry-title">Rerpoducing EverybodyDanceNow (2D motion synthesis) for fun</p>
    <p>For practicing GAN framework, I reproduced EverybodyDanceNow pytorch ver. based on arxiv paper.</p>
  </div>
</div>

<div class="entry">
  <div class="entry-media"><img src="/images/obj_classic0.png" alt=""><img src="/images/obj_classic1.png" alt=""></div>
  <div class="entry-body">
    <p class="entry-title">Reproducing KinectFusion and VisualHull</p>
    <p>I reproduced KinectFusion and VisualHull pytorch GPU ver.</p>
  </div>
</div>

<div class="entry">
  <div class="entry-media"><img src="/images/obj_neural0.png" alt=""><img src="/images/obj_neural1.png" alt=""></div>
  <div class="entry-body">
    <p class="entry-title">Following up 3D neural surface reconstruction SOTAs</p>
    <p>I've followed up NeRF series that focusing on reconstructing surfaces. Additionally, I invented the method to fill out unscanned region of rigid objects.</p>
  </div>
</div>

<div class="entry">
  <div class="entry-media"><img src="/images/calib_compressed.gif" alt=""><img src="/images/calib.png" alt=""></div>
  <div class="entry-body">
    <p class="entry-title">Various camera model reproduction and calibration</p>
    <p>I've covered various camera model(BC, KB, UCM, DS, etc.) and reproduced them using numpy and pytorch, so I'm familiar with undistortion and warping among camera models. Additionally I've implemented extrinsic calibration pipepline based on CERES by myself.</p>
  </div>
</div>

## Career

<div class="entry">
  <div class="entry-media"><img src="/images/polygom_logo.png" alt=""><img src="/images/polygom_data.png" alt=""></div>
  <div class="entry-body">
    <p class="entry-title">POLYGOM, KOREA (2024.04 ~ now)</p>
    <p>I am currently working at POLYGOM, start-up that handling 3D digital humans. Specifically, face reconstruction is main point.</p>
  </div>
</div>

<div class="entry">
  <div class="entry-media"><img src="/images/naverlabs0.png" alt=""><img src="/images/naverlabs1.jpg" alt=""></div>
  <div class="entry-body">
    <p class="entry-title">NAVERLABS, KOREA (2020.12 ~ 2024.03)</p>
    <p>I worked at Robot vision team in Vision group as <b>Technical Research Personnemilitary</b> which is one kind of military service for 3 years.</p>
  </div>
</div>

<div class="entry">
  <div class="entry-media"><img src="/images/keti0.jpg" alt=""><img src="/images/keti1.jpg" alt=""></div>
  <div class="entry-body">
    <p class="entry-title">KETI, Pangyo (2020.8 ~ 2020.12)</p>
    <p>I shortly worked human team as an internship.</p>
  </div>
</div>

<div class="entry">
  <div class="entry-media"><img src="/images/kaist0.png" alt=""><img src="/images/vilab.jpg" alt=""></div>
  <div class="entry-body">
    <p class="entry-title">KAIST, Daejeon (2018.8 ~ 2020.8)</p>
    <p>I graduated VILAB advised by Kuk-Jin Yoon after finishing Master degree course.</p>
  </div>
</div>

<div class="entry">
  <div class="entry-media"><img src="/images/postech0.jpg" alt=""><img src="/images/postech_graduate.jpg" alt=""></div>
  <div class="entry-body">
    <p class="entry-title">POSTECH, Pohang (2013.3 ~ 2018.8)</p>
    <p>I graduated Mechnical enginerring department with 1 year leave of absence. During the leave of absence, I worked at start-up company that developed Robot control system.</p>
  </div>
</div>

## Honor

<div class="entry">
  <div class="entry-media"><img src="/images/honor0.jpg" alt=""><img src="/images/honor1.jpg" alt=""></div>
  <div class="entry-body">
    <p class="entry-title">The 31st Image Processing and Image Understanding(IPIU) Best paper award Winner</p>
    <p>Our paper mentioned as Best paper of the 31st Image Processing and Image Understanding(IPIU)</p>
  </div>
</div>

<div class="entry">
  <div class="entry-media"><img src="/images/scholar.jpg" alt=""><img src="/images/scholar1.jpg" alt=""></div>
  <div class="entry-body">
    <p class="entry-title">On Dream Future Industry Graduate School Scholarship</p>
    <p>I was selected the student of On Dream Future Industry Graduate School Scholarship 2019-2020</p>
  </div>
</div>

## Personal Things

<div class="entry">
  <div class="entry-media"><img src="/images/basket0.jpg" alt=""><img src="/images/basket2.jpg" alt=""></div>
  <div class="entry-body">
    <p class="entry-title">Basketball Team, POBBA (POSTECH)</p>
    <p>I've been basketball team member since 2014 and still enjoyed games with our sernios and juniors. Additionally I've done steadily workout for 8 years.</p>
  </div>
</div>
