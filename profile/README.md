![materith — Find where the hardware slows the flow.](https://raw.githubusercontent.com/materith/.github/main/profile/banner.png)

## Controlled measurements of physical computing limits

Empirical research into how CPU topology, memory traffic, accelerators, power, and thermal limits bound real workloads on existing hardware.

Specifications only describe capability; every conclusion requires matched controls, explicit budgets, and reproducible measurements.

---

<details>
<summary>Tool reference</summary>

### Stage 1 · Memory pressure

Check how workload size affects the host before comparing accelerators.

| Product | CLI / Crate | What it does |
|---|---|---|
| [<img src="https://raw.githubusercontent.com/materith/.github/main/profile/avatars/memory.png" width="56" height="56" alt=""><br>**memory**](https://raw.githubusercontent.com/materith/.github/main/profile/banners/memory.png) | `memory` | Measure memory traffic and swap pressure as workloads grow. |

### Stage 2 · Accelerator studies

Trace where predictions run and how the host shares work with the GPU.

| Product | Research focus | What it does |
|---|---|---|
| [<img src="https://raw.githubusercontent.com/materith/.github/main/profile/avatars/npu.png" width="56" height="56" alt=""><br>**npu**](https://raw.githubusercontent.com/materith/.github/main/profile/banners/npu.png) | Apple Neural Engine | Check which predictions run on the Neural Engine and verify their outputs. |
| [<img src="https://raw.githubusercontent.com/materith/.github/main/profile/avatars/gpu.png" width="56" height="56" alt=""><br>**gpu**](https://raw.githubusercontent.com/materith/.github/main/profile/banners/gpu.png) | Metal | Study how Metal workloads divide time between the CPU and GPU. |

</details>

---

**Our projects** · [cr8ops](https://github.com/cr8ops) · [Apeiron Garden](https://github.com/apeiron-garden) · [Chrysopoet](https://github.com/chrysopoet) · [Materith](https://github.com/materith) · [Ordinith](https://github.com/ordinith)
