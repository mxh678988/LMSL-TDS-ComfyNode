# TDS 太极调度层 · ComfyUI 节点

把「这台机器此刻还能不能吃下这一档」变成工作流能读到的输入。

显存爆掉之前，ComfyUI 不会提醒你；等 OOM 了，前面几十秒的采样全白跑。本包只做一件小事：在出片之前，让工作流自己知道显存还剩多少、当前授权版位能开到多大。

> 本包是**桥接薄壳**。真正的调度内核在 [tds-core](https://github.com/mxh678988/LMSL-TDS)，需要完整体验（桌面应用、本地模型运行时、显存分层调度）请用**太易 · 紫梅桌面**（Microsoft Store，上架审核中）。

## 30 秒看懂

| 你的情况 | 这个节点帮你的方式 |
|---|---|
| 一条工作流在 8G 卡上崩、在 24G 卡上跑得爽，得维护两份 | 把显存占用接进条件分支，**一条工作流自适应两档卡** |
| 跑到一半 OOM，前面几十秒采样白费 | 出片**之前**先判，高了就走轻档，不浪费 |
| 不知道崩的时候显存到底吃多少 | 输出 `used_pct`，直接接到任意数学/调试节点看数 |
| 工作流要分享给别人，怕带出授权信息 | 授权字段**强制脱敏**，截图分享不外泄 |

**不做什么**：不调度、不改显存状态、不联网、不落盘。它只**读**，把读数交给你决定。

## 节点：TDS 状态读取（显存/版位）

| 位置 | 说明 |
|---|---|
| 分类 | `TDS/状态` |
| 输入 | `vram_budget_gb`（可选，默认 0）：计算占用百分比的预算；填 0 按物理显存总量算 |
| 输出 1 | `report_json`：完整状态 JSON（显存 + 版位 + 时间戳） |
| 输出 2 | `pressure`：`low` / `mid` / `high` / `critical` / `unknown` |
| 输出 3 | `used_pct`：占用百分比（浮点，可直接接条件分支或数学节点） |

`report_json` 结构示例：

```json
{
  "node": "TDSSystemProbe",
  "node_version": "0.1.0",
  "generated_at": "2026-12-30T02:40:00Z",
  "vram": {
    "available": true, "index": 0, "device": "NVIDIA GeForce RTX 3060",
    "total_mb": 12288.0, "free_mb": 9010.5, "used_mb": 3277.5,
    "allocated_mb": 2800.1, "reserved_mb": 3020.0
  },
  "vram_budget_gb": 0.0,
  "used_pct": 26.7,
  "pressure": "low",
  "pressure_note": "本节点自定阈值，非引擎四象策略结论",
  "tds": {
    "available": true,
    "edition_caps": {"edition": "pro", "max_params_b": 1000, "max_ctx": 131072},
    "license": {"state": "licensed", "edition": "pro", "label": "专业版", "redacted": ["license_file", "serial", "machine_fingerprint"]}
  }
}
```

典型用法：把 `used_pct` 接到「条件分支」上，高于阈值就走小分辨率 / 少帧数的分支，低于阈值走高质量分支——同一条工作流在 8G 和 24G 卡上都能跑，不用维护两份。

## 典型接线（三步）

不同 ComfyUI 版本的 Switch / 条件路由节点名不一致，所以这里给**逻辑链**而不是固定节点名，用你环境里已有的开关类节点即可接上：

```
① TDS 状态读取（放在最前面，任何采样器之前）
        │ used_pct
        ▼
② 比较：used_pct > 80 ?          ← Math / Compare 类节点
        │ true / false
        ▼
③ Switch：true → 轻档参数组
         false → 重档参数组
        ▼
   接到采样器的分辨率 / 步数 / batch 输入
```

要点三条：

- **必须放在最前面**。它读的是「此刻」的显存，放到采样器后面读到的就是污染值。
- **阈值按机器定**，80 只是个起点。贴预算的 12G 卡可以压到 70，24G 卡可以放到 90。
- **`pressure` 和 `used_pct` 二选一**。想省节点就用 `pressure`（`low`/`mid`/`high`/`critical`），想精确控制就用 `used_pct`。

> 注意：`pressure` 是本节点自定的简化分级（阈值 60 / 80 / 92），**不是**引擎内部的「四象压力」策略结论。详见下方「边界」。

## 安装

**方式一（推荐：ComfyUI-Manager 一键安装，2026-12-30 实机验证通过）**

1. 打开 ComfyUI → `Manager` → `Custom Nodes Manager`（安装自定义节点）
2. 搜索框输入 **`TDS`**。注意：按包名 `lmsl-tds-nodes` 搜索会返回 0 条，这是 Manager 的索引口径，不是没收录
3. 找到 **`TDS 太极调度层节点`**（作者 `LMSL-TDS`，来源 `https://registry.comfy.org/nodes/lmsl-tds-nodes`，`install_type=cnr`），点「安装」
4. 弹出「选择版本」时选 **`0.1.0`**（`nightly` 是滚动版，不稳定，不建议日常用）
5. 安装完成后**必须重启 ComfyUI 并刷新浏览器**，否则新目录不会被加载；重启后节点出现在 `TDS/状态` 分类下

**方式二（git clone，适合离线环境或需要改代码）**

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/mxh678988/LMSL-TDS-ComfyNode.git
pip install -r requirements.txt
```

**关于 `comfy node install`（CLI 路径，结构性不可用）**

```bash
comfy node install lmsl-tds-nodes
```

> `comfy node install` 依赖 ComfyUI-Manager 的 `cm-cli`，而 comfy-cli 只在 Manager 以 **pip 包形态**（`comfyui_manager`）安装时才启用该集成。Manager 若是以 git clone 方式放在 `custom_nodes/` 下（legacy clone），这条命令会报 `ComfyUI-Manager not found`——那是 comfy-cli 的既定限制，不是本包的问题，**改用上面的 Manager GUI 安装即可，功能等价**。
>
> Windows 上使用 `comfy node install` / `comfy node publish` 前，请确认 `git` 在 PATH 中，否则 comfy-cli 会报 `Bad git executable`，或静默退化为全量打包。

**依赖 `tds-core`**

本包依赖 `tds-core>=0.4.1`。Manager 安装过程会执行一次 pip，但**如果环境里已经装了更低版本，pip 可能不升级**（本机实测：已有 `0.4.0`，Manager 的 pip 阶段未升级到 `0.4.1`）。此时节点仍能加载，但跑在依赖版本不满足的状态下。请手动补一次：

```bash
pip install --upgrade "tds-core>=0.4.1"
```

`tds-core` 完全未安装时节点仍能加载，只是 `tds` 字段降级为 `available: false`，显存部分照常工作。

## 边界（先说清楚，免得误会）

- **`pressure` 是本节点自定的简化分级**（阈值 60 / 80 / 92），**不是**引擎内部的「四象压力」策略结论。名字相近，不是一回事。
- 节点**只读**：不改显存状态、不干预调度、不落盘、不联网。
- **授权信息脱敏**：只输出 `state` / `edition` / `label` / `days_left`；`license_file`（含本机路径）、`serial`、`machine_fingerprint` 一律剔除并在 `redacted` 里注明——工作流经常被截图分享，这些不该跟着外泄。
- 依赖缺失、CUDA 不可用、读取异常都会返回可读的降级 JSON，**不会抛异常**，也不会让 ComfyUI 因为本包加载失败。

## 许可

- 本仓库（桥接层）：**Apache-2.0**，见 [LICENSE](LICENSE)。
- 运行时依赖 `tds-core`：**分层许可**（社区层 Apache-2.0 / 引擎本体商业许可），完整清单见 [NOTICE.md](https://github.com/mxh678988/LMSL-TDS/blob/main/NOTICE.md)。
- 本仓库不含 `tds/core`、`tds/kv`、`tds/security` 的任何实现代码，只 import 公共入口。

## 相关

- 调度内核：[LMSL-TDS](https://github.com/mxh678988/LMSL-TDS)（`pip install tds-core`）
- 官网 / 文档：<https://mxh678988.github.io/LMSL-TDS/>
- 桌面形态「太易·紫梅桌面」：正在 Microsoft Store 认证流程中，暂无商店链接；认证通过前可通过官网
  [内测申请](https://mxh678988.github.io/LMSL-TDS/#beta)取便携版内测包
