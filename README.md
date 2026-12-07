# 🎯 Awesome-Tactical-Industrial-Edge-AI

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Tactical & Industrial Edge AI Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## 🏭 Top Tactical & Industrial Edge AI Ecosystem

---

**Curated List of SaaS/Commercial Platforms & Open-Source GitHub Projects**

*Focused on Tactical Edge Inference, Industrial Computer Vision, Embedded TinyML, Edge Model Optimization, Robotics/ROS & Fleet Orchestration*

**Last updated: December 2026**

---

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Tactical & Industrial Edge AI**. These tools deploy, optimize, and orchestrate computer vision, sensor fusion, acoustic anomaly detection, and quantized language/vision models directly onto ruggedized edge hardware, drones, factory cameras, and disconnected tactical environments.

---

**Examples** include Palantir Edge AI, NVIDIA Jetson, Qualcomm AI Hub, Roboflow, Edge Impulse, Chooch AI, Sighthound, Ambarella, Hailo, and Latent AI (the category leaders).

---

**Open-source emphasis**: This section is heavily expanded with every major active project for ultra-fast edge inference runtimes, real-time object detection models, model quantization/compilation toolchains, edge NVR/vision pipelines, robotics middleware, and over-the-air (OTA) edge device orchestration — ideal for embedded AI engineers, robotics developers, defense/industrial technologists, and IoT architects.

