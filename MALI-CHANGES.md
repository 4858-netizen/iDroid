# iDroid Mali: experimental changes on top of commit 45d4d35

- Phones now try the existing reduced GPU floor (M2V_SMALL_FLOOR) when the full floor refuses
  the driver. It allows missing shaderOutputLayer and 512-thread compute workgroups. The
  translator refuses work needing either; nothing is emulated.
- Settings > Graphics mode: Automatic (apps on GPU, window server on CPU on a limited GPU),
  Experimental (everything on GPU), Processor only. Restart the app to apply.
- On a phone's reduced floor, iOS is no longer asked for more than 60 Hz.
- Installs beside the official app (package dev.idroid.mali, label "iDroid Mali").
- Separate from the official app at run time: panel port 27142, its own GPU and display
  sockets and log provider. No update offers.
- Apps-only mode keeps the CPU compositor's crash workaround (CA_DISABLE_ASYNCHRONOUS=1).
- The build no longer fails in a fork without git tags, and refuses to sign the mali branch
  with a throwaway key.

Tested: Gpu.java mode/fallback logic against stand-in Android classes and a fake GPU host;
syntax of Java and XML. NOT tested: compilation against Android, APK packaging, Vulkan,
rendering, shaders, any Mali hardware, performance.
