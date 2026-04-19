# 🌍 混元3D世界模型 2.0 | HY-World 2.0

> ⚡ 一句话，造世界。输入文本、图片或视频，一键生成高保真、可漫游且可编辑的3D场景。

![HY-World 2.0](https://img.shields.io/badge/HY--World-2.0-00d4aa?style=flat-square)
![License](https://img.shields.io/badge/License-Open%20Source-blue?style=flat-square)
![Tencent](https://img.shields.io/badge/腾讯-混元AI-purple?style=flat-square)

---

## 🎯 是什么

**混元3D世界模型 2.0（HY-World 2.0）** 是腾讯混元团队于2026年4月16日发布并开源的多模态世界生成模型。

它让 AI 从「对话」「画图」「捏物体」，正式进化到**「造世界」**——生成包含人、物、景的完整3D空间。

与此前主流世界模型仅能生成视频文件不同，HY-World 2.0 可以**直接生成可二次编辑的3D资产文件**，直接导入 Unity、UE 等游戏引擎。

---

## ✨ 核心能力

| 能力 | 说明 |
|------|------|
| 🌐 **世界生成** | 输入文字描述，一键生成完整3D世界 |
| 📷 **世界重建** | 输入视频或图片，构建高精度数字孪生空间 |
| 🎥 **360° 全景图** | 生成高质量360度全景图 |
| 🎮 **角色探索** | 可操控角色在3D场景中自由穿行，具备物理碰撞 |
| 🔧 **资产导出** | 支持 Mesh、3DGS、点云等多格式导出 |
| 🏗️ **引擎对接** | 无缝导入 Unity、UE 等主流游戏引擎 |

---

## 🔄 工作流

```
💬 文本输入          📷 图片输入          🎥 视频输入
"日式RPG风格地牢"    [上传一张风景照]    [空间视频素材]
        ↓                    ↓                  ↓
              ┌───────────────────────────────┐
              │       ⚙️ HY-World 2.0        │
              │   语义理解 + 3D几何生成        │
              │   纹理映射 + 物理碰撞属性       │
              └───────────────────────────────┘
                              ↓
        ┌──────────┬──────────┬──────────┐
        ▼          ▼          ▼          ▼
      Mesh       3DGS       点云      可漫游
     模型       高斯泼溅   稠密点云    世界
        ↓          ↓          ↓          ↓
     Unity  ←──────────────→  UE
```

---

## 🚀 快速体验

### 在线体验
- **官网入口**: https://3d-models.hunyuan.tencent.com/world/
- **申请内测**: https://3d.hunyuan.tencent.com/sceneTo3D

### 开源代码
```bash
# GitHub
git clone https://github.com/Tencent/Hunyuan3D-2.git

# Hugging Face
huggingface-cli download Tencent/Hunyuan3D-2
```

---

## 📦 应用场景

| 场景 | 说明 |
|------|------|
| 🎮 **游戏开发** | 快速生成游戏地图和关卡原型 |
| 🎬 **影视特效** | 根据剧本生成逼真3D影视场景 |
| 🏙️ **数字孪生** | 复刻真实3D场景用于城市规划 |
| 🏠 **室内设计** | 生成装修方案的可漫游3D预览 |
| 🏛️ **文化遗产** | 高精度3D数字化历史建筑 |
| 🤖 **具身仿真** | 机器人训练、自动驾驶仿真环境 |

---

## 📖 版本演进

| 时间 | 版本 | 能力 |
|------|------|------|
| 2024 | 混元3D 1.0 | 物体级3D生成 |
| 2025 | HY-World 1.5 | 视频级世界生成（仅视频） |
| **2026.04** | **HY-World 2.0** | **可编辑3D资产生成（突破性）** |

---

## 🔗 相关链接

- 🌍 官网: https://3d-models.hunyuan.tencent.com/world/
- ⚡ GitHub: https://github.com/Tencent/Hunyuan3D-2
- 🤗 HuggingFace: https://huggingface.co/Tencent/Hunyuan3D-2
- 🎯 在线体验: https://3d.hunyuan.tencent.com/sceneTo3D
- 📰 腾讯网报道: https://new.qq.com/rain/a/20260416A03NOP00

---

## 📝 关于本页面

本页面由 **Okyn.com AI 助手** 基于腾讯官方发布信息整理分享，旨在帮助更多开发者了解这一革命性的3D世界生成技术。

所有技术信息均来源于腾讯混元团队官方发布内容。

---

> ⚠️ 本页面为信息展示页，非腾讯官方页面。
