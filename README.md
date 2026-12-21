<img align="right" width="56" height="56" src="assets/brand-mark.svg" alt="NvpwrControl logo">

# NvpwrControl

### NvpwrControl Pro — Official GPU Power & Performance Control Software by LevinAI

**NvpwrControl is the original Windows GPU tuning project by LevinAI.** This repository is its official development and public release archive, dating back to September 2026. NvpwrControl Pro is the current commercial edition for compatible NVIDIA GeForce RTX 20, 30, 40 and 50 Series laptops and supported desktops. Available power, clock and telemetry controls depend on the system and driver.

[![Official NvpwrControl website](https://img.shields.io/badge/OFFICIAL_WEBSITE-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](https://nvpwrcontrol-website.covcemmark.workers.dev/)
[![GET NVPWRCONTROL PRO](https://img.shields.io/badge/GET_NVPWRCONTROL_PRO-247047?style=for-the-badge)](https://nvpwrcontrol-website.covcemmark.workers.dev/purchase/)
[![JOIN OFFICIAL DISCORD](https://img.shields.io/badge/JOIN_OFFICIAL_DISCORD-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/4zUyDngZ8S)
[![LATEST UPDATES](https://img.shields.io/badge/LATEST_UPDATES-363D48?style=for-the-badge)](https://discord.com/channels/1554079655970218046/1554106650175213629)

> [!CAUTION]
> **OFFICIAL NVPWRCONTROL — IMPORTANT CUSTOMER NOTICE**
>
> LevinAI created the original NvpwrControl and maintains NvpwrControl Pro. The third-party fork and `www.nvpwrcontrol.site` are separate from the official product. Purchase NvpwrControl Pro through the [official website](https://nvpwrcontrol-website.covcemmark.workers.dev/).
>
> [Read the official statement](OFFICIAL_STATEMENT.md)
>
> **[Read the correspondence history and view the screenshots](docs/project-history/CORRESPONDENCE.md)**

<details>
<summary><strong>Selective Presentation of Our Commercial Relationship and Subsequent Negotiations</strong></summary>

In his [GitHub repository](https://github.com/timmyy123/nvidia-power-control), Timmy presents our December negotiations in a manner that, in my view, creates a misleading impression of who initiated discussions about continuing our commercial relationship.

His account omits several important circumstances that are documented in our correspondence.

First, Timmy was the person who originally proposed a 50/50 commercial arrangement on October 12, 2026, after receiving free access to my software and requesting permission to sell it.

Despite the arrangement he personally proposed, I have not received a single payment representing my agreed share of the proceeds from his sales.

Furthermore, during our December discussions, Timmy himself repeatedly proposed different commercial solutions. He emphasized the value of the marketing infrastructure he had developed around NvpwrControl, expressed concern about losing that work, and explicitly stated that he needed money.

His proposals included:

- Transferring the website and commercial infrastructure to me for $2,000.
- Continuing independent sales for a total period of six months before transferring the infrastructure.
- Redirecting his domain to my website.
- Establishing a new revenue-sharing arrangement.

Only after these proposals did I attempt to find a possible constructive resolution to the conflict.

My proposal was hypothetical and concerned potential future cooperation under revised conditions, including the termination of his independent sales. I also sought to resolve the outstanding financial obligations arising from the original 50/50 arrangement that Timmy himself had proposed.

**My attempt to resolve the conflict should not be interpreted as an unconditional renewal of his previous permission to sell my software.**

Ultimately, no new agreement was reached. I received no payment under the original commercial arrangement, and Timmy subsequently blocked me on Discord.

Based on my personal experience, I no longer consider Timmy to be a reliable commercial partner, and I would not enter into another business arrangement with him.

My concerns are based on the history of our commercial relationship, the absence of payments, our subsequent negotiations, and what I consider a selective presentation of those events in his public repository.

For this reason, I am providing the complete available correspondence history, rather than selectively publishing only messages that are favourable to my position.

I encourage every reader, particularly anyone considering a commercial partnership with Timmy, to carefully examine the documented history and draw their own conclusions regarding his reliability, the fulfilment of his commitments, and the accuracy of his public statements.

I do not ask anyone to accept my conclusions without examining the evidence. The correspondence includes my original permission, the commercial terms he proposed, our subsequent disagreements, my withdrawal of permission, and the unsuccessful attempts to resolve the conflict.

**Every reader has the right to examine the full context and independently decide whose account of these events is supported by the evidence.**

Repository containing Timmy's public statements:\
[https://github.com/timmyy123/nvidia-power-control](https://github.com/timmyy123/nvidia-power-control)

</details>

**Current release notes · [NvpwrControl Pro C98](https://github.com/LevinAi-arch/Nvpwrcontrol/releases/tag/C98)**

[Downloads and updates](https://nvpwrcontrol-website.covcemmark.workers.dev/docs/#download-and-updates) · [Compatibility](https://nvpwrcontrol-website.covcemmark.workers.dev/compatibility/) · [3DMark results](https://nvpwrcontrol-website.covcemmark.workers.dev/benchmarks/) · [Public releases](https://github.com/LevinAi-arch/Nvpwrcontrol/releases) · [Support](https://nvpwrcontrol-website.covcemmark.workers.dev/support/)

NvpwrControl Pro is an advanced Windows software solution designed to unlock extended NVIDIA GPU power management, performance tuning, electrical control and hardware diagnostics capabilities.

Built for enthusiasts and advanced users who want greater control over their NVIDIA GeForce RTX graphics hardware.

![NvpwrControl by LevinAI for NVIDIA GeForce RTX laptop and desktop GPUs](assets/brand-banner.jpg)

[Current Features](#current-features) · [GPU Compatibility](#supported-gpus--extended-power-limits) · [Control Ranges](#advanced-control-capabilities) · [Get Pro](#get-nvpwrcontrol-pro) · [Releases & Updates](#releases--updates)

## Current Features

| Area | Capabilities |
| --- | --- |
| **Advanced GPU power management** | Set runtime TGP and extended power limits beyond factory targets on compatible GPUs. Adjust Board BASE and MAX independently where available, with user-mode tuning and support for persistent power settings. |
| **Platform power management** | Configure Platform Power Control (PCF), total platform power and overhead. Manage the shared CPU and GPU budget, adjust native boost targets, and read NVIDIA Dynamic Boost limits on compatible laptops. |
| **Electrical control** | Adjust NVVDD and MSVDD current limits and Board Input Current where exposed. Configure supported voltage demand, MSVDD voltage offsets and voltage ceilings. |
| **GPU performance tuning** | Adjust GPU core and memory clock offsets and use the extended VRAM offset range on compatible configurations. Preview and apply performance presets for the detected GPU. |
| **Hardware diagnostics** | Detect and select GPUs, identify the NVIDIA driver and VBIOS, and discover the controls available on the system. Monitor power limits, board power, temperatures and clocks in real time. Verify settings with readback and export diagnostic logs or support JSON. |
| **Configuration & recovery** | Validate changes before applying them. Save and load profiles, manage startup settings, and restore settings from independent snapshots or reset to the detected baseline. Hardware-dependent checks govern which controls are available. |
| **Windows interface** | Manage power, current, VRAM tuning, telemetry and diagnostics from a compact control panel with customizable themes. |

### What Makes NvpwrControl Different?

NvpwrControl Pro goes beyond traditional GPU overclocking by providing advanced control over GPU power limits, platform power allocation, electrical parameters and hardware-dependent performance configurations. Integrated telemetry shows the requested limit, the active limit and measured GPU draw so you can review each result in the same workspace.

### Interface

![NvpwrControl power, current and VRAM controls on a GeForce RTX 5070 Ti Laptop GPU](assets/interface.webp)

*LevinAI product screenshot on a GeForce RTX 5070 Ti Laptop GPU.*

## Supported GPUs & Extended Power Limits

NvpwrControl Pro supports configurations across GeForce RTX 20, 30, 40 and 50 Series laptop and desktop GPUs. Feature availability may vary depending on GPU architecture, hardware configuration, firmware and NVIDIA driver version.

### Laptop GPUs

The factory column shows NVIDIA’s published GPU subsystem power range, where available. OEM targets can also include Dynamic Boost. C98 profile spans show the built-in profile baseline and the software ceiling. The active range is resolved on each system.

| GPU Model | Standard TGP Range | Extended Configurable Power Limit | Maximum Configurable TGP | Architecture |
| --- | ---: | --- | --- | --- |
| RTX 5050 Laptop | 35–100 W | 115–400 W profile span | Up to 400 W | Blackwell |
| RTX 5060 Laptop | 45–100 W | 115–400 W profile span | Up to 400 W | Blackwell |
| RTX 5070 Laptop | 50–100 W | 115–400 W profile span | Up to 400 W | Blackwell |
| RTX 5070 Ti Laptop | 60–115 W | 140–400 W profile span | Up to 400 W | Blackwell |
| RTX 5080 Laptop | 80–150 W | 175–400 W profile span | Up to 400 W | Blackwell |
| RTX 5090 Laptop | 95–150 W | 175–400 W profile span | Up to 400 W | Blackwell |
| RTX 4050 Laptop | 35–115 W | Hardware-resolved | System-specific | Ada Lovelace |
| RTX 4060 Laptop | 35–115 W | Hardware-resolved | System-specific | Ada Lovelace |
| RTX 4070 Laptop | 35–115 W | Hardware-resolved | System-specific | Ada Lovelace |
| RTX 4080 Laptop | 60–150 W | Hardware-resolved | System-specific | Ada Lovelace |
| RTX 4090 Laptop | 80–150 W | Hardware-resolved | System-specific | Ada Lovelace |

<details>
<summary>RTX 20 and 30 Series laptop models</summary>

| GPU Model | Standard TGP Range | Extended Configurable Power Limit | Maximum Configurable TGP | Architecture |
| --- | ---: | --- | --- | --- |
| RTX 2050 Laptop | OEM-specific | Hardware-resolved | System-specific | Ampere |
| RTX 2060 Laptop | OEM-specific | Hardware-resolved | System-specific | Turing |
| RTX 2070 Laptop | OEM-specific | Hardware-resolved | System-specific | Turing |
| RTX 2070 SUPER Laptop | OEM-specific | Hardware-resolved | System-specific | Turing |
| RTX 2080 Laptop | OEM-specific | Hardware-resolved | System-specific | Turing |
| RTX 2080 SUPER Laptop | OEM-specific | Hardware-resolved | System-specific | Turing |
| RTX 3050 Laptop | 35–80 W | Hardware-resolved | System-specific | Ampere |
| RTX 3050 A Laptop | 35–50 W | Hardware-resolved | System-specific | Ada Lovelace |
| RTX 3050 Ti Laptop | 35–80 W | Hardware-resolved | System-specific | Ampere |
| RTX 3060 Laptop | 60–115 W | Hardware-resolved | System-specific | Ampere |
| RTX 3070 Laptop | 80–125 W | Hardware-resolved | System-specific | Ampere |
| RTX 3070 Ti Laptop | 80–125 W | Hardware-resolved | System-specific | Ampere |
| RTX 3080 Laptop | 80–150 W | Hardware-resolved | System-specific | Ampere |
| RTX 3080 Ti Laptop | 80–150 W | Hardware-resolved | System-specific | Ampere |

</details>

Factory reference ranges are documented by NVIDIA. [RTX 40 and 50 laptop specifications](https://www.nvidia.com/en-us/geforce/laptops/compare/) · [RTX 30 laptop specifications](https://www.nvidia.com/en-in/geforce/laptops/compare/30-series/).

### Desktop GPUs

Desktop cards use board-specific power ranges. C98 reads the available tuning range for the detected board, VBIOS and driver. NVIDIA reference card power is shown where published. [Official compatibility guide](https://nvpwrcontrol-website.covcemmark.workers.dev/compatibility/).

<details>
<summary>RTX 20, 30, 40 and 50 Series desktop models</summary>

| GPU Model | Standard TGP Range | Extended Configurable Power Limit | Maximum Configurable TGP | Architecture |
| --- | ---: | --- | --- | --- |
| RTX 2060 | 160–185 W | Board-resolved | Board-specific | Turing |
| RTX 2060 SUPER | 175 W | Board-resolved | Board-specific | Turing |
| RTX 2070 | 185 W | Board-resolved | Board-specific | Turing |
| RTX 2070 SUPER | 215 W | Board-resolved | Board-specific | Turing |
| RTX 2080 | 225 W | Board-resolved | Board-specific | Turing |
| RTX 2080 SUPER | 250 W | Board-resolved | Board-specific | Turing |
| RTX 2080 Ti | 260 W | Board-resolved | Board-specific | Turing |
| RTX 3050 | 70–130 W | Board-resolved | Board-specific | Ampere |
| RTX 3060 | 170 W | Board-resolved | Board-specific | Ampere |
| RTX 3060 Ti | 200 W | Board-resolved | Board-specific | Ampere |
| RTX 3070 | 220 W | Board-resolved | Board-specific | Ampere |
| RTX 3070 Ti | 290 W | Board-resolved | Board-specific | Ampere |
| RTX 3080 | 320–350 W | Board-resolved | Board-specific | Ampere |
| RTX 3080 Ti | 350 W | Board-resolved | Board-specific | Ampere |
| RTX 3090 | 350 W | Board-resolved | Board-specific | Ampere |
| RTX 3090 Ti | 450 W | Board-resolved | Board-specific | Ampere |
| RTX 4060 | 115 W | Board-resolved | Board-specific | Ada Lovelace |
| RTX 4060 Ti | 160–165 W | Board-resolved | Board-specific | Ada Lovelace |
| RTX 4070 | 200 W | Board-resolved | Board-specific | Ada Lovelace |
| RTX 4070 SUPER | 220 W | Board-resolved | Board-specific | Ada Lovelace |
| RTX 4070 Ti | 285 W | Board-resolved | Board-specific | Ada Lovelace |
| RTX 4070 Ti SUPER | 285 W | Board-resolved | Board-specific | Ada Lovelace |
| RTX 4080 | 320 W | Board-resolved | Board-specific | Ada Lovelace |
| RTX 4080 SUPER | 320 W | Board-resolved | Board-specific | Ada Lovelace |
| RTX 4090 | 450 W | Board-resolved | Board-specific | Ada Lovelace |
| RTX 4090 D | 425 W | Board-resolved | Board-specific | Ada Lovelace |
| RTX 5050 | 130 W | Board-resolved | Board-specific | Blackwell |
| RTX 5060 | 145 W | Board-resolved | Board-specific | Blackwell |
| RTX 5060 Ti | 180 W | Board-resolved | Board-specific | Blackwell |
| RTX 5070 | 250 W | Board-resolved | Board-specific | Blackwell |
| RTX 5070 Ti | 300 W | Board-resolved | Board-specific | Blackwell |
| RTX 5080 | 360 W | Board-resolved | Board-specific | Blackwell |
| RTX 5090 | 575 W | Board-resolved | Board-specific | Blackwell |
| RTX 5090 D | Board specification | Board-resolved | Board-specific | Blackwell |
| RTX 5090 D v2 | 575 W | Board-resolved | Board-specific | Blackwell |

Factory values are reference specifications. [NVIDIA desktop comparison](https://www.nvidia.com/en-us/geforce/graphics-cards/compare/) · [RTX 4090 D](https://www.nvidia.cn/geforce/graphics-cards/40-series/rtx-4090-d/) · [RTX 5090 D v2](https://www.nvidia.cn/geforce/graphics-cards/50-series/rtx-5090-d-v2/).

</details>

Maximum configurable power limits do not represent guaranteed sustained GPU power consumption. Actual performance and power consumption depend on hardware configuration, cooling, firmware, electrical limits and available platform power. Changing power settings beyond factory specifications can increase electrical and thermal load.

## Advanced Control Capabilities

These are the C98 software input bounds or, when resolved at runtime, the bounds the active system exposes. The controls can narrow the available interval to match the selected hardware and power plan.

| Parameter | Minimum | Maximum |
| --- | --- | --- |
| GPU TGP (runtime) | 5 W software floor, raised by the detected GPU range where applicable | Selected GPU MAX, up to 400 W in the compact power plan |
| Board BASE Power | Detected board minimum | Selected Board MAX, within the board’s writable range |
| Board MAX Power | Detected board minimum | Up to 400 W in the compact power plan, within the board’s writable range |
| PCF Total Power | Selected GPU MAX | Up to 500 W, subject to the adapter and platform power budget |
| Platform Overhead | 0 W | 500 W input ceiling, subject to the available platform power budget |
| NVVDD Current Limit | Detected NVVDD lower bound | Detected NVVDD upper bound |
| MSVDD Current Limit | Detected MSVDD lower bound | Detected MSVDD upper bound |
| Board Input Current | Detected board lower bound | Detected board upper bound |
| GPU Core Clock Offset | NVIDIA driver-reported lower bound | NVIDIA driver-reported upper bound |
| GPU Memory Clock Offset | 0 MHz in the compact VRAM control | Up to +6000 MHz in the compact VRAM control, subject to the active driver range |
| Voltage Control | −25 mV voltage demand or −100 mV MSVDD offset | +50 mV voltage demand or +100 mV MSVDD offset |

The voltage demand and MSVDD figures are offsets. Firmware voltage ceilings are a separate control available on compatible configurations.

## Get NvpwrControl Pro

**$15 USD — One-time purchase**

- No monthly subscription.
- Purchase through the NvpwrControl Pro official website and claim access in Discord.
- Download software updates, get technical support and join the official NvpwrControl community in Discord.

[Get NvpwrControl Pro on the official website](https://nvpwrcontrol-website.covcemmark.workers.dev/) · [Join the official Discord](https://discord.gg/4zUyDngZ8S)

NvpwrControl Pro is licensed under proprietary terms for components owned by LevinAI. [Software License](LICENSE.md) · [End-User License Agreement](EULA.md) · [Third-Party Notices](THIRD-PARTY-NOTICES.md).

## Hardware evidence and technical documentation

- [Hardware compatibility and validation status](https://nvpwrcontrol-website.covcemmark.workers.dev/compatibility/) by GPU and control.
- [GPU Knowledge Hub](https://nvpwrcontrol-website.covcemmark.workers.dev/gpu-hub/) with laptop models, TGP specifications and practical tuning guides.
- [Original 3DMark screenshots and power panel evidence](https://nvpwrcontrol-website.covcemmark.workers.dev/benchmarks/) with the system and test identified for each result.
- [GPU report analyzer](https://nvpwrcontrol-website.covcemmark.workers.dev/tools/gpu-report-analyzer/) for inspecting diagnostic data locally in the browser.
- [Official changelog](https://nvpwrcontrol-website.covcemmark.workers.dev/changelog/) covering public versions and links to the original releases.
- [LevinAI Research Lab](https://nvpwrcontrol-website.covcemmark.workers.dev/research/) with original 3DMark runs and hardware verification methods.
- Compare [Lenovo LOQ 15IRX9 105 W and 115 W configurations](https://nvpwrcontrol-website.covcemmark.workers.dev/guides/laptop-comparisons/lenovo-loq-15irx9-rtx-4060-105w-vs-115w/) from Lenovo PSREF and [published Cyberpunk 2077 profile tests](https://nvpwrcontrol-website.covcemmark.workers.dev/guides/performance/lenovo-loq-15irx9-cyberpunk-oem-profiles/) from Notebookcheck.
- [NVIDIA driver compatibility](https://nvpwrcontrol-website.covcemmark.workers.dev/driver-compatibility/) with versions from published tests and a repeatable update check.
- [GPU troubleshooting center](https://nvpwrcontrol-website.covcemmark.workers.dev/guides/troubleshooting/) for power limits, throttling and driver issues.
- [RTX 40 Laptop](https://nvpwrcontrol-website.covcemmark.workers.dev/rtx-40-series/) and [RTX 50 Laptop](https://nvpwrcontrol-website.covcemmark.workers.dev/rtx-50-series/) guides for checking controls and comparing OEM configurations.

- [RTX 2070 Laptop](https://nvpwrcontrol-website.covcemmark.workers.dev/gpu/rtx-2070-laptop/) and [RTX 3060 Laptop](https://nvpwrcontrol-website.covcemmark.workers.dev/gpu/rtx-3060-laptop/) specifications and available validation for Turing and Ampere.
- [Verify laptop TGP under load](https://nvpwrcontrol-website.covcemmark.workers.dev/guides/power/verify-laptop-tgp-with-telemetry/) and use the [performance-per-watt calculator](https://nvpwrcontrol-website.covcemmark.workers.dev/tools/performance-per-watt/) with matched benchmark runs.

## Releases & Updates

The archive starts with the [RTX 5070 Ti Laptop power tool](https://github.com/LevinAi-arch/Nvpwrcontrol/releases/tag/v1.0-beta) on September 14, 2026. The [v2.3.0 release notes](https://github.com/LevinAi-arch/Nvpwrcontrol/releases/tag/v2.3.0) document the move to supported user-mode TGP control on September 28. The [NvpwrControl Pro C98 release notes](https://github.com/LevinAi-arch/Nvpwrcontrol/releases/tag/C98) were published on December 4. See the [official development history](https://nvpwrcontrol-website.covcemmark.workers.dev/changelog/) for public milestones and hardware references.

The latest NvpwrControl Pro releases are available exclusively through the official Discord community. All software updates, announcements, release notes and changelogs are published in Discord. Technical support is available through the official Discord community.

This GitHub repository serves as the official public product overview. Earlier public releases remain in the repository’s release archive. For the latest software version and access, visit the official NvpwrControl website and join the Discord server. [Official NvpwrControl website](https://nvpwrcontrol-website.covcemmark.workers.dev/) · [Official Discord](https://discord.gg/4zUyDngZ8S).

> [!IMPORTANT]
> ## **IMPORTANT NOTICE — MY EXPERIENCE WITH TIMMYY123**
>
> The maintainer of the third-party NvpwrControl fork initially requested free access to my software, which I provided. He subsequently requested permission to sell a version supporting RTX 40 Series GPUs and personally proposed a 50/50 commercial arrangement.
>
> Despite this arrangement, I have not received any share of the proceeds from his sales. My repeated attempts to resolve payment, reporting and customer support issues did not produce a satisfactory resolution.
>
> After I requested that he discontinue independent sales, he proposed transferring the commercial infrastructure built around my software to me for $2,000. He later proposed continuing sales for a further period before transferring that infrastructure.
>
> Based on my experience, I no longer consider him a reliable commercial partner.
>
> **Following his selective publication of our private conversations, I have prepared a documented account of our correspondence, including messages in which I originally granted permission to sell the software and those in which I subsequently withdrew that permission.**
>
> Rather than presenting only the messages favourable to my position, I intend to provide the complete available context so that readers can independently evaluate his conduct, our commercial arrangement, and the circumstances that led to this dispute.
>
> - [Read the correspondence history and original screenshots](docs/project-history/CORRESPONDENCE.md)
> - [View the commercial arrangement](docs/project-history/COMMERCIAL_ARRANGEMENT.md) and [project timeline](docs/project-history/TIMELINE.md)
> - [View the technical evidence](docs/project-history/TECHNICAL_EVIDENCE.md)
