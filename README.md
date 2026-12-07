# test-progress-lab

三阶段设备测试的进度骨架：把 tqdm 的用法封装成可复用的命令行工具。**独立仓库，不是 fork**，不绑定上游、不用跟着上游同步。

## 来源与合规

- 能力来自上游开源项目：https://github.com/tqdm/tqdm （MPL-2.0 / MIT 双许可）
- 本仓库只调用 `pip install tqdm` 的公开 API，**不拷贝上游源码**，所以既没有 fork 标记，也不需要维护上游分支
- 只借鉴了「怎么用」而不是「把代码搬过来」；如果后续需要改 tqdm 内核，再单独考虑 vendor

## 安装

```bash
python -m venv .venv
.venv\Scripts\activate      # Windows
pip install tqdm
```

## 用法

```bash
python demo_progress.py --total 200          # 每阶段 200 步
python demo_progress.py --total 20 --fails 2 # 前 2 步注入失败，验证异常路径
```

输出：三阶段（枚举设备 / 读写配置空间 / 校验结果）实时进度条 + 通过失败统计 + PASS/FAIL 结论。

## 结构

| 文件 | 说明 |
|---|---|
| `demo_progress.py` | 进度骨架，无第三方依赖除了 tqdm |
| `LAB_REPORT.md` | 首次本地验证记录（含实测数据） |

## 接入真实测试

把 `run_stage()` 里的 `time.sleep(0.005)` 换成真实操作即可，例如：

```python
subprocess.run(["lspci", "-vv"], capture_output=True)
```

失败计数、进度条刷新、最终汇总逻辑不需要改。
