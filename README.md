# images-demo — MLP Serving 镜像构建「外部仓库」测试造数

用于「服务分组镜像构建与发布」功能中**外部仓库**链路的测试造数仓。

- 外部仓库地址：`https://github.com/c13540323571-beep/images-demo.git`
- 默认分支：`main`
- 可见性：Public（后端拉取外部仓不带凭证，私有仓会导致构建阶段 clone 失败）

## 用例与素材对应

| 用例 | 优先级 | 素材 | 页面预期 |
|---|---|---|---|
| 外部仓库上传 build.sh 后展示已加载并显示行数 | P0 | `build.sh`（12 行 / 376 B） | 上传后展示 `已加载 build.sh（12 行）` |
| 外部仓库上传非 sh 文件或超过 64KB 时被拦截 | P1 | `fixtures/build.sh.txt`、`fixtures/build.py` | `仅支持上传 .sh 文件` |
| 同上 | P1 | `fixtures/build-too-large.sh`（65537 B） | `构建脚本不能超过 64KB` |
| 同上（边界补充） | P1 | `fixtures/build-empty.sh`（0 B） | `脚本文件不能为空` |

## 造数细节（与前端实现口径对齐）

- **行数**：前端按 `scriptContent.split(/\r?\n/).length` 统计，因此 `build.sh` 刻意**末尾不留换行**，真实 12 行 = 页面 12 行（若末尾带换行会显示 13 行）。
- **64KB 边界**：前端与后端上限均为 `64 * 1024 = 65536`，判断是 `> 上限` 才拦截，所以超限素材做成 **65537 字节**（只超 1 字节）。
- **扩展名**：前端校验 `/\.sh$/i`，大小写不敏感（`BUILD.SH` 合法），故 `build.sh.txt`、`build.py` 会被拦。
- **空文件**：`fileSize` 为 0 时先命中「脚本文件不能为空」，不会走到 64KB 判断。

## 文件清单

```
build.sh                         # 合法脚本，12 行，P0 正向
fixtures/build.sh.txt            # 内容合法、后缀 .txt，扩展名拦截
fixtures/build.py                # python 脚本，扩展名拦截
fixtures/build-too-large.sh      # 65537 字节，体积拦截
fixtures/build-empty.sh          # 0 字节，空文件边界
Dockerfile / app/main.py / requirements.txt   # 可真实构建的最小工程
```

## 后端校验规则（比对预期用）

- 外部仓库地址必须 HTTPS，不能带端口、用户信息、query、fragment；域名需在 `serving.image-build.external-git-hosts` 白名单（默认 `github.com`）。
- 外部仓库必须上传脚本，文件名必须是 `build.sh`，禁止填 `scriptPath`（内部仓库相反）。
- 脚本内容非空、不含 `\0`、UTF-8 字节数 ≤ 65536。
- `commitId` 必须是完整 40 位（兼容 40+24=64 位），不接受短 SHA。

## 使用步骤

1. 镜像编辑态选择「构建镜像 → 外部仓库」。
2. 仓库地址填上面的 HTTPS 地址，版本类型选 RELEASE 或 BETA，分支 `main`（或选 commit）。
3. 依次上传 `build.sh` 与 `fixtures/` 下三个非法文件，比对页面提示。
4. 正向场景可继续点「开始构建」，观察构建机能否出公网 clone GitHub（这一环节才依赖网络出口，与本地上传校验无关）。
