<h1 align="center">Hi, I'm Jonathan 👋</h1>

<p align="center"><b>Data-efficient AI for physical systems.</b><br>
I build generative models that predict how RF and wireless hardware behaves from a handful of measurements, along with the low-cost prototypes that cut measurement cost.<br>
I also work on sign language processing and LLM evaluation.</p>

<p align="center">
PhD candidate in ECE, Baylor University · graduating August 2027 · ex-Apple, Army Research Lab<br>
<b>Seeking research scientist, applied scientist, and ML roles where learning from limited data matters, especially AI for hardware and physical systems</b> · open to relocation anywhere in the U.S.<br>
<a href="mailto:jonathan_swindell1@baylor.edu">Email</a> ·
<a href="https://cv.jonathanswindell.com">CV</a> ·
<a href="https://scholar.google.com/citations?user=OVk4Bn8AAAAJ">Google Scholar</a> ·
<a href="https://www.linkedin.com/in/jonathan-swindell/">LinkedIn</a>
</p>

## At a glance

- 🧠 **Generative models from sparse data:** my first-author IEEE TMTT paper uses a multidimensional GAN to predict an unknown amplifier's optimal load impedance (its best-performing setting) at 32 input power levels from only **32 measurements**, with mean output-power error **below 0.5 dB**.
- 🔧 **Low-cost hardware:** a ~$100 passive load-pull system that pairs ML extrapolation with a low-cost switched impedance network instead of an expensive tuner (patent application filed).
- 🍎 **Hardware algorithms at Apple:** developed a sensing algorithm that cut false positives by **30%**.
- 🪖 **Army Research Lab:** began a reconfigurable phased-array testbed that led to papers at AP-S/URSI 2026 and ARRAY 2026.
- 📄 **4 journal and 10+ conference papers**, multiple patent applications, and a **$26K grant as co-PI**.
- 🌍 **Beyond hardware:**
  - **LLM evaluation:** contributed to benchmark creation and analysis for CulturalRiddles, a multicultural LLM reasoning benchmark with Cohere Labs (MRL Workshop, EMNLP 2026; journal extension under review).
  - **Sign language:** I lead a research agenda on privacy-preserving pose representations for low-resource sign languages, funded by the grant I wrote.

<table>
<tr>
<td width="50%"><img src="assets/loadpull-bench.png" alt="Load-pull measurement bench with a low-cost switch tuner beside a conventional Maury tuner"></td>
<td width="50%"><img src="assets/array-testbed.png" alt="Outdoor phased-array testbed with RFSoC, turntable, VNA, horn antenna, and spectrum analyzer"></td>
</tr>
<tr>
<td><sub>Where the models meet real data: a ~$100 low-cost switch tuner on the same bench as a conventional Maury tuner.</sub></td>
<td><sub>Reconfigurable phased-array testbed (RFSoC, turntable, horn antenna, VNA, spectrum analyzer).</sub></td>
</tr>
</table>

## Featured work

| Project | ML focus | Links |
|---|---|---|
| **Load-pull extrapolation with GANs** | Generative modeling from sparse measurements; predicts full device behavior from a few samples | [IEEE TMTT 2025](https://ieeexplore.ieee.org/abstract/document/11146482) |
| **~$100 load-pull system** | ML extrapolation paired with a low-cost switched impedance network, replacing expensive tuner setups | EuMC 2026 <!-- TODO: link once published on IEEE Xplore: [EuMC 2026]([EUMC_LINK]) --> |
| **CulturalRiddles** | LLM evaluation: a multicultural reasoning benchmark; I contributed to benchmark creation and analysis | [arXiv](https://arxiv.org/abs/2610.29968) · [Code](https://github.com/Cohere-Labs-Community/CulturalRiddles) |
| **Interference assessment with regression** | Regression models for spectrum interference assessment | [Paper](https://ieeexplore.ieee.org/abstract/document/10619025) · [Code](https://github.com/carsonslater/Assessing-Interference-with-Regression-Analysis-Techniques) |

## Selected publications

- **J. E. Swindell** et al., "Multidimensional load-pull extrapolation of unknown devices using generative adversarial networks," *IEEE Trans. Microw. Theory Techn.*, 2025.
- M. C. Nguyen et al. (incl. **J. E. Swindell**), "CulturalRiddles: A Multicultural Benchmark of Riddles," MRL Workshop at EMNLP 2026; journal extension under review. [arXiv:2610.29968](https://arxiv.org/abs/2610.29968)
- **J. E. Swindell** et al., "Fast, low-cost passive load-pull measurements using AI load-pull extrapolation and switched impedance network," *European Microwave Conference (EuMC)*, 2026.
- A. C. Goad, **J. E. Swindell** et al., "Bring your own code: A simulation framework to harness optimization, artificial intelligence, and automation techniques for microwave design," *IEEE Microwave Magazine*.
- **J. E. Swindell** et al., "Implementation of a directional modulation testbed for reconfigurable transmitters for spatially agile MIMO systems," *IEEE AP-S/URSI*, 2026. [arXiv](https://arxiv.org/abs/2602.12452)
- **J. E. Swindell** et al., "Non-invasive active element pattern measurement for fully digital phased arrays," *IEEE ARRAY*, 2026.

Full list on [Google Scholar](https://scholar.google.com/citations?user=OVk4Bn8AAAAJ).

**ML:** TensorFlow, generative adversarial networks, Bayesian optimization, time series analysis, LLMs · **Hardware and lab:** load-pull, phased arrays, RFSoC/FPGA, vector network and spectrum analyzers, ADS

<details>
<summary><b>🎮 Side quests</b></summary>

- Senior design: GPS-denied multi-sensor fusion localization system
  - Dead-reckoning subsystem with Python logger and ROS controls ([code](https://github.com/JonathanSwindell/Dead-Reckoning-Subsystem-for-a-Multi-Sensor-Fusion-Localization-System-))
  - Android GPS Bluetooth broadcast ([code](https://github.com/JonathanSwindell/Android-GPS-Location-Bluetooth-Broadcast))
  - Map visualization comparison tool ([code](https://github.com/JonathanSwindell/Localization-Systems-Visual-Comparison-Tool))
- Undergraduate honors thesis: real-time wearable bioimpedance monitoring of lower-leg edema (94% activity-state classification accuracy) ([thesis](https://louis.uah.edu/cgi/viewcontent.cgi?article=1837&context=honors-capstones))
- 🚀 B.S. in Computer Engineering, The University of Alabama in Huntsville, 2023. Proudly from rocket city ([Huntsville, AL](https://www.huntsville.org/blog/list/post/how-huntsville-al-earned-the-name-rocket-city/)). Go Chargers!

</details>
