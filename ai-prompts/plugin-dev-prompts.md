# 插件与扩展开发提示词

> 用于开发 QGIS 插件、ArcGIS Python 工具箱、Leaflet/MapLibre 插件、CLI 工具和 GIS 相关 VS Code 扩展的提示词模板。

> **快速推荐**
> - :trophy: **最实用**：[QGIS Processing 算法](#提示词-4--qgis-processing-算法) -- 向 QGIS 添加自定义工具的标准方式，支持 GUI 和 CLI
> - :rocket: **最省时**：[Python CLI GIS 工具](#提示词-3--python-cli-gis-工具) -- 几分钟内将任何 GIS 脚本变成精美的命令行工具
> - :new: **最前沿**：[MapLibre GL JS 自定义控件](#提示词-3--maplibre-gl-js-自定义控件) -- 为现代 Web 地图构建可复用的 UI 控件

---

## 目录

- [QGIS 插件开发](#qgis-插件开发)
- [ArcGIS Python 工具箱](#arcgis-python-工具箱)
- [Leaflet / MapLibre 插件](#leaflet--maplibre-插件)
- [Python CLI 工具](#python-cli-工具)
- [VS Code GIS 扩展](#vs-code-gis-扩展)

---

## QGIS 插件开发

### 提示词 1 -- 插件脚手架

**上下文：** 你想从零开始创建一个具有规范项目结构的 QGIS 插件。

**模板：**

```
Create a complete QGIS plugin scaffold for a plugin called "[plugin name]" that [brief description of functionality].

The plugin should:
- Target QGIS [version, e.g., 3.34+] and PyQGIS API
- Include: __init__.py, main plugin class, dialog class with .ui file, metadata.txt, resources.qrc
- Use the standard QGIS plugin directory structure
- Add a toolbar button with a custom icon placeholder
- Include a dialog (QDialog) with [describe UI elements: dropdown, file picker, checkbox, etc.]
- Implement the core logic in a separate module (not in the dialog class)
- Include proper cleanup in unload()
- Add i18n support (.ts file structure)

For metadata.txt, include:
- name, qgisMinimumVersion, description, version, author, email
- category: [Raster / Vector / Analysis / Web]
- tags: [relevant tags]
- repository and tracker URLs (placeholder)

Also create a Makefile with targets for: compile resources, deploy to QGIS plugin directory, clean, zip for upload.
```

**需要自定义的变量：**
- 插件名称和描述
- QGIS 目标版本
- 所需 UI 元素
- 插件分类和标签

**预期输出格式：** 多个文件，包含完整的插件目录结构。

---

### 提示词 2 -- 插件功能实现

**上下文：** 你有一个现有 QGIS 插件，想添加特定功能。

**模板：**

```
I have a QGIS plugin that [current functionality]. I want to add the following feature:
[describe feature, e.g., "batch reproject all loaded vector layers to a user-selected CRS"].

Current plugin structure:
- Main class: [class name] in [file]
- Dialog class: [class name] in [file]
- Processing logic in: [file]

Write the implementation including:
1. UI additions to the dialog (describe the widgets needed: CRS selector, layer list, progress bar)
2. Backend logic using PyQGIS API
3. Progress reporting via QgsMessageBar or a progress dialog
4. Error handling with user-friendly error messages
5. Undo support if applicable
6. Unit tests using pytest-qgis

Use QgsProcessingAlgorithm if this would work better as a Processing provider.
```

**需要自定义的变量：**
- 现有插件结构
- 功能描述
- UI 需求
- 是否使用 Processing 框架

**预期输出格式：** 新功能的 Python 代码、对话框修改和测试。

---

### 提示词 3 -- 调试 QGIS 插件

**上下文：** 你的插件有 bug，需要帮助诊断和修复。

**模板：**

```
My QGIS plugin "[name]" has the following issue:
[Describe the bug — what happens, what should happen, when it occurs]

Error from QGIS Python console / log:
```
[paste traceback or error message]
```

Relevant code:
```python
[paste the relevant section of your plugin code]
```

QGIS version: [version], OS: [Windows/macOS/Linux], Python: [version]

Help me:
1. Diagnose the root cause
2. Suggest a fix with code
3. Explain why the fix works
4. Suggest a way to prevent this class of bug in the future
5. If it is a common PyQGIS pitfall, explain the underlying API behavior
```

**需要自定义的变量：**
- Bug 描述和症状
- 错误追踪信息
- 相关代码
- 环境详情

**预期输出格式：** 诊断结果、修复代码和预防指导。

---

### 提示词 4 -- QGIS Processing 算法

**上下文：** 你想创建一个可复用的地理处理工具，集成到 QGIS Processing 框架中。Processing 算法显示在工具箱中，可在图形模型中使用，通过 `qgis_process` 从命令行运行，并开箱支持批处理执行。

**模板：**

```
Create a QGIS Processing algorithm (QgsProcessingAlgorithm subclass) for QGIS 3.34+ that
[description, e.g., "calculates a weighted accessibility score for each polygon based on
proximity to multiple point feature types (schools, hospitals, transit stops)"].

Algorithm metadata:
- Name: [snake_case_name]
- Display name: "[Human Readable Name]"
- Group: "[group name, e.g., Accessibility Analysis]"
- Short help string: "[one-sentence description]"
- Tags: [list tags]

Parameters (define in initAlgorithm):
- INPUT_POLYGONS: QgsProcessingParameterVectorLayer (Polygon)
- INPUT_POINTS: QgsProcessingParameterMultipleLayers (Point) — multiple point layers
- WEIGHTS: QgsProcessingParameterString — comma-separated weights for each point layer
- DISTANCE_DECAY: QgsProcessingParameterEnum — ["Linear", "Inverse Distance", "Gaussian"]
- MAX_DISTANCE: QgsProcessingParameterDistance — search radius in meters
- OUTPUT: QgsProcessingParameterVectorDestination

Processing logic (in processAlgorithm):
1. Validate that WEIGHTS count matches INPUT_POINTS count
2. For each polygon, for each point layer:
   - Find all points within MAX_DISTANCE of the polygon centroid
   - Apply the selected distance decay function
   - Multiply by the corresponding weight
3. Sum weighted scores into a composite accessibility index
4. Normalize to 0-100 range
5. Add the score as a new attribute column
6. Report progress using feedback.setProgress() and feedback.pushInfo()
7. Check for feedback.isCanceled() in the inner loop

Include:
- Proper type hints (Python 3.10+ style)
- A createInstance() method returning a new instance of the class
- A provider plugin that registers this algorithm as a Processing provider
- The provider's __init__.py, provider class, and metadata.txt
- An algorithm help string with parameter descriptions
- A pytest test using QgsProcessingFeedback and a fixture GeoPackage

The algorithm should be installable as a QGIS plugin and also callable via:
  qgis_process run "provider:algorithm_name" -- INPUT_POLYGONS=... INPUT_POINTS=... OUTPUT=...
```

**需要自定义的变量：**
- 算法功能和参数
- 距离衰减选项
- Provider 组和元数据
- 测试数据需求

**预期输出格式：** 完整的 Processing provider 插件，包含算法、provider 类、元数据和测试。

---

## ArcGIS Python 工具箱

### 提示词 1 -- 脚本工具脚手架

**上下文：** 你想创建一个包含一个或多个脚本工具的自定义 ArcGIS Python 工具箱（.pyt）。

**模板：**

```
Create an ArcGIS Python Toolbox (.pyt file) called "[toolbox name]" containing a tool called "[tool name]"
that [description of what the tool does, e.g., "calculates viewshed from multiple observer points
and merges the results into a single visibility raster"].

Parameters:
1. [Parameter name]: [type — Feature Layer / Raster / Field / String / Long / Boolean], [direction: Input/Output], [required/optional]
2. [Parameter name]: [type], [direction], [required/optional]
[... repeat]

The tool should:
- Validate parameters in updateParameters() and updateMessages()
- Use arcpy.SetProgressor for progress reporting
- Write intermediate results to arcpy.env.scratchGDB
- Handle spatial reference mismatches (reproject if needed)
- Include descriptive messages via arcpy.AddMessage / arcpy.AddWarning
- Clean up temporary data in a finally block
- Support running in background (isBackground = True if appropriate)

Include the item description XML for the tool (summary, usage, parameter descriptions).
```

**需要自定义的变量：**
- 工具箱和工具名称
- 参数定义
- 处理逻辑描述
- 后台执行支持

**预期输出格式：** 完整的 .pyt 文件，包含 Toolbox 和 Tool 类。

---

### 提示词 2 -- 将 Model Builder 工作流迁移到 Python

**上下文：** 你有一个现有的 Model Builder 模型，想将其转换为可复用的 Python 脚本或工具箱。

**模板：**

```
I have a Model Builder workflow in ArcGIS Pro that does the following steps:
1. [Step 1: tool name and parameters]
2. [Step 2: tool name and parameters]
3. [Step 3: tool name and parameters]
[... repeat all steps]

The model uses these input parameters: [list]
The model produces these outputs: [list]
Environment settings: [CRS, extent, cell size, etc.]

Convert this into:
- Option A: A standalone arcpy Python script with argument parsing (argparse)
- Option B: A Python Toolbox (.pyt) with proper parameter definitions

Add the following improvements over the original model:
- Error handling for each step (log and continue or log and stop)
- Progress reporting
- Input validation
- Parameterize any hardcoded values
- Add logging to a file
```

**需要自定义的变量：**
- 模型步骤及工具名称和参数
- 输入/输出参数
- 环境设置
- 首选输出格式（脚本或工具箱）

**预期输出格式：** 带有改进的 Python 脚本或 .pyt 文件。

---

## Leaflet / MapLibre 插件

### 提示词 1 -- 自定义 Leaflet 控件插件

**上下文：** 你想创建一个可复用的 Leaflet 插件，添加自定义地图控件。

**模板：**

```
Write a Leaflet plugin (ES module) that adds a [control type, e.g., "coordinate display",
"layer opacity slider", "measurement tool", "geocoder search bar"] to the map.

Plugin name: L.Control.[Name]
Behavior: [describe in detail what the control does]

Requirements:
- Extend L.Control with proper initialize(), onAdd(), onRemove()
- Position: [topright / topleft / bottomright / bottomleft]
- Responsive: work on both desktop and mobile
- Accessible: keyboard navigable, ARIA labels
- Configurable via options: [list options with defaults]
- Emit custom events: [list events, e.g., "measurement:complete"]
- No external dependencies beyond Leaflet
- Include CSS (embedded or separate file)
- Include TypeScript type declarations (.d.ts)

Also provide:
- A demo HTML page showing the plugin in use
- npm package.json for publishing
- Usage documentation with code examples
```

**需要自定义的变量：**
- 控件类型和行为
- 配置选项
- 发出的事件
- 位置

**预期输出格式：** JavaScript 插件文件、CSS、TypeScript 类型声明、演示页面和 package.json。

---

### 提示词 2 -- MapLibre 自定义图层插件

**上下文：** 你想创建一个 MapLibre GL JS 插件，渲染自定义图层类型。

**模板：**

```
Write a MapLibre GL JS plugin that adds a [layer type, e.g., "animated flow lines",
"heatmap with time slider", "3D extruded buildings with shadows"] layer.

Plugin API:
```js
const layer = new MaplibreGIS.[PluginName](options);
map.addControl(layer); // or map.addLayer(layer.getLayerSpec());
```

Data source: [GeoJSON / vector tiles / custom API endpoint]
Options:
- [option 1]: [type, default, description]
- [option 2]: [type, default, description]

Features:
- [describe rendering behavior]
- Smooth animations at 60fps using requestAnimationFrame
- Efficient rendering for up to [N] features
- Responds to map zoom and pan events
- Proper cleanup on remove

Include a complete working example with sample data.
```

**需要自定义的变量：**
- 图层类型和视觉行为
- 数据源类型
- 配置选项
- 性能目标（最大要素数量）

**预期输出格式：** JavaScript 插件、示例 HTML 页面和示例 GeoJSON 数据。

---

### 提示词 3 -- MapLibre GL JS 自定义控件

**上下文：** 你想创建一个可复用的 MapLibre GL JS 控件（TypeScript），为 Web 地图添加空间分析或 UI 功能。

**模板：**

```
Write a MapLibre GL JS custom control in TypeScript that implements
[control type, e.g., "a measurement tool" / "a spatial bookmarks manager" / "a layer switcher with opacity sliders"
/ "a coordinate format converter (DD, DMS, MGRS, UTM)" / "a draw-and-query tool"].

Control behavior:
[describe the full UX flow, e.g., "User clicks the control button to activate measurement mode.
Click on the map to add vertices. Double-click to finish. Display the total distance (geodesic)
in meters/km and the area (if polygon) in m²/hectares. Show running totals as the user draws.
Press Escape to cancel. Support undo (Ctrl+Z) for the last vertex."]

Requirements:
- Implement IControl interface: onAdd(map), onRemove(map), getDefaultPosition()
- Position: [topright / topleft / bottomright / bottomleft]
- TypeScript with strict mode, full type annotations
- Emit custom events using map.fire():
  - '[control]:start' — when the tool is activated
  - '[control]:update' — on each interaction (with interim results)
  - '[control]:complete' — when a measurement/action is finished (with final results)
- Support configuration via constructor options:
  ```typescript
  interface [ControlName]Options {
    units?: 'metric' | 'imperial';
    lineColor?: string;
    fillColor?: string;
    precision?: number;
    [additional options]
  }
  ```
- CSS: include a self-contained CSS stylesheet (no external dependencies)
- Accessibility: keyboard navigable, ARIA labels on buttons, focus management
- Mobile: touch events, appropriately sized tap targets (44px minimum)
- Cleanup: remove all event listeners and DOM elements in onRemove()

Project structure:
- src/index.ts — control class
- src/styles.css — scoped CSS
- dist/ — compiled JS + CSS
- package.json — with "main", "module", "types" fields
- tsconfig.json — targeting ES2020, MapLibre GL JS 4.x types
- A demo/index.html showing the control in use with a real map

Usage example in the README:
```typescript
import { [ControlName] } from '[package-name]';
const map = new maplibregl.Map({ ... });
map.addControl(new [ControlName]({ units: 'metric' }), 'top-right');
map.on('[control]:complete', (e) => console.log(e.detail));
```
```

**需要自定义的变量：**
- 控件类型和行为
- 发出的事件
- 配置选项
- MapLibre GL JS 目标版本

**预期输出格式：** TypeScript 源码、CSS、编译输出、package.json、演示页面。

---

## Python CLI 工具

### 提示词 3 -- Python CLI GIS 工具

**上下文：** 你有一些手动运行的 GIS 脚本，想把它们变成精美、可复用的命令行工具，具有规范的参数解析、帮助文本和错误处理。Click 或 Typer 是现代 Python CLI 框架。

**模板：**

```
Create a Python CLI tool using [Typer (0.9+) / Click (8.1+)] that performs
[operation, e.g., "batch reprojection of vector files" / "raster clipping to boundaries" /
"spatial join between two datasets" / "GeoJSON to GeoPackage conversion with validation"].

Tool name: [name, e.g., "gis-toolkit" or "spatial-convert"]

Commands (if multi-command tool):
1. [command name]: [description]
   - Arguments: [list positional args]
   - Options: [list optional flags with defaults]
2. [command name]: [description]
   - Arguments: ...
   - Options: ...
[... or single command if simple]

Example CLI usage:
```bash
# Single command example
spatial-convert reproject input.gpkg output.gpkg --from-crs EPSG:4326 --to-crs EPSG:32650

# Batch example
spatial-convert batch-reproject ./input_dir/ ./output_dir/ --to-crs EPSG:32650 --format gpkg --workers 4

# Validation example
spatial-convert validate input.gpkg --rules rules.yaml --report report.json
```

Requirements:
- Use Typer with type hints for auto-generated help text (or Click with decorators)
- Rich (13.0+) for colored terminal output, progress bars, and tables
- GeoPandas (0.14+) or Fiona (1.9+) for spatial I/O
- Structured logging using Python logging module (--verbose flag for debug level)
- Error handling: catch common GIS errors (CRS undefined, file not found, invalid geometry)
  and display user-friendly messages with suggestions
- Support both file paths and glob patterns as input (e.g., "*.shp")
- --dry-run flag that shows what would happen without executing
- --output-format option: gpkg, geojson, shp, parquet
- Exit codes: 0 success, 1 error, 2 validation failure

Project structure:
- src/[package_name]/__init__.py
- src/[package_name]/cli.py — CLI entry point
- src/[package_name]/core.py — business logic (testable without CLI)
- src/[package_name]/validators.py — validation functions
- tests/test_core.py — pytest tests for core logic
- tests/test_cli.py — CLI integration tests using CliRunner
- pyproject.toml — with [project.scripts] entry point: [tool-name] = "[package]:cli.app"
- README.md with installation and usage examples

The tool should be installable via: pip install . && [tool-name] --help
```

**需要自定义的变量：**
- CLI 框架（Typer 或 Click）
- 工具名称和命令
- GIS 操作内容
- 输入/输出格式选项
- 项目结构偏好

**预期输出格式：** 完整的 Python 包，包含 CLI、核心逻辑、测试和 pyproject.toml。

---

## VS Code GIS 扩展

### 提示词 1 -- GIS 文件语法支持

**上下文：** 你想创建一个 VS Code 扩展，为 GIS 文件格式提供语法高亮、验证或预览功能。

**模板：**

```
Create a VS Code extension that provides support for [file format, e.g., SLD / QML / GeoJSON / Mapbox Style JSON].

Features:
1. Syntax highlighting using a TextMate grammar (.tmLanguage.json)
2. Schema validation (report errors inline) using [JSON Schema / XML Schema]
3. Autocompletion for [keywords / property names / CRS codes / color values]
4. Hover information for [properties / functions / CRS definitions]
5. A preview panel that renders [the styled map / the geometry on a simple map]
6. Snippets for common patterns (e.g., a basic SLD rule, a Mapbox layer definition)

Extension structure:
- package.json with contributes: languages, grammars, jsonValidation, commands, snippets
- src/extension.ts with activate/deactivate
- syntaxes/ for grammar files
- schemas/ for validation schemas
- snippets/ for snippet definitions

Target VS Code engine: ^[version, e.g., 1.85.0]
Language: TypeScript
Bundler: esbuild
```

**需要自定义的变量：**
- 目标文件格式
- 功能集（语法、验证、补全、预览）
- VS Code 引擎版本

**预期输出格式：** 完整的扩展项目结构，包含所有源文件。

---

### 提示词 2 -- GIS 生产力扩展

**上下文：** 你想构建一个 VS Code 扩展来帮助 GIS 开发者提高生产力。

**模板：**

```
Create a VS Code extension called "[name]" that helps GIS developers by providing:

1. [Feature: e.g., "CRS lookup command — search EPSG codes and insert WKT/PROJ strings"]
2. [Feature: e.g., "GeoJSON preview — render GeoJSON files on an interactive map in a webview panel"]
3. [Feature: e.g., "Coordinate conversion — select coordinates in the editor and convert between formats"]
4. [Feature: e.g., "Quick documentation — hover over PyQGIS/ArcPy functions to see API docs"]

For each feature, implement:
- A command registered in package.json
- Keyboard shortcut (customizable)
- Status bar item if applicable
- Settings in contributes.configuration

Use the VS Code Webview API for any map rendering (embed Leaflet in the webview).
Use the VS Code Language Server Protocol for hover/completion if needed.

Include test files using @vscode/test-electron.
```

**需要自定义的变量：**
- 扩展名称和功能列表
- 目标 GIS 库的文档
- 键盘快捷键

**预期输出格式：** TypeScript 扩展项目，包含所有功能的实现。

---

[返回 AI 提示词](README.md) · [返回主 README](../README.md)
