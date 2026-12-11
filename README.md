# QCNet Weights

Unofficial mirror of the pretrained checkpoint released with
[ZikangZhou/QCNet](https://github.com/ZikangZhou/QCNet) — *Query-Centric
Trajectory Prediction*, CVPR 2023.

The checkpoint is ~89 MB, which is close to GitHub's 100 MB per-file limit for
git repositories, so it is distributed as a GitHub Release asset (2 GB per-file
limit) instead of being tracked in git.

## Contents

| File | Dataset | Checkpoint | Size |
| --- | --- | --- | --- |
| [`QCNet_AV2.ckpt`](https://github.com/zzzz23792364/QCNet-weights/releases/download/v1.0/QCNet_AV2.ckpt) | Argoverse 2 | QCNet_AV2 | 93,083,579 bytes (88.8 MB) |

SHA256:

```text
b9f852ec888d6fb966a38e3e307af231145b8e1e69cf7b0b9dddd1ae33120f21  QCNet_AV2.ckpt
```

The official results table lists the same `QCNet_AV2` checkpoint for both the
Val and Test splits.

## Official quantitative results

| Split | minFDE (K=6) | minFDE (K=1) | minADE (K=6) | minADE (K=1) | MR (K=6) | MR (K=1) | brier-minFDE (K=6) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Val | 1.25 | 4.32 | 0.72 | 1.69 | 0.16 | 0.58 | 1.87 |
| Test | 1.24 | 4.31 | 0.64 | 1.70 | 0.15 | 0.58 | 1.86 |

## Download

```sh
curl -L -O https://github.com/zzzz23792364/QCNet-weights/releases/download/v1.0/QCNet_AV2.ckpt
```

Verify the download:

```sh
sha256sum -c QCNet_AV2.ckpt.sha256
```

## Usage

Follow the upstream repository for environment setup and Argoverse 2 data
preparation. Then run validation or testing with this checkpoint:

```sh
python val.py  --model QCNet --root /path/to/dataset_root/ --ckpt_path /path/to/QCNet_AV2.ckpt
python test.py --model QCNet --root /path/to/dataset_root/ --ckpt_path /path/to/QCNet_AV2.ckpt
```

`test.py` generates the `.parquet` predictions for the Argoverse 2 leaderboard.

## Provenance

- Original source: Google Drive link in the
  [upstream README](https://github.com/ZikangZhou/QCNet) (`QCNet_AV2`).
- The file is mirrored unmodified. The SHA256 above was computed after download.
- `.ckpt` is a PyTorch Lightning zip/pickle archive: loading it can execute
  code, so only load checkpoints from sources you trust.
- QCNet is released under the
  [Apache License 2.0](https://github.com/ZikangZhou/QCNet/blob/main/LICENSE).
  All credit belongs to the QCNet authors.

## Citation

```bibtex
@inproceedings{zhou2023query,
  title={Query-Centric Trajectory Prediction},
  author={Zhou, Zikang and Wang, Jianping and Li, Yung-Hui and Huang, Yu-Kai},
  booktitle={Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  year={2023}
}
```
