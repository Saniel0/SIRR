# SIRR

**Super Intelligent Ray Reconstruction. A temporally stable, real-time neural denoiser that beats NVIDIA's latest DLSS Ray Reconstruction model on all 12 of our test clips, trained from scratch on a single RTX 3090.**

SIRR turns one path-traced sample per pixel into a clean image. **It is not just an academic project:** it is easy to implement, and it [already works in Blender](#in-blender). **It is multiplatform:** the model uses only standard PyTorch operations, with extra manual optimization for the final inference. It has run on NVIDIA, AMD and Apple hardware.

<a href="https://github.com/Saniel0/SIRR/raw/refs/heads/master/media/validation.mp4">
  <picture>
    <source type="image/avif" srcset="media/validation.avif">
    <img src="media/validation.webp" width="100%" alt="Three scenes at a time, twelve in total. Left: the 1 spp input. Middle: SIRR. Right: the 1,024 spp reference.">
  </picture>
</a>

<p align="center"><b>1 spp input</b> &nbsp;·&nbsp; <b>SIRR</b> &nbsp;·&nbsp; <b>1,024 spp reference</b><br>Twelve validation clips, rendered at 1920 × 1080. <a href="https://github.com/Saniel0/SIRR/raw/refs/heads/master/media/validation.mp4">Watch as video</a></p>

- **Closer to the reference than DLSS Ray Reconstruction in all 12 clips**, with 19% lower error on average.
- **Fast.** 6.5 ms per 1080p frame on a Radeon RX 9070 XT.
- **Denoising and temporal anti-aliasing in one pass**, like DLSS Ray Reconstruction.
- **Every scene here is new to the model.** No 3D mesh and no PBR material seen in these clips was in the training data.
- **Trained from scratch on a custom dataset** built only from free and open CC0 assets.
- **Made on affordable hardware.** All rendering and training can be done on relatively cheap computers. [Ours is at the end.](#the-machine-behind-it)

## Against NVIDIA NRD

<a href="https://github.com/Saniel0/SIRR/raw/refs/heads/master/media/nrd.mp4">
  <picture>
    <source type="image/avif" srcset="media/nrd.avif">
    <img src="media/nrd.webp" width="100%" alt="NRD, SIRR and the reference side by side in three scenes.">
  </picture>
</a>

SIRR resolves significantly more detail than NRD, NVIDIA's real-time denoiser used in games. The difference is largest where light is complex: reflections, soft lighting and fog.

**Reflections on moving water.** NRD smears the ripples together. SIRR keeps their shape.

![Water reflections: NRD, SIRR, reference](media/nrd-water.webp)

**Soft light on wax.** NRD leaves blotches. SIRR stays smooth. The grain in the reference is leftover path tracing noise, even at 1,024 samples per pixel.

![Wax objects: NRD, SIRR, reference](media/nrd-wax.webp)

**Volumetric fog.** NRD shows the bricks that the fog should hide.

![Fog: NRD, SIRR, reference](media/nrd-fog.webp)

## Against DLSS Ray Reconstruction

<a href="https://github.com/Saniel0/SIRR/raw/refs/heads/master/media/dlss-rr.mp4">
  <picture>
    <source type="image/avif" srcset="media/dlss-rr.avif">
    <img src="media/dlss-rr.webp" width="100%" alt="DLSS Ray Reconstruction, SIRR and the reference side by side in three scenes.">
  </picture>
</a>

**SIRR wins clearly in volumetric fog.** DLSS RR strips much of the fog away and reveals the walls behind it. SIRR keeps the fog.

![Fog: DLSS RR, SIRR, reference](media/rr-fog.webp)

**SIRR reacts much faster to changing light.** Look at the ground under the sphere. The shadow and the warm reflected light are already forming with SIRR, while DLSS RR has yet to show them.

![Light under a moving sphere: DLSS RR, SIRR, reference](media/rr-shadow.webp)

The same happens when a light changes color. DLSS RR still shows the old white light in the glass. SIRR has already turned purple.

![Colored light through glass: DLSS RR, SIRR, reference](media/rr-lightwell.webp)

**Where DLSS RR is better: sharpness.** SIRR is not quite as sharp. You can see it in the paving below, zoomed in, and only in some scenes.

![Zoomed paving: DLSS RR, SIRR, reference](media/rr-sharpness.webp)

**Part of that sharpness is artificial.** DLSS RR often oversharpens the image. It adds halos around edges and exaggerates fine texture beyond what is in the reference. The [monster's skin](#in-blender) below is a clear example.

## Performance

Time per frame at 1920 × 1080:

| | Radeon RX 9070 XT | GeForce RTX 3090 |
|---|---:|---:|
| **SIRR** | **6.5 ms** | 11.2 ms |
| DLSS Ray Reconstruction | not supported | 9.8 ms |

On the RX 9070 XT, SIRR runs partly in FP8, with no visible loss of quality. Both SIRR and DLSS RR also do the job of temporal anti-aliasing, so no separate pass is needed.

**There is still room to get faster.** SIRR is not perfectly optimized yet. It contains some redundant logic from previous iterations, which we plan to improve.

**Under the hood**, SIRR is a hybrid of a convolutional network and a vision transformer. It also uses quite a lot of handcoded logic alongside the neural network, and the network predicts some of the parameters of that logic.

| | Parameters |
|---|---:|
| **SIRR** | **3.2 million** |
| DLSS Ray Reconstruction | about 3.1 million |
| OIDN, high quality | 3.8 million |
| NRD | none, fully handcoded |

## In Blender

SIRR also works on Blender Cycles renders. Here it is next to Open Image Denoise (OIDN), the denoiser built into Blender, and DLSS Ray Reconstruction, NVIDIA's official model with the same inputs and settings as Blender's built-in version. The camera moves, and every frame has just one sample per pixel.

**Monster Under the Bed**, with slowly changing light colors

<a href="https://github.com/Saniel0/SIRR/raw/refs/heads/master/media/blender-monster.mp4">
  <picture>
    <source type="image/avif" srcset="media/blender-monster.avif">
    <img src="media/blender-monster.webp" width="100%" alt="Monster Under the Bed with a moving camera. Top: input and OIDN. Bottom: DLSS Ray Reconstruction and SIRR.">
  </picture>
</a>

**Classroom**

<a href="https://github.com/Saniel0/SIRR/raw/refs/heads/master/media/blender-classroom.mp4">
  <picture>
    <source type="image/avif" srcset="media/blender-classroom.avif">
    <img src="media/blender-classroom.webp" width="100%" alt="The Classroom scene with a moving camera. Top: input and OIDN. Bottom: DLSS Ray Reconstruction and SIRR.">
  </picture>
</a>

**SIRR is far more stable than OIDN.** OIDN cleans each frame on its own, so its result shimmers. SIRR builds on what it has already seen, and shimmers **4 times less** in Monster Under the Bed and **3 times less** in Classroom.

**It stays closer to the real surface.** OIDN leaves color blotches on the monster's skin. DLSS RR covers it with exaggerated bumps that are barely visible in the reference. SIRR keeps it smooth.

![Monster skin: OIDN, DLSS RR, SIRR, reference](media/blender-skin.webp)

**Its shadows are significantly better than with DLSS RR.** Look at the floor near the start of the Classroom clip. SIRR already shows the shadow of the desk with its curved metal frame, while DLSS RR blurs it into a soft blob.

![Desk shadow on the classroom floor: DLSS RR, SIRR, reference](media/blender-shadow.webp)

**It is also faster than OIDN.** On the RTX 3090, SIRR takes 11.2 ms per frame. OIDN at the high quality shown here takes 25 ms.

**It is more accurate than DLSS Ray Reconstruction in Classroom, and level with it in Monster Under the Bed.** In Classroom, SIRR's error against the 1,024 spp reference is 5% lower. This matches our validation clips: DLSS RR is often a little steadier and sharper, but it reacts to light more slowly, and SIRR ends up closer to the reference.

## The machine behind it

SIRR was trained on one home server, not in a data center:

| | |
|---|---|
| **GPU** | 1 × GeForce RTX 3090, 24 GB, limited to 250 W, with [gpu-unlock](https://github.com/zagitta/gpu-unlock) |
| **CPU** | Intel Xeon E5-2699 v3, 18 cores, from 2014 |
| **Memory** | 128 GB DDR4 ECC at 2133 MHz |
| **Storage** | 1 TB Samsung 860 EVO SATA SSD for the dataset, plus 512 GB NVMe and 240 GB SATA SSDs |
| **OS** | Arch Linux |

<details>
<summary><b>How the comparisons were made</b></summary>

- Against NRD and DLSS RR, every denoiser received the same 1 spp frames at 1920 × 1080, with the same camera jitter and the jitter passed on in the form it expects. No upscaling was used.
- The error is the mean absolute difference from the 1,024 spp reference in log space, averaged over each clip.
- DLSS RR is NVIDIA's latest Ray Reconstruction model, DLSS 4.5 (Preset F), released in August 2026. It ran at native resolution from build 310.9.0.
- NRD is its RELAX denoiser, run on the combined lighting signal without hit distances and without a separate anti-aliasing pass. In these clips, DLSS RR ran without the optional specular motion vectors and hit distance, and its specular color input was estimated. A full game integration of either could look better, mainly in reflections.
- The Blender clips use Cycles frames at 1 spp, denoised afterwards. OIDN uses Blender's own high-quality settings and pixel filter, without jitter, because it works on single frames. DLSS RR gets the exact inputs Blender 5.3 prepares for its own viewport version, including specular color and reflection motion, at native resolution.
- Accuracy in Blender was measured on one frame per scene, as the average color difference from a 1,024 spp render. In Monster Under the Bed, SIRR's average difference is 8% lower, but both have the same PSNR, so we count it as level. The reference for the desk shadow used 512 spp.
- Shimmer is the average change between neighboring frames after undoing the camera motion.
- OIDN timing is the main filter alone, at 1920 × 1080. Its balanced mode takes 11.9 ms and its fast mode 7.6 ms, both at lower quality.
- Clips are compressed for the web. Click any clip for the video version.

</details>

## Credits

*Monster Under the Bed* by Metin Seven and *Classroom* by Christophe Seux, both from the [Blender demo files](https://www.blender.org/download/demo-files/). DLSS, NRD and GeForce are NVIDIA products. SIRR is an independent project and is not affiliated with NVIDIA, AMD, Intel or Blender.
