# Longhorn Edition 2026.6.0

本仓库目前只提供 **Longhorn Edition** 系统镜像下载；源码、文档与开发记录已暂时移除。

![Longhorn Edition 2026.6.0](https://github.com/LIHAO418/Longhorn-Edition/releases/download/v2026.6.0/cover_16x9_1920x1080.png)

## 下载 2026.6.0

- 镜像：`LonghornEdition_2026.6.0_x64.iso`
- 大小：4,260,630,528 字节（约 3.97 GiB）
- SHA-256：`C26F95B5DA66F839845A3A90AD76DE0BC69E640AA5AF8BB2BF44A7B39CEDE164`
- 发布日期：2026-12-28

由于 GitHub Release 单个附件上限为 2 GiB，镜像在 Releases 中以 3 个分卷提供：

- `LonghornEdition_2026.6.0_x64.iso.001`（1,500,000,000 字节）
- `LonghornEdition_2026.6.0_x64.iso.002`（1,500,000,000 字节）
- `LonghornEdition_2026.6.0_x64.iso.003`（1,260,630,528 字节）

下载三个分卷后合并：

```bat
copy /b LonghornEdition_2026.6.0_x64.iso.001 + LonghornEdition_2026.6.0_x64.iso.002 + LonghornEdition_2026.6.0_x64.iso.003 LonghornEdition_2026.6.0_x64.iso
```

Linux / macOS：

```bash
cat LonghornEdition_2026.6.0_x64.iso.00{1,2,3} > LonghornEdition_2026.6.0_x64.iso
```

合并后请校验 SHA-256，确保与上方一致。

## 分卷校验

```
CEE9825ACB01D69F4E90B99A1591B88B9319470FEA8D6F24F0FEEF6C8F1FBFC9  LonghornEdition_2026.6.0_x64.iso.001
A46A8514C660769E9B9702E8B4DD62EA3C69B50F4CE57EEAB9848A99214CD7C0  LonghornEdition_2026.6.0_x64.iso.002
64EF30BD7FC4C4A453F7D8E38565BF56F4403FBFFD931F5E98001C55AC0E6DBF  LonghornEdition_2026.6.0_x64.iso.003
```

## 封面

- 16:9：`cover_16x9_1920x1080.png`
- 4:3：`cover_4x3_1440x1080.png`

## 旧版本

- [Longhorn Edition 2026.5.2](https://github.com/LIHAO418/Longhorn-Edition/releases/tag/v2026.5.2)