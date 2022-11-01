# 2022年10月已知问题更新
_**日期：2022年11月1日**_

已知问题在BUI OS层已修复
* 如果开发者已经拿到最新系统版本的蓝鲸设备，可以直接选择Single-pass/Multi-view渲染模式打包和调试；
* 如果开发者暂时未获取最新刷机版本的蓝鲸设备，可以先用Multi-pass在本地进行打包调试，后选择到Single-pass模式打包并提交给到蓝鲸的测试验收的技术支持人员。

<br/>

# V1.0.1

**_发布日期:  2022年10月14日_**

更新范围：
* BlooXR手柄新增震动接口：
    * void SetCustomDataSource()，支持普通震动效果的定义，不需要开发者额外设计震动效果文件（he文件）。
* 支持第三方空间音频插件

已知问题:

最新BUI版本中，single-pass instanced/multi-view渲染模式出现必现crash问题。开发者需要在项目中选择OpenXR的Multi-pass渲染模式进行项目开发和渲染优化。该问题，BLOOXR会尽快在接下来的系统版本中解决。

<br/>

---

# V1.0.0

**_发布时间：2022年9月28日_**

支持功能：
* 支持使用OPenXR unity Plug-in；
* 支持6Dof模式；
* BlooXR已支持的OpenXR interaction profiles：
    * Oculus touch controller profile
    * BlooXR touch controller profile
* 支持Vulkan， OpenGL ES图形渲染引擎；
* 支持多视图渲染：Single-pass instanced/Multi-view, Multi-pass渲染模式；
* 支持BlooXR定制马达的手柄震动效果调试；

更新范围：
* 新增BlooXR定制马达的手柄震动开发接口；

<br/>

---

# V0.0.2

**_发布时间：2022年9月22日_**

支持功能：
* 支持使用OPenXR unity Plug-in；
* 支持6Dof模式；
* BlooXR已支持的OpenXR interaction profiles：
    * Oculus touch controller profile
    * BlooXR touch controller profile
* 支持Vulkan， OpenGL ES图形渲染引擎；
* 支持多视图渲染：Single-pass instanced/Multi-view, Multi-pass渲染模式；


