# 质量检查清单

## 每一步都检查

产品一致性：

```text
产品有没有变款
颜色有没有漂移
材质有没有变化
比例是否符合现实
logo / 文字 / 图案位置是否稳定
按钮 / 接口 / 屏幕 / 把手 / 盖子 / 抽屉是否正确
是否新增了参考图中没有的结构
```

物理合理性：

```text
桌面产品是否完整接触桌面
挂式产品挂绳是否真实受力
耳机是否真实上耳
手持产品握持是否自然
抽拉、开合、折叠动作是否符合真实结构
产品和脸 / 耳朵 / 身体 / 车内结构的关系是否合理
```

人物和场景：

```text
人物是否同一个人
发型、服装、肤色、气质是否一致
场景是否统一
光影、色温、明度是否接近
是否出现无关人物或无关道具
```

分镜图：

```text
是否只有画面 + 左上角编号
是否无标题、无副标题、无脚本文字、无表格、无黑色信息框
每格编号是否清楚
每格内容是否有区别
产品是否在关键镜头中清楚可见
画面是否适合给视频模型理解
```

Seedance 提示词：

```text
是否说明图片1是分镜图
是否说明图片2是产品一致性参考图
是否明确产品一致性要求
是否明确每个镜头的时间和动作
是否明确口播
是否写了禁止项
是否符合 15 秒、9:16、UGC 真实感
```

## 常见错误与修正

产品变样：

```text
原因：没有足够强的产品一致性图，或直接拿错误宫格继续编辑。
修正：回到产品一致性参考图重新生成，必要时补使用状态图。
```

桌面放置悬空：

```text
加入：fully resting flat on the tabletop, full contact with the desk, physically stable, not floating.
```

人物吹风朝向错误：

```text
加入：the air outlet faces the woman’s face, the back side of the fan faces the camera.
```

UGC 不真实：

```text
去掉夸张广告特效。
加入：realistic, natural, everyday, real-life use, no exaggerated effects.
用头发轻微飘动、表情放松、环境变清爽表达效果。
```

单张拼图后色差大：

```text
每张单图都固定：same woman, same outfit, same hairstyle, same lighting style, same color tone, same natural UGC visual style.
必要时重新生成色差最大的单张，不要整张宫格反复修。
```

## 修正原则

```text
产品出错，回到产品一致性图。
姿态出错，补使用状态图。
单格出错，单独重生那一格。
宫格整体错，回到脚本和单图，不要在错误宫格上反复编辑。
```
