# 简历模板（去个人化）

一份可直接套用的 LaTeX 简历模板，**所有个人信息已替换为 `【占位符】`**，不含任何真实姓名、电话、邮箱、微信或 GitHub 账号。

![模板效果预览](preview/preview.png)

> 编译好的成品效果见 [`简历模板.pdf`](简历模板.pdf)（2 页），可点开直接查看样式。

## 目录结构

```
resume-template/
├── 简历模板.tex          # 主文件（结构/排版已定，只填占位符）
├── 简历模板.pdf          # 编译好的成品效果示例
├── preview/
│   └── preview.png       # 两页并排预览图
├── images/
│   ├── head.png         # 页眉装饰
│   ├── logo.png         # 校徽/机构 logo（可替换为你的学校）
│   ├── foot.png         # 页脚装饰
│   └── photo.png        # 证件照占位（替换成你的照片，保持同名）
└── fonts/
    ├── NotoSerifSC.otf
    └── NotoSerifSC-Bold.otf
```

## 使用方法

1. 安装 TeX Live（需含 XeLaTeX）与本仓库自带的两个 `fonts/NotoSerifSC*.otf`。
2. 把 `简历模板.tex` 里的所有 `【占位符】` 换成你的真实内容。
3. 把证件照命名为 `photo.png` 覆盖 `images/photo.png`（也可改成 `photo.jpg` 并同步改 `.tex` 引用）。
4. 在 `resume-template/` 目录下用 XeLaTeX **连编两遍**：

   ```bash
   xelatex 简历模板.tex
   xelatex 简历模板.tex
   ```

5. 得到 `简历模板.pdf` 即为成品。

## 说明

- 模板依赖同目录下的 `images/` 与 `fonts/`，请保持目录结构不变。
- `logo.png` 为示例校徽，发布前请替换成你自己的学校/机构标识，避免误用他人校徽。
- 本模板仅提供版式与占位结构，内容真实性由使用者负责。
