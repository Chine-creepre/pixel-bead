# Pixel Bead

Pixel Bead 是一个将用户图片转换为拼豆图纸的微信小程序项目。

用户上传图片并选择拼豆板规格后，可在小程序端调整裁剪区域。服务端对裁剪后的图片进行网格采样，并将采样颜色映射到规范拼豆色卡，生成拼豆矩阵、效果图和材料用量统计。

项目采用 Monorepo 结构，包含：

- 微信小程序：图片选择、裁剪、拼豆图预览、编辑与导出。
- NestJS 服务端：图片处理、颜色匹配、拼豆矩阵生成与数据管理。
- 管理后台：色卡、拼豆板规格和生成任务管理。

## 环境要求

- Node.js `>= 22`
- pnpm `>= 10`

## 安装依赖

```bash
pnpm install
```

## 启动项目

启动全部应用：

```bash
pnpm dev
```

分别启动应用：

```bash
pnpm dev:miniprogram
pnpm dev:service
pnpm dev:admin
```

## 构建项目

构建全部应用：

```bash
pnpm build
```

分别构建应用：

```bash
pnpm build:miniprogram
pnpm build:service
pnpm build:admin
```

## License

ISC
