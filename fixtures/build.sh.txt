#!/bin/bash
# MLP Serving 外部仓库构建脚本（demo）
# 用途：上传本文件验证「已加载」状态并显示行数 = 12
set -euo pipefail

echo "[build] start"
python3 --version
pip3 install --no-cache-dir -r requirements.txt
echo "[build] deps ready"
mkdir -p /tmp/artifacts && cp app/main.py /tmp/artifacts/
echo "[build] artifacts copied"
echo "[build] done"