Lead Software Engineer at [YBVR](https://www.ybvr.com) in Madrid, where I lead a team of five
building Unity and native Android client apps for [Xtadium](https://www.meta.com/experiences/xtadium/),
the home for live sports on Meta Quest.

I've been working in XR since 2020, mostly on real-time 3D and immersive video: hand tracking,
shared anchors, mixed reality interaction with real-world geometry, multiplayer with PUN,
and 180°/360° live streaming up to 8K on mobile and standalone headsets.
 
On the side, I like picking apart the less-visible parts of the simulation stack, the bits
game engines usually paper over. Lately that's been IEEE HLA 1516e, distributed federations,
and flight dynamics.
 
---
 
### 🛰️ What's pinned
 
**[hla-simulator](https://github.com/RaulDiMont/hla-simulator)** - Distributed HLA federation
simulating an Airbus A320 on final approach into Madrid-Barajas, with a ground radar tracking it.
C++17, OpenRTI 0.10.0, JSBSim 1.2.5, CMake. Three federates (Aircraft, Radar, Monitor),
self-managed lifecycles, no shared state between them.
 
**[hla-unreal-visualizer](https://github.com/RaulDiMont/hla-unreal-visualizer)** - Unreal Engine 5.5
visualization client that subscribes to the above federation and drives the aircraft mesh
over real satellite terrain via Cesium for Unreal. Lock-free multithreading between the HLA
callback thread and Unreal's GameThread, WGS84 → Unreal world georeferencing, configurable
RTI address exposed through Project Settings.
 
Both together: a full HLA 1516e setup spanning WSL2 and Windows, four federates, real flight
dynamics on one side and real-time 3D on the other.
 
---
 
### 🔧 Tech I use day-to-day
 
**Engines & SDKs** - Unity, Unreal Engine, Android Studio, Meta Quest SDK, OpenXR
**Languages** - C#, C++, Kotlin, Java
**Platforms** - Meta Quest (standalone), native Android, Windows
**Networking** - Photon PUN, custom socket layers, HLA/OpenRTI
**Other** - Git, Jira, profiling/debugging in production XR builds
 
---
 
### 🎓 Teaching
 
I'm part of the [U-tad](https://u-tad.com/claustro/raul-diaz-monterde/) faculty, where I've
taught Unreal Engine and C++ workshops and mentored students through their own projects.
 
---
 
### 📫 Reach me
 
- LinkedIn → [in/raul-d-m](https://www.linkedin.com/in/raul-d-m/)
- U-tad faculty page → [u-tad.com/claustro/raul-diaz-monterde](https://u-tad.com/claustro/raul-diaz-monterde/)
