We have Fetch-2, an early prototype robot.

Type| Part
-----|--
CPU        | [i5-4570s](https://ark.intel.com/content/www/us/en/ark/products/75044/intel-core-i5-4570s-processor-6m-cache-up-to-3-60-ghz.html) 2.90Ghz x4
Motherboard| [Z97I AC](https://www.msi.com/Motherboard/support/Z97I-AC)
RAM        | 2x 8GB DDR3 1600Mhz
Storage    | 1TB 860 EVO Samsung SSD
Camera     | [Primesense Carmine 1.09](http://xtionprolive.com/primesense-carmine-1.09)
Microphone | None


### Recommended upgrade path
 [Aaeon H310-A1](https://www.aaeon.com/en/p/mini-itx-motherboards-mix-h310a1), [Intel i7 9700k](https://cpu.userbenchmark.com/Compare/Intel-Core-i7-9700K-vs-Intel-Core-i5-4570S/4030vsm5965), [32GB RAM](https://www.newegg.com/g-skill-32gb-288-pin-ddr4-sdram/p/N82E16820232418). We've heard that 8th/9th i5's had issues on testing with the platform, but i7's have run without thermal issues.

[Intel D415](https://store.intelrealsense.com/buy-intel-realsense-depth-camera-d415.html) (see [comparison table](https://www.intelrealsense.com/which-device-is-right-for-you/)). The commercial platforms run two D435's in the base near the laser primarily for obstacle avoidance, but we'd be interested in the more accurate point cloud for manipulation. We'll have to check registration quality, as that'll be important for localizing 2D detections. 

There is no good way to route the camera cable. Recommendation was to route at 2-3M cable outside the chassis and tape it down with the expectation that it'll break every 6-12 months. USB3 cables can't handle the flex of routing through the neck joint. May be easier if we expose USB3 IO on the existing panel near the power button.

[ReSpeaker Microphone Array](https://github.com/furushchev/respeaker_ros) can work with existing IO on the head.

Adding a [Jetson device](https://developer.nvidia.com/buy-jetson) may be difficult because all power rails except those used by the main computer are shut off on e-stop.