---

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)
- [Support](#support)

---

## 📊 Sector Overview & Market Dynamics

The **Tactical & Industrial Edge AI** market is estimated at **$15–25B globally (2026)** and growing at ~25% CAGR, driven by defense modernization, Industry 4.0, and autonomous systems. The sector is **moderately concentrated** at the silicon/platform layer (NVIDIA, Qualcomm, Ambarella, Hailo dominate hardware; Palantir leads defense software) but **highly fragmented** at the application layer (100+ niche ISVs for vision, MLOps, robotics, OTA). No single winner-take-all; integration complexity favors best-of-breed stacks.

---

## 🏢 SaaS/Hosted Platforms

| Company | Product | Description | Pricing (Starting) | Free Tier Limit | Revenue / Valuation |
|---------|---------|-------------|---------------------|------------------|---------------------|
| **Palantir** | [Edge AI (MetaConstellation & AIP for Edge)](https://palantir.com) | Tactical and industrial edge AI platform orchestrating sensor data, satellite feeds, and quantized AI models on disconnected, low-bandwidth edge nodes. | ~$1M+/year (enterprise contracts) | No free tier; PoC engagements only | ~$2.2B revenue (2023) / ~$60B valuation |
| **NVIDIA** | [Jetson Platform (Isaac, Metropolis & TensorRT)](https://nvidia.com) | Industry-leading edge AI hardware and software stack powering autonomous robotics, industrial vision, and generative AI on Jetson Orin/Thor modules. | Hardware: $499 (Orin Nano) – $12,999 (AGX Orin); SW: Free (JetPack) | Free JetPack SDK; hardware purchase required | ~$60.9B revenue (FY2024) / ~$3.2T valuation |
| **Qualcomm** | [AI Hub](https://qualcomm.com) | Cloud-hosted model optimization and validation platform enabling developers to quantize, compile, and benchmark AI models on Snapdragon and Qualcomm edge devices. | Free tier available; Enterprise: custom | Free: 100 model compilations/month, 50 benchmark runs | ~$35.8B revenue (FY2024) / ~$180B valuation |
| **Roboflow** | [Computer Vision Platform](https://roboflow.com) | End-to-end computer vision platform offering dataset annotation, synthetic data generation, model training, and one-click edge deployment (Jetson, OAK, Raspberry Pi). | $249/mo (Starter); $999/mo (Growth) | Free: 3,000 images, 10 trainings/mo, public projects only | ~$20M ARR (est.) / ~$100M valuation (Series B) |
| **Edge Impulse** | [Embedded ML Platform](https://edgeimpulse.com) | Leading embedded ML and TinyML development platform for collecting sensor/audio/vision data, training quantized models, and deploying C++ libraries to MCUs and edge NPUs. | $29/mo (Developer); $499/mo (Professional) | Free: 2,000 min training/mo, 4GB data, public projects | ~$15M ARR (est.) / ~$80M valuation |
| **Chooch AI** | [Edge Computer Vision](https://chooch.com) | Enterprise edge computer vision platform delivering real-time visual defect detection, workplace safety monitoring, and geospatial analytics at the edge. | ~$50K–$200K/year (enterprise) | No free tier; 30-day trial with limits | ~$30M ARR (est.) / ~$200M valuation |
| **Sighthound** | [Video Analytics](https://sighthound.com) | Edge-ready computer vision and video analytics platform specializing in real-time object recognition, ANPR/ALPR, and redaction on embedded hardware. | $49/mo/camera (Cloud); Enterprise: custom | Free: 1 camera, 7-day retention, basic analytics | ~$10M ARR (est.) / Private |
| **Ambarella** | [Cooper Developer Platform](https://ambarella.com) | Low-power edge AI vision silicon and software SDK ecosystem engineered for autonomous vehicles, industrial robotics, and smart security cameras. | Hardware: $50–$200/chip (volume); SDK: Free | Free SDK; hardware purchase required | ~$300M revenue (FY2024) / ~$7B valuation |
| **Hailo** | [AI Software Suite](https://hailo.ai) | High-efficiency edge AI processor and model zoo/compiler ecosystem delivering data-center-class deep learning inference at ultra-low power budgets. | Hardware: ~$30–$80/module (volume); SW: Free | Free SW tools; hardware purchase required | ~$50M revenue (est.) / ~$1.2B valuation |
| **Latent AI** | [LEIP Platform](https://latentai.com) | Adaptive edge AI optimization and MLOps platform enabling rapid model quantization, hardware-aware compilation, and secure over-the-air updates in tactical environments. | ~$100K–$500K/year (enterprise) | No free tier; 30-day trial | ~$10M ARR (est.) / ~$50M valuation |

> **Note**: Pricing and valuation figures are estimates based on public sources, press releases, and industry reports as of 2026. Enterprise contracts are often negotiated privately.

---

## 🌟 Open-Source GitHub Projects

| Repo | GitHub_Stars | Description |
|------|-------|-------------|
| [ONNX Runtime](https://github.com/microsoft/onnxruntime) | [![Stars](https://img.shields.io/github/stars/microsoft/onnxruntime?style=social&color=white)](https://github.com/microsoft/onnxruntime/stargazers) | Cross-platform, high-performance open-source inference engine accelerating ONNX models across edge CPUs, GPUs, and NPUs (TensorRT, OpenVINO, CoreML, QNN). |
| [OpenVINO](https://github.com/openvinotoolkit/openvino) | [![Stars](https://img.shields.io/github/stars/openvinotoolkit/openvino?style=social&color=white)](https://github.com/openvinotoolkit/openvino/stargazers) | Open-source toolkit by Intel for optimizing, quantizing, and deploying deep learning models across edge CPUs, integrated GPUs, and VPUs/NPUs with minimal latency. |
| [ExecuTorch (PyTorch Edge)](https://github.com/pytorch/executorch) | [![Stars](https://img.shields.io/github/stars/pytorch/executorch?style=social&color=white)](https://github.com/pytorch/executorch/stargazers) | Official PyTorch end-to-end solution enabling portable, low-footprint on-device inference across mobile, embedded Linux, and microcontrollers. |
| [LiteRT (formerly TensorFlow Lite)](https://github.com/google-ai-edge/litert) | [![Stars](https://img.shields.io/github/stars/google-ai-edge/litert?style=social&color=white)](https://github.com/google-ai-edge/litert/stargazers) | Google's lightweight open-source runtime for executing quantized neural networks on mobile, embedded Linux, and edge accelerators with hardware delegation. |
| [Apache TVM](https://github.com/apache/tvm) | [![Stars](https://img.shields.io/github/stars/apache/tvm?style=social&color=white)](https://github.com/apache/tvm/stargazers) | Open-source machine learning compiler framework that optimizes and compiles deep learning models for diverse edge CPUs, GPUs, FPGAs, and custom AI accelerators. |
| [ncnn](https://github.com/Tencent/ncnn) | [![Stars](https://img.shields.io/github/stars/Tencent/ncnn?style=social&color=white)](https://github.com/Tencent/ncnn/stargazers) | Ultra-fast, zero-dependency neural network inference framework written in C++ and optimized specifically for ARM mobile and embedded edge processors. |
| [MNN](https://github.com/alibaba/MNN) | [![Stars](https://img.shields.io/github/stars/alibaba/MNN?style=social&color=white)](https://github.com/alibaba/MNN/stargazers) | Lightweight, high-performance deep learning inference engine supporting hybrid CPU/GPU/NPU execution on embedded IoT and edge devices. |
| [llama.cpp](https://github.com/ggerganov/llama.cpp) | [![Stars](https://img.shields.io/github/stars/ggerganov/llama.cpp?style=social&color=white)](https://github.com/ggerganov/llama.cpp/stargazers) | Foundational open-source C/C++ inference engine enabling quantized LLMs and Multimodal Vision-Language Models (VLMs) to run offline on disconnected edge hardware. |
| [Ollama](https://github.com/ollama/ollama) | [![Stars](https://img.shields.io/github/stars/ollama/ollama?style=social&color=white)](https://github.com/ollama/ollama/stargazers) | Developer-friendly open-source runtime for packaging and serving local quantized LLMs and vision models on ruggedized edge servers and NVIDIA Jetson devices. |
| [Ultralytics YOLO (YOLOv8 / YOLO11)](https://github.com/ultralytics/ultralytics) | [![Stars](https://img.shields.io/github/stars/ultralytics/ultralytics?style=social&color=white)](https://github.com/ultralytics/ultralytics/stargazers) | Industry-standard open-source real-time computer vision models for object detection, segmentation, pose estimation, and tracking with seamless TensorRT/ONNX export. |
| [Frigate NVR](https://github.com/blakeblackshear/frigate) | [![Stars](https://img.shields.io/github/stars/blakeblackshear/frigate?style=social&color=white)](https://github.com/blakeblackshear/frigate/stargazers) | Open-source Network Video Recorder built around real-time local AI object detection on Coral Edge TPU, Hailo, OpenVINO, and NVIDIA Jetson hardware. |
| [Supervision (Roboflow)](https://github.com/roboflow/supervision) | [![Stars](https://img.shields.io/github/stars/roboflow/supervision?style=social&color=white)](https://github.com/roboflow/supervision/stargazers) | Open-source Python computer vision utilities library providing reusable object trackers, zone counters, annotators, and dataset tools for edge vision pipelines. |
| [GStreamer](https://github.com/GStreamer/gstreamer) | [![Stars](https://img.shields.io/github/stars/GStreamer/gstreamer?style=social&color=white)](https://github.com/GStreamer/gstreamer/stargazers) | Foundational open-source multimedia framework powering low-latency hardware-accelerated video ingestion, RTSP streaming, and edge AI inference pipelines (DeepStream). |
| [ROS 2 (Robot Operating System 2)](https://github.com/ros2/ros2) | [![Stars](https://img.shields.io/github/stars/ros2/ros2?style=social&color=white)](https://github.com/ros2/ros2/stargazers) | Standard open-source middleware and robotics framework enabling real-time sensor fusion, autonomous navigation, and distributed edge AI on drones and UGVs. |
| [PX4 Autopilot](https://github.com/PX4/PX4-Autopilot) | [![Stars](https://img.shields.io/github/stars/PX4/PX4-Autopilot?style=social&color=white)](https://github.com/PX4/PX4-Autopilot/stargazers) | Leading open-source flight control software for autonomous drones and unmanned vehicles integrating tightly with companion edge AI computers via MAVLink/ROS 2. |
| [K3s](https://github.com/k3s-io/k3s) | [![Stars](https://img.shields.io/github/stars/k3s-io/k3s?style=social&color=white)](https://github.com/k3s-io/k3s/stargazers) | Lightweight, CNCF-certified Kubernetes distribution engineered for resource-constrained edge nodes, factory servers, and tactical remote clusters. |
| [KubeEdge](https://github.com/kubeedge/kubeedge) | [![Stars](https://img.shields.io/github/stars/kubeedge/kubeedge?style=social&color=white)](https://github.com/kubeedge/kubeedge/stargazers) | CNCF graduated open-source system extending containerized orchestration to edge hosts with offline autonomy, device twins, and low-bandwidth sync. |
| [Eclipse ioFog](https://github.com/eclipse-iofog/iofog) | [![Stars](https://img.shields.io/github/stars/eclipse-iofog/iofog?style=social&color=white)](https://github.com/eclipse-iofog/iofog/stargazers) | Open-source edge computing platform for deploying, orchestrating, and securely updating containerized AI microservices across distributed industrial hardware. |
| [EdgeX Foundry](https://github.com/edgexfoundry/edgex-go) | [![Stars](https://img.shields.io/github/stars/edgexfoundry/edgex-go?style=social&color=white)](https://github.com/edgexfoundry/edgex-go/stargazers) | Linux Foundation vendor-neutral open-source IoT edge framework connecting industrial PLC/sensor protocols (Modbus, OPC-UA, MQTT) to local AI analytics. |
| [Label Studio](https://github.com/HumanSignal/label-studio) | [![Stars](https://img.shields.io/github/stars/HumanSignal/label-studio?style=social&color=white)](https://github.com/HumanSignal/label-studio/stargazers) | Open-source multi-modal data labeling platform for annotating imagery, video, LiDAR, audio, and sensor time-series datasets to train edge AI models. |

### 📦 Additional Strong Open-Source Options

| Repo | GitHub_Stars | Description |
|------|-------|-------------|
| [MediaPipe](https://github.com/google-ai-edge/mediapipe) | [![Stars](https://img.shields.io/github/stars/google-ai-edge/mediapipe?style=social&color=white)](https://github.com/google-ai-edge/mediapipe/stargazers) | Cross-platform, real-time on-device vision, audio, and gesture perception pipelines. |
| [Whisper.cpp](https://github.com/ggerganov/whisper.cpp) | [![Stars](https://img.shields.io/github/stars/ggerganov/whisper.cpp?style=social&color=white)](https://github.com/ggerganov/whisper.cpp/stargazers) | Offline, low-footprint C/C++ automatic speech recognition and tactical voice command transcription at the edge. |
| [Mender](https://github.com/mendersoftware/mender) | [![Stars](https://img.shields.io/github/stars/mendersoftware/mender?style=social&color=white)](https://github.com/mendersoftware/mender/stargazers) | Secure, robust over-the-air (OTA) OS and container software updates across fleets of remote Linux edge devices. |
| [TinyML / TensorFlow Lite Micro (`tflite-micro`)](https://github.com/tensorflow/tflite-micro) | [![Stars](https://img.shields.io/github/stars/tensorflow/tflite-micro?style=social&color=white)](https://github.com/tensorflow/tflite-micro/stargazers) | Running ultra-low-power anomaly detection and keyword spotting directly on bare-metal microcontrollers. |
| [BentoML](https://github.com/bentoml/BentoML) | [![Stars](https://img.shields.io/github/stars/bentoml/BentoML?style=social&color=white)](https://github.com/bentoml/BentoML/stargazers) | Packaging quantized models and pre/post-processing logic into portable OCI containers for edge deployment. |
| [DeepStream SDK](https://github.com/NVIDIA-AI-IOT/deepstream_reference_apps) | [![Stars](https://img.shields.io/github/stars/NVIDIA-AI-IOT/deepstream_reference_apps?style=social&color=white)](https://github.com/NVIDIA-AI-IOT/deepstream_reference_apps/stargazers) | NVIDIA's hardware-accelerated video analytics SDK for building edge AI vision pipelines on Jetson. |
| [YOLO-NAS](https://github.com/Deci-AI/super-gradients) | [![Stars](https://img.shields.io/github/stars/Deci-AI/super-gradients?style=social&color=white)](https://github.com/Deci-AI/super-gradients/stargazers) | Deci's object detection models optimized for edge deployment with quantization-aware training. |
| [RT-DETR](https://github.com/lyuwenyu/RT-DETR) | [![Stars](https://img.shields.io/github/stars/lyuwenyu/RT-DETR?style=social&color=white)](https://github.com/lyuwenyu/RT-DETR/stargazers) | Real-time detection transformer optimized for edge GPUs with TensorRT support. |
| [FastSAM](https://github.com/CASIA-IVA-Lab/FastSAM) | [![Stars](https://img.shields.io/github/stars/CASIA-IVA-Lab/FastSAM?style=social&color=white)](https://github.com/CASIA-IVA-Lab/FastSAM/stargazers) | Fast segment anything model for real-time edge instance segmentation. |
| [EdgeGallery](https://github.com/EdgeGallery/EdgeGallery) | [![Stars](https://img.shields.io/github/stars/EdgeGallery/EdgeGallery?style=social&color=white)](https://github.com/EdgeGallery/EdgeGallery/stargazers) | Linux Foundation edge computing platform for multi-access edge orchestration and AI workload management. |

---

**Frameworks for building custom systems**: Combine **Label Studio + Ultralytics YOLO** (dataset curation & vision training), **ONNX Runtime / OpenVINO / llama.cpp** (quantized edge inference), **EdgeX Foundry + ROS 2** (industrial protocol & robotics sensor integration), and **K3s + Mender** (disconnected container orchestration & OTA fleet updates) for a complete open-source Tactical & Industrial Edge AI stack.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

---

## ⚠️ Disclaimer

This list is curated for informational purposes only. Inclusion does not imply endorsement. Pricing, features, and valuation figures are estimates and may change. Always verify with official sources before making procurement decisions.

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Tactical-Industrial-Edge-AI&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Tactical-Industrial-Edge-AI&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Tactical-Industrial-Edge-AI&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Tactical-Industrial-Edge-AI&type=date&legend=top-left)

---

## ❤️ Support

Thank you for checking out this Awesome list! If you find it useful, please consider:

- ⭐ **Star** this repository
- 🍴 **Fork** it for your own curation
- 📢 **Share** with your network
- ☕ [Buy me a coffee / Sponsor](https://github.com/sponsors/ishandutta2007) to support ongoing maintenance

Your support keeps this list growing and up-to-date!

---
