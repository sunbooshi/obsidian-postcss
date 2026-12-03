# obsidian-postcss

为 [Obsidian](https://obsidian.md) 环境适配并预编译的 [PostCSS 8](https://github.com/postcss/postcss)。

`src` 中的 `postcss.js` 是打包好的浏览器版本（UMD），不依赖 Node.js 内置模块，可以直接在 Obsidian 插件（esbuild 打包、运行在 Electron 渲染进程）中使用。`src/*.d.ts` 为完整的 TypeScript 类型定义。

## 安装

```bash
npm install github:sunbooshi/obsidian-postcss
```

也可以使用 tarball / 本地路径安装：

```bash
npm pack                      # 生成 obsidian-postcss-1.0.0.tgz
npm install ./obsidian-postcss-1.0.0.tgz
```

## 使用

```ts
import * as postcss from "obsidian-postcss";

// 解析 CSS
const root: postcss.Root = postcss.parse(css);

// 遍历规则
root.walkRules((rule) => {
  console.log(rule.selector);
});

// 遍历声明
root.walkDecls((decl) => {
  console.log(decl.prop, decl.value, decl.important);
});

// 输出 CSS 字符串
const output = root.toString();
```

> 说明：本包只包含 PostCSS 的 CSS 解析 / 遍历 / 序列化能力，**不包含**任何 PostCSS 插件。
> 如需插件，请自行安装并把插件加载器与插件代码一起打包（注意插件不能依赖 Node.js API）。

## 目录结构

```
src/
  postcss.js       打包后的 PostCSS（UMD，入口）
  postcss.d.ts     类型入口
  *.d.ts           各模块的类型定义
```

## 版本

对应 PostCSS `8.4.x`（文件生成于 2024-12-19）。

## License

MIT
