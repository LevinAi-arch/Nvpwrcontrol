# Technical evidence and license history

## Earlier release archives and contributions

The preceding release files establish that LevinAI published working versions under the project’s name before the first identified RTX 40 commit. The identifiers below are the SHA-256 values of the previously examined published assets. Release dates and asset upload dates can differ. [Original releases](https://github.com/LevinAi-arch/Nvpwrcontrol/releases) · [Original source history](https://github.com/LevinAi-arch/Nvpwrcontrol/commits/main/)

| Public release | SHA-256 of examined published asset |
| --- | --- |
| [v1.0-beta, implementing v1.4.1](https://github.com/LevinAi-arch/Nvpwrcontrol/releases/tag/v1.0-beta) | `c9f20967a720df2e59b60447788fc0fbc4bff0d7e85e59409fab65e44c6c256f` |
| [v1.5.0 experimental](https://github.com/LevinAi-arch/Nvpwrcontrol/releases/tag/v1.5.0-experimental) | `6ced3fee7d8db2c647173ca04378d25b99ead433f5b1195a5cc1c8eac65fa793` |
| [v1.8.0](https://github.com/LevinAi-arch/Nvpwrcontrol/releases/tag/v1.8.0) | `db42dd704b5df477cb309bfaafb27cfa0a691d0747509d93fd6c1d183d82ba37` |

The first matched RTX 40 commit starts from LevinAI’s research commit. The merged contribution includes RTX 40 support, interface changes and build material. Its five commits and the earlier assets record different aspects of the same development history. [Upstream base](https://github.com/LevinAi-arch/Nvpwrcontrol/commit/ab8d6d0a3b05245dd6ad87afa29943337f06f2d5) · [First identified RTX 40 commit](https://github.com/timmyy123/nvidia-power-control/commit/426ea2cf72c48b4c2d99b7a717b955565bca9a1c) · [PR #15](https://github.com/LevinAi-arch/Nvpwrcontrol/pull/15)

## Managed source and build comparison

The December 18 comparison found seven byte-identical C# files and two matching graphic assets in each of the two advertised source trees. The files were `AppLog.cs`, `AssemblyInfo.cs`, `Models.cs`, `NvApiSession.cs`, `NvApiTelemetry.cs`, `NvmlTelemetry.cs` and `UiControls.cs`, plus `NvpwrControl.ico` and `NvpwrControl.png`. Each examined `MainForm.cs` preserved 1,546 of 1,606 selected original lines in order. The December 17 to December 20 public commit comparison lists changes only to README and two documentation images. [Earlier immutable comparison pin](https://github.com/timmyy123/nvidia-power-control/tree/7ddcbe37b6e60e79d745815c1461d0b396b15c11) · [Current comparison](https://github.com/timmyy123/nvidia-power-control/compare/7ddcbe37b6e60e79d745815c1461d0b396b15c11...b014bd17b342c6ed1b309c01fdd49f562dd1bbd9)

The separately acquired `NvpwrControl_v2.4.3_portable.zip` specimen was examined statically. In selected v2.4.2 reference components, 140 of 244 methods had identical normalized symbolic IL. All seven original icon-frame payloads, `KNOWN_PROFILE.txt`, and `CHANGELOG_v2.4.0.md` matched byte for byte. The specimen also preserved all 308 lines of the reference `README_RU.md` in their original order. The selected specimen’s executable SHA-256 is `5bc07c2225129140d2b2d588b9473831f7ebf2641e5a930c165bb58ec398284d`. The counts describe the inspected artifacts and the stated normalization. Buyer identity and binary delivery details are retained in the private analysis. [Vendor’s source-and-download description](https://github.com/timmyy123/nvidia-power-control/blob/b014bd17b342c6ed1b309c01fdd49f562dd1bbd9/README.md#L17-L30)

The two inspected copies shared all 11 substantive files after excluding metadata and the earlier copy’s local state. Payload matches support a shared lineage. Independent changes in localization, layout, device compatibility and code are also documented. The comparison excludes standard SDK boilerplate and separately identified third-party materials from any claim of exclusive rights. [Current third-party notices](../../THIRD-PARTY-NOTICES.md)

## License record

The fork added an MIT notice on December 4 and removed it on December 17. LevinAI’s published position is that he did not grant Timmy permission to license LevinAI’s own original source under that notice. The effect of a purported historical license turns on the rights held by the grantor and applicable permissions for each component. GitHub’s terms on viewing and forking also apply to public repository use. [MIT addition](https://github.com/timmyy123/nvidia-power-control/commit/84b625a2efb39a86f1eb60bceb95398a63209916) · [MIT removal](https://github.com/timmyy123/nvidia-power-control/commit/7ddcbe37b6e60e79d745815c1461d0b396b15c11) · [GitHub Terms § D.5](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service#5-license-grant-to-other-users)

The current NvpwrControl Pro license, EULA and third-party disclosures are available in the official repository. The December 18 documents describe the current product and do not establish the terms that applied to earlier releases or agreements. [LICENSE](../../LICENSE.md) · [EULA](../../EULA.md) · [Third-party notices](../../THIRD-PARTY-NOTICES.md)
