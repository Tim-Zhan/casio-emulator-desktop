# 第三方组件与版权说明

本项目包含或链接了以下第三方成果，版权归各自权利人所有。

## 1. CasioEmuNeo — 模拟核心

- 来源：https://github.com/casiosoft/CasioEmuNeo （开源卡西欧计算器模拟器）
- 许可：GNU Lesser General Public License v2.1
- 用途：CPU、内存管理单元、液晶控制器、键盘矩阵、外设的指令级模拟
- 本项目的改动：不修改核心算法。仅在其外部增加多实例宿主、面板布局、DPI 适配、液晶对比度校准与渲染兼容层。核心以独立可执行文件（`CasioEmuNeu.exe`）形式分发，符合 LGPL 关于动态链接/独立进程的要求。
- LGPL-2.1 全文：https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html

## 2. 卡西欧 ROM 与界面素材

- `fx991cnx/rom.bin`、`fx991cncw/rom.bin` —— 卡西欧 fx-991CN X / fx-991CN CW 的原机固件镜像
- `interface.png`、`model.lua` —— 配套的界面图片与机型描述脚本
- `CASIO`、`CLASSWIZ`、`fx-991CN X`、`fx-991CN CW` 为卡西欧计算机株式会社的商标

这些文件的版权归 **CASIO Computer Co., Ltd.** 所有。本项目不主张对其的任何权利，仅作为**学习、研究与怀旧用途**随模拟器一同提供，不得用于商业用途。如果你是权利人并要求移除，请开 issue，我们会立即删除相关内容。

## 3. Dear ImGui

- 来源：https://github.com/ocornut/imgui
- 许可：MIT
- 用途：宿主界面（设置面板、下拉框等）绘制

## 4. UniFont

- 许可：GPL + 字体嵌入例外
- 用途：界面与文字渲染的 Unicode 字体回退

## 5. 本项目自有代码

`CasioDualCalc.exe`（宿主程序）的源代码逻辑由本项目编写，以 MIT 许可发布，详见 [LICENSE](LICENSE)。
