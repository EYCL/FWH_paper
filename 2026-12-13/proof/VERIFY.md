# 时间戳验证说明

本仓库 `paper/` 目录下的 `FWH_Cross_Spectral_Decomposition.pdf.ots` 为对应 PDF 的 OpenTimestamps 证明，
已将文件哈希锚定至比特币区块链。

## 文件哈希

SHA-256: 1eac1396f602a45f88d8e2c9f2d4f15a916457a531ab9d38be412ccfbf170498

## 已确认的比特币区块

- 区块 966634
- 区块 966636

## 验证方法

1. 安装客户端：`pip install opentimestamps-client`
2. 将 `.ots` 文件与对应的 PDF 放在同一目录
3. 执行：`ots verify FWH_Cross_Spectral_Decomposition.pdf.ots`
4. 输出中出现 `Bitcoin block 966634/966636 attests existence as of ...` 即验证通过

## 在线验证（无需本地节点）

访问 https://opentimestamps.org ，在 Verify 页面上传：
- 原始文件：`FWH_Cross_Spectral_Decomposition.pdf`
- 证明文件：`FWH_Cross_Spectral_Decomposition.pdf.ots`

## 说明

时间戳仅记录文件的 SHA-256 哈希，不泄露论文内容。