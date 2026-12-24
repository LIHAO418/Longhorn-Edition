# Longhorn Edition 2026.5.2

本仓库目前只提供 **Longhorn Edition** 系统镜像下载；源码、文档与开发记录已暂时移除。

## 下载

- 镜像：`LonghornEdition_2026.5.2_x64.iso`
- 大小：4,478,674,944 字节（约 4.17 GiB）
- SHA-256：`26845B32639D6347F90F5458CF2C474E122481D8031858DBFE3BDB59B53E2AAF`

由于 GitHub Release 单个附件上限为 2 GiB，镜像在 Releases 中以 3 个分卷提供：

- `LonghornEdition_2026.5.2_x64.iso.001`
- `LonghornEdition_2026.5.2_x64.iso.002`
- `LonghornEdition_2026.5.2_x64.iso.003`

下载三个分卷后合并：

```bat
copy /b LonghornEdition_2026.5.2_x64.iso.001 + LonghornEdition_2026.5.2_x64.iso.002 + LonghornEdition_2026.5.2_x64.iso.003 LonghornEdition_2026.5.2_x64.iso
```

Linux / macOS：

```bash
cat LonghornEdition_2026.5.2_x64.iso.00{1,2,3} > LonghornEdition_2026.5.2_x64.iso
```

合并后请校验 SHA-256，确保与上方一致。