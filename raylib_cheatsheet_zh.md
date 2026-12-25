# raylib API 中文速查表（重译版）

> 基于官方英文速查表 **v6.2** 逐条重新翻译，覆盖全部 **619 个函数、35 个结构体、26 个颜色宏**。  
> 原文：<https://www.raylib.com/cheatsheet/cheatsheet.html> ｜ 生成日期：2026-12-26  
> 配套交互版（多窗口 / 深浅色 / 搜索）：`raylib_cheatsheet_zh.html`

## 命名规律速记

| 后缀 / 关键词 | 含义 |
|---|---|
| `V` | Vector 版本，用 `Vector2/3` 传参 |
| `Ex` | 扩展参数版本（更多控制项） |
| `Pro` | 高级参数版本（原点、旋转、目标矩形等） |
| `Rec` | 用 `Rectangle` 定义区域 |
| `Lines` / `Wires` | 2D 轮廓 / 3D 线框 |
| `Load` / `Unload` | 加载 / 卸载（成对使用，注意释放） |
| `Gen` | 程序化生成 |
| `Image*` vs `Texture*` | 内存(RAM)中的图像 vs 显存(VRAM)中的纹理 |

## 目录

- [rcore · 核心模块 · 窗口 / 绘图 / 输入 / 文件 / 计时](#mod-core)
    - [窗口相关功能](#core-s0)
    - [光标相关功能](#core-s1)
    - [绘图相关功能](#core-s2)
    - [VR 立体配置功能（VR 模拟器）](#core-s3)
    - [着色器管理功能](#core-s4)
    - [屏幕空间相关功能](#core-s5)
    - [计时相关功能](#core-s6)
    - [自定义帧控制功能](#core-s7)
    - [随机数生成功能](#core-s8)
    - [杂项功能](#core-s9)
    - [日志系统](#core-s10)
    - [内存管理（内部分配器）](#core-s11)
    - [文件系统管理功能](#core-s12)
    - [文件访问自定义回调](#core-s13)
    - [文件操作功能](#core-s14)
    - [压缩/编码功能](#core-s15)
    - [自动化事件功能](#core-s16)
    - [输入相关功能：键盘](#core-s17)
    - [输入相关功能：游戏手柄](#core-s18)
    - [输入相关功能：鼠标](#core-s19)
    - [输入相关功能：触摸](#core-s20)
    - [手势与触摸处理功能（模块：rgestures）](#core-s21)
    - [相机系统功能（模块：rcamera）](#core-s22)
- [rshapes · 形状模块 · 2D 基本形状 / 样条 / 碰撞](#mod-shapes)
- [rtextures · 纹理模块 · 图像 / 纹理 / 颜色](#mod-textures)
- [rtext · 文本模块 · 字体 / 文本 / 码点 / 字符串](#mod-text)
- [rmodels · 模型模块 · 3D 形状 / 模型 / 网格 / 材质 / 动画](#mod-models)
- [raudio · 音频模块 · 设备 / 音效 / 音乐 / 音频流](#mod-audio)
- [数据结构 structs](#mod-structs)
- [颜色宏 colors](#mod-colors)

<a id="mod-core"></a>

## rcore · 核心模块 · 窗口 / 绘图 / 输入 / 文件 / 计时

<a id="core-s0"></a>

### 窗口相关功能

| 函数签名 | 说明 |
|---|---|
| `void InitWindow(int width, int height, const char *title);` | 初始化窗口和 OpenGL 上下文 |
| `void CloseWindow(void);` | 关闭窗口并卸载 OpenGL 上下文 |
| `bool WindowShouldClose(void);` | 检查程序是否应关闭（按下 ESC 或点击窗口关闭按钮） |
| `bool IsWindowReady(void);` | 检查窗口是否已成功初始化 |
| `bool IsWindowFullscreen(void);` | 检查窗口当前是否全屏 |
| `bool IsWindowHidden(void);` | 检查窗口当前是否隐藏 |
| `bool IsWindowMinimized(void);` | 检查窗口当前是否最小化 |
| `bool IsWindowMaximized(void);` | 检查窗口当前是否最大化 |
| `bool IsWindowFocused(void);` | 检查窗口当前是否获得焦点 |
| `bool IsWindowResized(void);` | 检查窗口上一帧是否被调整大小 |
| `bool IsWindowState(unsigned int flag);` | 检查某个窗口状态标志是否已启用 |
| `void SetWindowState(unsigned int flags);` | 用标志设置窗口配置状态 |
| `void ClearWindowState(unsigned int flags);` | 清除窗口配置状态标志 |
| `void ToggleFullscreen(void);` | 切换全屏/窗口模式，并调整显示器分辨率以匹配窗口 |
| `void ToggleBorderlessWindowed(void);` | 切换无边框窗口模式，调整窗口大小以匹配显示器分辨率 |
| `void MaximizeWindow(void);` | 最大化窗口（需窗口可调整大小） |
| `void MinimizeWindow(void);` | 最小化窗口（需窗口可调整大小） |
| `void RestoreWindow(void);` | 从最小化/最大化状态还原窗口 |
| `void SetWindowIcon(Image image);` | 设置窗口图标（单张图像，RGBA 32 位） |
| `void SetWindowIcons(Image *images, int count);` | 设置窗口图标（多张图像，RGBA 32 位） |
| `void SetWindowTitle(const char *title);` | 设置窗口标题 |
| `void SetWindowPosition(int x, int y);` | 设置窗口在屏幕上的位置 |
| `void SetWindowMonitor(int monitor);` | 设置当前窗口所在的显示器 |
| `void SetWindowMinSize(int width, int height);` | 设置窗口最小尺寸（配合 FLAG_WINDOW_RESIZABLE） |
| `void SetWindowMaxSize(int width, int height);` | 设置窗口最大尺寸（配合 FLAG_WINDOW_RESIZABLE） |
| `void SetWindowSize(int width, int height);` | 设置窗口尺寸 |
| `void SetWindowOpacity(float opacity);` | 设置窗口不透明度 [0.0f..1.0f] |
| `void SetWindowFocused(void);` | 让窗口获得焦点 |
| `void *GetWindowHandle(void);` | 获取原生窗口句柄 |
| `int GetScreenWidth(void);` | 获取当前屏幕宽度 |
| `int GetScreenHeight(void);` | 获取当前屏幕高度 |
| `int GetRenderWidth(void);` | 获取当前渲染宽度（考虑 HiDPI） |
| `int GetRenderHeight(void);` | 获取当前渲染高度（考虑 HiDPI） |
| `int GetMonitorCount(void);` | 获取已连接显示器数量 |
| `int GetCurrentMonitor(void);` | 获取窗口当前所在的显示器 |
| `Vector2 GetMonitorPosition(int monitor);` | 获取指定显示器的位置 |
| `int GetMonitorWidth(int monitor);` | 获取指定显示器宽度（当前视频模式） |
| `int GetMonitorHeight(int monitor);` | 获取指定显示器高度（当前视频模式） |
| `int GetMonitorPhysicalWidth(int monitor);` | 获取指定显示器物理宽度（毫米） |
| `int GetMonitorPhysicalHeight(int monitor);` | 获取指定显示器物理高度（毫米） |
| `int GetMonitorRefreshRate(int monitor);` | 获取指定显示器刷新率 |
| `Vector2 GetWindowPosition(void);` | 获取窗口在显示器上的 XY 位置 |
| `Vector2 GetWindowScaleDPI(void);` | 获取窗口 DPI 缩放系数 |
| `const char *GetMonitorName(int monitor);` | 获取指定显示器的可读名称（UTF-8 编码） |
| `void SetClipboardText(const char *text);` | 设置剪贴板文本 |
| `const char *GetClipboardText(void);` | 获取剪贴板文本 |
| `Image GetClipboardImage(void);` | 获取剪贴板图像 |
| `void EnableEventWaiting(void);` | 启用事件等待：在 EndDrawing() 处等待事件，不自动轮询 |
| `void DisableEventWaiting(void);` | 禁用事件等待：自动轮询事件 |

<a id="core-s1"></a>

### 光标相关功能

| 函数签名 | 说明 |
|---|---|
| `void ShowCursor(void);` | 显示光标 |
| `void HideCursor(void);` | 隐藏光标 |
| `bool IsCursorHidden(void);` | 检查光标是否不可见 |
| `void EnableCursor(void);` | 启用光标（解除锁定） |
| `void DisableCursor(void);` | 禁用光标（锁定光标） |
| `bool IsCursorOnScreen(void);` | 检查光标是否在屏幕内 |

<a id="core-s2"></a>

### 绘图相关功能

| 函数签名 | 说明 |
|---|---|
| `void ClearBackground(Color color);` | 用指定颜色清空背景（帧缓冲） |
| `void BeginDrawing(void);` | 开始画布（帧缓冲）绘制 |
| `void EndDrawing(void);` | 结束画布绘制并交换缓冲区（双缓冲） |
| `void BeginMode2D(Camera2D camera);` | 使用自定义相机开始 2D 模式 |
| `void EndMode2D(void);` | 结束自定义相机 2D 模式 |
| `void BeginMode3D(Camera3D camera);` | 使用自定义相机开始 3D 模式 |
| `void EndMode3D(void);` | 结束 3D 模式，回到默认 2D 正交模式 |
| `void BeginTextureMode(RenderTexture2D target);` | 开始向渲染纹理绘制 |
| `void EndTextureMode(void);` | 结束向渲染纹理绘制 |
| `void BeginShaderMode(Shader shader);` | 开始自定义着色器绘制 |
| `void EndShaderMode(void);` | 结束自定义着色器绘制（恢复默认着色器） |
| `void BeginBlendMode(int mode);` | 开始混合模式（alpha、加法、乘法、减法、自定义） |
| `void EndBlendMode(void);` | 结束混合模式（重置为默认 alpha 混合） |
| `void BeginScissorMode(int x, int y, int width, int height);` | 开始裁剪模式（限定后续绘制的屏幕区域） |
| `void EndScissorMode(void);` | 结束裁剪模式 |
| `void BeginVrStereoMode(VrStereoConfig config);` | 开始立体渲染（需 VR 模拟器） |
| `void EndVrStereoMode(void);` | 结束立体渲染（需 VR 模拟器） |

<a id="core-s3"></a>

### VR 立体配置功能（VR 模拟器）

| 函数签名 | 说明 |
|---|---|
| `VrStereoConfig LoadVrStereoConfig(VrDeviceInfo device);` | 按 VR 模拟器设备参数加载 VR 立体配置 |
| `void UnloadVrStereoConfig(VrStereoConfig config);` | 卸载 VR 立体配置 |

<a id="core-s4"></a>

### 着色器管理功能

> 注意：OpenGL 1.1 上不支持着色器功能

| 函数签名 | 说明 |
|---|---|
| `Shader LoadShader(const char *vsFileName, const char *fsFileName);` | 从文件加载着色器并绑定默认位置 |
| `Shader LoadShaderFromMemory(const char *vsCode, const char *fsCode);` | 从代码字符串加载着色器并绑定默认位置 |
| `bool IsShaderValid(Shader shader);` | 检查着色器是否有效（已加载到 GPU） |
| `int GetShaderLocation(Shader shader, const char *uniformName);` | 获取着色器 uniform 变量位置 |
| `int GetShaderLocationAttrib(Shader shader, const char *attribName);` | 获取着色器 attribute 属性位置 |
| `void SetShaderValue(Shader shader, int locIndex, const void *value, int uniformType);` | 设置着色器 uniform 值 |
| `void SetShaderValueV(Shader shader, int locIndex, const void *value, int uniformType, int count);` | 设置着色器 uniform 数组值 |
| `void SetShaderValueMatrix(Shader shader, int locIndex, Matrix mat);` | 设置着色器 uniform 值（4x4 矩阵） |
| `void SetShaderValueTexture(Shader shader, int locIndex, Texture2D texture);` | 设置着色器 uniform 并绑定纹理（sampler2d） |
| `void UnloadShader(Shader shader);` | 从 GPU 显存（VRAM）卸载着色器 |

<a id="core-s5"></a>

### 屏幕空间相关功能

| 函数签名 | 说明 |
|---|---|
| `Ray GetScreenToWorldRay(Vector2 position, Camera camera);` | 由屏幕坐标（如鼠标位置）获取射线 |
| `Ray GetScreenToWorldRayEx(Vector2 position, Camera camera, int width, int height);` | 由视口内屏幕坐标（如鼠标位置）获取射线 |
| `Vector2 GetWorldToScreen(Vector3 position, Camera camera);` | 将 3D 世界坐标转换为屏幕坐标 |
| `Vector2 GetWorldToScreenEx(Vector3 position, Camera camera, int width, int height);` | 将 3D 世界坐标转换为指定尺寸视口的屏幕坐标 |
| `Vector2 GetWorldToScreen2D(Vector2 position, Camera2D camera);` | 将 2D 相机世界坐标转换为屏幕坐标 |
| `Vector2 GetScreenToWorld2D(Vector2 position, Camera2D camera);` | 将 2D 相机屏幕坐标转换为世界坐标 |
| `Matrix GetCameraMatrix(Camera camera);` | 获取相机变换矩阵（视图矩阵） |
| `Matrix GetCameraMatrix2D(Camera2D camera);` | 获取 2D 相机变换矩阵 |

<a id="core-s6"></a>

### 计时相关功能

| 函数签名 | 说明 |
|---|---|
| `void SetTargetFPS(int fps);` | 设置目标帧率（上限） |
| `float GetFrameTime(void);` | 获取上一帧耗时（秒，即 delta time） |
| `double GetTime(void);` | 获取自 InitWindow() 以来经过的时间（秒） |
| `int GetFPS(void);` | 获取当前帧率 |

<a id="core-s7"></a>

### 自定义帧控制功能

> 注意：这些函数面向希望完全掌控帧处理流程的高级用户
> 默认情况下 EndDrawing() 会完成：绘制全部内容 + SwapScreenBuffer() + 管理帧计时 + PollInputEvents()
> 若要手动控制帧流程，请在 config.h 中启用 SUPPORT_CUSTOM_FRAME_CONTROL

| 函数签名 | 说明 |
|---|---|
| `void SwapScreenBuffer(void);` | 交换前后缓冲区（显示画面） |
| `void PollInputEvents(void);` | 注册所有输入事件 |
| `void WaitTime(double seconds);` | 等待一段时间（暂停程序执行） |

<a id="core-s8"></a>

### 随机数生成功能

| 函数签名 | 说明 |
|---|---|
| `void SetRandomSeed(unsigned int seed);` | 设置随机数生成器种子 |
| `int GetRandomValue(int min, int max);` | 获取 [min, max] 范围内的随机值（含两端） |
| `int *LoadRandomSequence(unsigned int count, int min, int max);` | 加载不重复的随机数序列 |
| `void UnloadRandomSequence(int *sequence);` | 卸载随机数序列 |

<a id="core-s9"></a>

### 杂项功能

| 函数签名 | 说明 |
|---|---|
| `void TakeScreenshot(const char *fileName);` | 截取当前屏幕（文件扩展名决定格式） |
| `void SetConfigFlags(unsigned int flags);` | 设置初始化配置标志（参见 FLAGS） |
| `void OpenURL(const char *url);` | 用系统默认浏览器打开 URL（如可用） |

<a id="core-s10"></a>

### 日志系统

| 函数签名 | 说明 |
|---|---|
| `void SetTraceLogLevel(int logLevel);` | 设置日志输出的最低级别（阈值） |
| `void TraceLog(int logLevel, const char *text, ...);` | 输出日志（LOG_DEBUG、LOG_INFO、LOG_WARNING、LOG_ERROR…） |
| `void SetTraceLogCallback(TraceLogCallback callback);` | 设置自定义日志回调 |

<a id="core-s11"></a>

### 内存管理（内部分配器）

| 函数签名 | 说明 |
|---|---|
| `void *MemAlloc(unsigned int size);` | 内部内存分配 |
| `void *MemRealloc(void *ptr, unsigned int size);` | 内部内存重新分配 |
| `void MemFree(void *ptr);` | 释放内部内存 |

<a id="core-s12"></a>

### 文件系统管理功能

| 函数签名 | 说明 |
|---|---|
| `unsigned char *LoadFileData(const char *fileName, int *dataSize);` | 读取文件数据为字节数组 |
| `void UnloadFileData(unsigned char *data);` | 卸载 LoadFileData() 分配的文件数据 |
| `bool SaveFileData(const char *fileName, const void *data, int dataSize);` | 将字节数组写入文件，成功返回 true |
| `bool ExportDataAsCode(const unsigned char *data, int dataSize, const char *fileName);` | 将数据导出为代码文件（.h），成功返回 true |
| `char *LoadFileText(const char *fileName);` | 读取文件文本，返回以 '\0' 结尾的字符串 |
| `void UnloadFileText(char *text);` | 卸载 LoadFileText() 分配的文本数据 |
| `bool SaveFileText(const char *fileName, const char *text);` | 将文本写入文件（须以 '\0' 结尾），成功返回 true |

<a id="core-s13"></a>

### 文件访问自定义回调

> 警告：回调设置面向高级用户

| 函数签名 | 说明 |
|---|---|
| `void SetLoadFileDataCallback(LoadFileDataCallback callback);` | 设置自定义文件二进制数据加载器 |
| `void SetSaveFileDataCallback(SaveFileDataCallback callback);` | 设置自定义文件二进制数据保存器 |
| `void SetLoadFileTextCallback(LoadFileTextCallback callback);` | 设置自定义文件文本加载器 |
| `void SetSaveFileTextCallback(SaveFileTextCallback callback);` | 设置自定义文件文本保存器 |

<a id="core-s14"></a>

### 文件操作功能

| 函数签名 | 说明 |
|---|---|
| `int FileRename(const char *fileName, const char *fileRename);` | 重命名文件（如存在），成功返回 0 |
| `int FileRemove(const char *fileName);` | 删除文件（如存在），成功返回 0 |
| `int FileCopy(const char *srcPath, const char *dstPath);` | 复制文件到另一路径（目标路径不存在则创建），成功返回 0 |
| `int FileMove(const char *srcPath, const char *dstPath);` | 移动文件到另一目录（目标路径不存在则创建），成功返回 0 |
| `int FileTextReplace(const char *fileName, const char *search, const char *replacement);` | 替换文件中的文本，成功返回 0 |
| `int FileTextFindIndex(const char *fileName, const char *search);` | 查找文件中文本的位置，未找到返回 -1 |
| `bool FileExists(const char *fileName);` | 检查文件是否存在 |
| `bool DirectoryExists(const char *dirPath);` | 检查目录是否存在 |
| `bool IsFileExtension(const char *fileName, const char *ext);` | 检查文件扩展名（建议带点：.png、.wav） |
| `bool IsFileHidden(const char *filePath);` | 检查路径（文件或目录）是否被系统隐藏 |
| `int GetFileLength(const char *fileName);` | 获取文件字节数（注：GetFileSize() 与 windows.h 冲突） |
| `long GetFileModTime(const char *fileName);` | 获取文件修改时间（最后写入时间） |
| `const char *GetFileExtension(const char *fileName);` | 获取文件名中扩展名的指针（含点：'.png'） |
| `const char *GetFileName(const char *filePath);` | 获取路径中文件名的指针 |
| `const char *GetFileNameWithoutExt(const char *filePath);` | 获取不含扩展名的文件名（使用静态字符串） |
| `const char *GetDirectoryPath(const char *filePath);` | 获取带路径文件名的完整路径（使用静态字符串） |
| `const char *GetPrevDirectoryPath(const char *dirPath);` | 获取给定路径的上一级目录（使用静态字符串） |
| `const char *GetWorkingDirectory(void);` | 获取当前工作目录（使用静态字符串） |
| `const char *GetApplicationDirectory(void);` | 获取运行中程序所在目录（使用静态字符串） |
| `int MakeDirectory(const char *dirPath);` | 创建目录（含所需完整路径），成功返回 0 |
| `bool ChangeDirectory(const char *dirPath);` | 切换工作目录，成功返回 0 |
| `bool IsPathFile(const char *path);` | 检查路径是否指向文件 |
| `bool IsPathDirectory(const char *path);` | 检查路径是否指向目录 |
| `bool IsPathAbsolute(const char *path);` | 检查是否为绝对路径 |
| `bool IsFileNameValid(const char *fileName);` | 检查文件名在当前平台/系统是否合法 |
| `FilePathList LoadDirectoryFiles(const char *dirPath);` | 加载目录内文件路径（含文件与目录，不扫描子目录） |
| `FilePathList LoadDirectoryFilesEx(const char *basePath, const char *filter, bool scanSubdirs);` | 按扩展名过滤加载目录文件路径，可扫描子目录；过滤示例：'*.*'、'FILES*'、'DIRS*' |
| `void UnloadDirectoryFiles(FilePathList files);` | 卸载文件路径列表 |
| `bool IsFileDropped(void);` | 检查是否有文件被拖入窗口 |
| `FilePathList LoadDroppedFiles(void);` | 加载拖入窗口的文件路径 |
| `void UnloadDroppedFiles(FilePathList files);` | 卸载拖入的文件路径 |
| `unsigned int GetDirectoryFileCount(const char *dirPath);` | 获取目录内文件数量 |
| `unsigned int GetDirectoryFileCountEx(const char *basePath, const char *filter, bool scanSubdirs);` | 按扩展名过滤并递归扫描获取目录文件数；过滤串含 'DIR' 时计入目录 |

<a id="core-s15"></a>

### 压缩/编码功能

| 函数签名 | 说明 |
|---|---|
| `unsigned char *CompressData(const unsigned char *data, int dataSize, int *compDataSize);` | 压缩数据（DEFLATE 算法），内存须用 MemFree() 释放 |
| `unsigned char *DecompressData(const unsigned char *compData, int compDataSize, int *dataSize);` | 解压数据（DEFLATE 算法），内存须用 MemFree() 释放 |
| `char *EncodeDataBase64(const unsigned char *data, int dataSize, int *outputSize);` | 将数据编码为 Base64 字符串（含 NULL 结尾），内存须用 MemFree() 释放 |
| `unsigned char *DecodeDataBase64(const char *text, int *outputSize);` | 解码 Base64 字符串（须以 NULL 结尾），内存须用 MemFree() 释放 |
| `unsigned int ComputeCRC32(const unsigned char *data, int dataSize);` | 计算 CRC32 校验值 |
| `unsigned int *ComputeMD5(const unsigned char *data, int dataSize);` | 计算 MD5 哈希，返回静态 int[4]（16 字节） |
| `unsigned int *ComputeSHA1(const unsigned char *data, int dataSize);` | 计算 SHA1 哈希，返回静态 int[5]（20 字节） |
| `unsigned int *ComputeSHA256(const unsigned char *data, int dataSize);` | 计算 SHA256 哈希，返回静态 int[8]（32 字节） |

<a id="core-s16"></a>

### 自动化事件功能

| 函数签名 | 说明 |
|---|---|
| `AutomationEventList LoadAutomationEventList(const char *fileName);` | 从文件加载自动化事件列表；传 NULL 创建空列表，容量为 MAX_AUTOMATION_EVENTS |
| `void UnloadAutomationEventList(AutomationEventList list);` | 卸载自动化事件列表 |
| `bool ExportAutomationEventList(AutomationEventList list, const char *fileName);` | 将自动化事件列表导出为文本文件 |
| `void SetAutomationEventList(AutomationEventList *list);` | 设置用于录制的自动化事件列表 |
| `void SetAutomationEventBaseFrame(int frame);` | 设置开始录制的基准帧 |
| `void StartAutomationEventRecording(void);` | 开始录制自动化事件（须先设置事件列表） |
| `void StopAutomationEventRecording(void);` | 停止录制自动化事件 |
| `void PlayAutomationEvent(AutomationEvent event);` | 回放一条已录制的自动化事件 |

<a id="core-s17"></a>

### 输入相关功能：键盘

| 函数签名 | 说明 |
|---|---|
| `bool IsKeyPressed(int key);` | 检查按键是否刚按下（单次触发） |
| `bool IsKeyPressedRepeat(int key);` | 检查按键是否重复触发（按住重复） |
| `bool IsKeyDown(int key);` | 检查按键是否正被按住 |
| `bool IsKeyReleased(int key);` | 检查按键是否刚松开（单次触发） |
| `bool IsKeyUp(int key);` | 检查按键是否未被按下 |
| `int GetKeyPressed(void);` | 获取按下的键（键码），多次调用取空队列，队列为空返回 0 |
| `int GetCharPressed(void);` | 获取输入的字符（Unicode），多次调用取空队列，队列为空返回 0 |
| `const char *GetKeyName(int key);` | 获取 QWERTY 键在当前键盘布局下的名称（如 AZERTY 布局下 KEY_A 返回 'q'） |
| `void SetExitKey(int key);` | 设置退出程序的按键（默认 ESC） |

<a id="core-s18"></a>

### 输入相关功能：游戏手柄

| 函数签名 | 说明 |
|---|---|
| `bool IsGamepadAvailable(int gamepad);` | 检查游戏手柄是否可用 |
| `const char *GetGamepadName(int gamepad);` | 获取手柄内部名称 ID |
| `bool IsGamepadButtonPressed(int gamepad, int button);` | 检查手柄按钮是否刚按下（单次触发） |
| `bool IsGamepadButtonDown(int gamepad, int button);` | 检查手柄按钮是否正被按住 |
| `bool IsGamepadButtonReleased(int gamepad, int button);` | 检查手柄按钮是否刚松开（单次触发） |
| `bool IsGamepadButtonUp(int gamepad, int button);` | 检查手柄按钮是否未被按下 |
| `int GetGamepadButtonPressed(void);` | 获取最后按下的手柄按钮 |
| `int GetGamepadAxisCount(int gamepad);` | 获取手柄摇杆轴数量 |
| `float GetGamepadAxisMovement(int gamepad, int axis);` | 获取手柄某轴的移动值 |
| `int SetGamepadMappings(const char *mappings);` | 设置内部手柄映射（SDL_GameControllerDB 格式） |
| `void SetGamepadVibration(int gamepad, float leftMotor, float rightMotor, float duration);` | 设置手柄双侧马达震动（时长单位：秒） |

<a id="core-s19"></a>

### 输入相关功能：鼠标

| 函数签名 | 说明 |
|---|---|
| `bool IsMouseButtonPressed(int button);` | 检查鼠标键是否刚按下（单次触发） |
| `bool IsMouseButtonDown(int button);` | 检查鼠标键是否正被按住 |
| `bool IsMouseButtonReleased(int button);` | 检查鼠标键是否刚松开（单次触发） |
| `bool IsMouseButtonUp(int button);` | 检查鼠标键是否未被按下 |
| `int GetMouseX(void);` | 获取鼠标 X 坐标 |
| `int GetMouseY(void);` | 获取鼠标 Y 坐标 |
| `Vector2 GetMousePosition(void);` | 获取鼠标 XY 坐标 |
| `Vector2 GetMouseDelta(void);` | 获取帧间鼠标位移 |
| `void SetMousePosition(int x, int y);` | 设置鼠标位置 |
| `void SetMouseOffset(int offsetX, int offsetY);` | 设置鼠标偏移 |
| `void SetMouseScale(float scaleX, float scaleY);` | 设置鼠标缩放 |
| `float GetMouseWheelMove(void);` | 获取滚轮滚动量（取 X/Y 中较大者） |
| `Vector2 GetMouseWheelMoveV(void);` | 获取滚轮 X、Y 两方向滚动量 |
| `void SetMouseCursor(int cursor);` | 设置鼠标光标样式 |

<a id="core-s20"></a>

### 输入相关功能：触摸

| 函数签名 | 说明 |
|---|---|
| `int GetTouchX(void);` | 获取触摸点 0 的 X 坐标（相对屏幕尺寸） |
| `int GetTouchY(void);` | 获取触摸点 0 的 Y 坐标（相对屏幕尺寸） |
| `Vector2 GetTouchPosition(int index);` | 获取指定索引触摸点的 XY 坐标（相对屏幕尺寸） |
| `int GetTouchPointId(int index);` | 获取指定索引触摸点的标识符 |
| `int GetTouchPointCount(void);` | 获取触摸点数量 |

<a id="core-s21"></a>

### 手势与触摸处理功能（模块：rgestures）

| 函数签名 | 说明 |
|---|---|
| `void SetGesturesEnabled(unsigned int flags);` | 用标志启用一组手势 |
| `bool IsGestureDetected(unsigned int gesture);` | 检查是否检测到指定手势 |
| `int GetGestureDetected(void);` | 获取最近检测到的手势 |
| `float GetGestureHoldDuration(void);` | 获取手势长按时长（秒） |
| `Vector2 GetGestureDragVector(void);` | 获取手势拖动向量 |
| `float GetGestureDragAngle(void);` | 获取手势拖动角度 |
| `Vector2 GetGesturePinchVector(void);` | 获取手势捏合增量 |
| `float GetGesturePinchAngle(void);` | 获取手势捏合角度 |

<a id="core-s22"></a>

### 相机系统功能（模块：rcamera）

| 函数签名 | 说明 |
|---|---|
| `void UpdateCamera(Camera *camera, int mode);` | 按所选模式更新相机位置 |
| `void UpdateCameraPro(Camera *camera, Vector3 movement, Vector3 rotation, float zoom);` | 更新相机移动/旋转（手动控制） |

<a id="mod-shapes"></a>

## rshapes · 形状模块 · 2D 基本形状 / 样条 / 碰撞

<a id="shapes-s0"></a>

### 形状绘制纹理设置

> 提示：使用基本形状 + 单一字体时，把字体字符的白色矩形定义为形状纹理，可让全部内容在一次绘制调用（draw call）中完成

| 函数签名 | 说明 |
|---|---|
| `void SetShapesTexture(Texture2D texture, Rectangle rec);` | 设置形状绘制所用的纹理及源矩形 |
| `Texture2D GetShapesTexture(void);` | 获取形状绘制所用的纹理 |
| `Rectangle GetShapesTextureRectangle(void);` | 获取形状绘制所用的纹理源矩形 |

<a id="shapes-s1"></a>

### 基本形状绘制功能

| 函数签名 | 说明 |
|---|---|
| `void DrawPixel(int posX, int posY, Color color);` | 绘制像素（基于几何体，可能较慢，慎用） |
| `void DrawPixelV(Vector2 position, Color color);` | 绘制像素（向量版；基于几何体，可能较慢） |
| `void DrawLine(int startPosX, int startPosY, int endPosX, int endPosY, Color color);` | 绘制线段 |
| `void DrawLineV(Vector2 startPos, Vector2 endPos, Color color);` | 绘制线段（使用 GL 线条） |
| `void DrawLineEx(Vector2 startPos, Vector2 endPos, float thick, Color color);` | 绘制指定粗细的线段（用三角形/四边形实现） |
| `void DrawLineStrip(const Vector2 *points, int pointCount, Color color);` | 绘制连续折线（使用 GL 线条） |
| `void DrawLineBezier(Vector2 startPos, Vector2 endPos, float thick, Color color);` | 绘制三次贝塞尔缓动插值线段 |
| `void DrawLineDashed(Vector2 startPos, Vector2 endPos, int dashSize, int spaceSize, Color color);` | 绘制虚线 |
| `void DrawTriangle(Vector2 v1, Vector2 v2, Vector2 v3, Color color);` | 绘制填充三角形（顶点逆时针顺序） |
| `void DrawTriangleGradient(Vector2 v1, Vector2 v2, Vector2 v3, Color c1, Color c2, Color c3);` | 绘制顶点颜色插值的渐变三角形（顶点/颜色逆时针顺序） |
| `void DrawTriangleLines(Vector2 v1, Vector2 v2, Vector2 v3, Color color);` | 绘制三角形轮廓（顶点逆时针顺序） |
| `void DrawTriangleLinesEx(Vector2 v1, Vector2 v2, Vector2 v3, float thick, Color color);` | 绘制指定线宽的三角形轮廓（顶点逆时针顺序） |
| `void DrawTriangleFan(const Vector2 *points, int pointCount, Color color);` | 绘制点集定义的三角形扇（首个顶点为中心） |
| `void DrawTriangleStrip(const Vector2 *points, int pointCount, Color color);` | 绘制点集定义的三角形条带 |
| `void DrawRectangle(int posX, int posY, int width, int height, Color color);` | 绘制填充矩形 |
| `void DrawRectangleV(Vector2 position, Vector2 size, Color color);` | 绘制填充矩形（向量版） |
| `void DrawRectangleRec(Rectangle rec, Color color);` | 绘制填充矩形（Rectangle 版） |
| `void DrawRectanglePro(Rectangle rec, Vector2 origin, float rotation, Color color);` | 绘制填充矩形（高级参数：原点/旋转） |
| `void DrawRectangleGradientV(int posX, int posY, int width, int height, Color top, Color bottom);` | 绘制垂直渐变矩形 |
| `void DrawRectangleGradientH(int posX, int posY, int width, int height, Color left, Color right);` | 绘制水平渐变矩形 |
| `void DrawRectangleGradientEx(Rectangle rec, Color col1, Color col2, Color col3, Color col4);` | 绘制自定义顶点颜色的渐变矩形（颜色逆时针顺序） |
| `void DrawRectangleLines(int posX, int posY, int width, int height, Color color);` | 绘制矩形轮廓 |
| `void DrawRectangleLinesEx(Rectangle rec, float thick, Color color);` | 绘制指定线宽的矩形轮廓 |
| `void DrawRectangleRounded(Rectangle rec, float roundness, int segments, Color color);` | 绘制圆角矩形 |
| `void DrawRectangleRoundedLines(Rectangle rec, float roundness, int segments, Color color);` | 绘制圆角矩形轮廓 |
| `void DrawRectangleRoundedLinesEx(Rectangle rec, float roundness, int segments, float thick, Color color);` | 绘制指定线宽的圆角矩形轮廓 |
| `void DrawPoly(Vector2 center, int sides, float radius, float rotation, Color color);` | 绘制 n 边正多边形 |
| `void DrawPolyLines(Vector2 center, int sides, float radius, float rotation, Color color);` | 绘制 n 边正多边形轮廓 |
| `void DrawPolyLinesEx(Vector2 center, int sides, float radius, float rotation, float thick, Color color);` | 绘制指定线宽的 n 边正多边形轮廓 |
| `void DrawCircle(int centerX, int centerY, float radius, Color color);` | 绘制填充圆 |
| `void DrawCircleV(Vector2 center, float radius, Color color);` | 绘制填充圆（向量版） |
| `void DrawCircleGradient(Vector2 center, float radius, Color inner, Color outer);` | 绘制渐变填充圆 |
| `void DrawCircleSector(Vector2 center, float radius, float startAngle, float endAngle, int segments, Color color);` | 绘制扇形 |
| `void DrawCircleSectorLines(Vector2 center, float radius, float startAngle, float endAngle, int segments, Color color);` | 绘制扇形轮廓 |
| `void DrawCircleSectorLinesEx(Vector2 center, float radius, float startAngle, float endAngle, int segments, float thick, Color color);` | 绘制指定线宽的扇形轮廓 |
| `void DrawCircleLines(int centerX, int centerY, float radius, Color color);` | 绘制圆形轮廓 |
| `void DrawCircleLinesV(Vector2 center, float radius, Color color);` | 绘制圆形轮廓（向量版） |
| `void DrawCircleLinesEx(Vector2 center, float radius, float thick, Color color);` | 绘制指定线宽的圆形轮廓 |
| `void DrawEllipse(int centerX, int centerY, float radiusH, float radiusV, Color color);` | 绘制椭圆 |
| `void DrawEllipseV(Vector2 center, float radiusH, float radiusV, Color color);` | 绘制椭圆（向量版） |
| `void DrawEllipseLines(int centerX, int centerY, float radiusH, float radiusV, Color color);` | 绘制椭圆轮廓 |
| `void DrawEllipseLinesV(Vector2 center, float radiusH, float radiusV, Color color);` | 绘制椭圆轮廓（向量版） |
| `void DrawEllipseLinesEx(Vector2 center, float radiusH, float radiusV, float thick, Color color);` | 绘制指定线宽的椭圆轮廓 |
| `void DrawRing(Vector2 center, float innerRadius, float outerRadius, float startAngle, float endAngle, int segments, Color color);` | 绘制圆环（可指定起止角度） |
| `void DrawRingLines(Vector2 center, float innerRadius, float outerRadius, float startAngle, float endAngle, int segments, Color color);` | 绘制圆环轮廓 |
| `void DrawRingLinesEx(Vector2 center, float innerRadius, float outerRadius, float startAngle, float endAngle, int segments, float thick, Color color);` | 绘制指定线宽的圆环轮廓 |

<a id="shapes-s2"></a>

### 样条绘制功能

| 函数签名 | 说明 |
|---|---|
| `void DrawSplineLinear(const Vector2 *points, int pointCount, float thick, Color color);` | 绘制样条：线性（至少 2 点） |
| `void DrawSplineBasis(const Vector2 *points, int pointCount, float thick, Color color);` | 绘制样条：B 样条（至少 4 点） |
| `void DrawSplineCatmullRom(const Vector2 *points, int pointCount, float thick, Color color);` | 绘制样条：Catmull-Rom（至少 4 点） |
| `void DrawSplineBezierQuadratic(const Vector2 *points, int pointCount, float thick, Color color);` | 绘制样条：二次贝塞尔（至少 3 点，1 个控制点） |
| `void DrawSplineBezierCubic(const Vector2 *points, int pointCount, float thick, Color color);` | 绘制样条：三次贝塞尔（至少 4 点，2 个控制点） |
| `void DrawSplineSegmentLinear(Vector2 p1, Vector2 p2, float thick, Color color);` | 绘制样条段：线性（2 点） |
| `void DrawSplineSegmentBasis(Vector2 p1, Vector2 p2, Vector2 p3, Vector2 p4, float thick, Color color);` | 绘制样条段：B 样条（4 点） |
| `void DrawSplineSegmentCatmullRom(Vector2 p1, Vector2 p2, Vector2 p3, Vector2 p4, float thick, Color color);` | 绘制样条段：Catmull-Rom（4 点） |
| `void DrawSplineSegmentBezierQuadratic(Vector2 p1, Vector2 c2, Vector2 p3, float thick, Color color);` | 绘制样条段：二次贝塞尔（2 端点 + 1 控制点） |
| `void DrawSplineSegmentBezierCubic(Vector2 p1, Vector2 c2, Vector2 c3, Vector2 p4, float thick, Color color);` | 绘制样条段：三次贝塞尔（2 端点 + 2 控制点） |

<a id="shapes-s3"></a>

### 样条段求值功能（t ∈ [0.0f..1.0f]）

| 函数签名 | 说明 |
|---|---|
| `Vector2 GetSplinePointLinear(Vector2 startPos, Vector2 endPos, float t);` | 求样条上的点：线性 |
| `Vector2 GetSplinePointBasis(Vector2 p1, Vector2 p2, Vector2 p3, Vector2 p4, float t);` | 求样条上的点：B 样条 |
| `Vector2 GetSplinePointCatmullRom(Vector2 p1, Vector2 p2, Vector2 p3, Vector2 p4, float t);` | 求样条上的点：Catmull-Rom |
| `Vector2 GetSplinePointBezierQuadratic(Vector2 p1, Vector2 c2, Vector2 p3, float t);` | 求样条上的点：二次贝塞尔 |
| `Vector2 GetSplinePointBezierCubic(Vector2 p1, Vector2 c2, Vector2 c3, Vector2 p4, float t);` | 求样条上的点：三次贝塞尔 |

<a id="shapes-s4"></a>

### 基本形状碰撞检测功能

| 函数签名 | 说明 |
|---|---|
| `bool CheckCollisionRecs(Rectangle rec1, Rectangle rec2);` | 检测两个矩形是否碰撞 |
| `bool CheckCollisionCircles(Vector2 center1, float radius1, Vector2 center2, float radius2);` | 检测两个圆是否碰撞 |
| `bool CheckCollisionCircleRec(Vector2 center, float radius, Rectangle rec);` | 检测圆与矩形是否碰撞 |
| `bool CheckCollisionCircleLine(Vector2 center, float radius, Vector2 p1, Vector2 p2);` | 检测圆与线段 p1-p2 是否碰撞 |
| `bool CheckCollisionPointRec(Vector2 point, Rectangle rec);` | 检测点是否在矩形内 |
| `bool CheckCollisionPointCircle(Vector2 point, Vector2 center, float radius);` | 检测点是否在圆内 |
| `bool CheckCollisionPointTriangle(Vector2 point, Vector2 p1, Vector2 p2, Vector2 p3);` | 检测点是否在三角形内 |
| `bool CheckCollisionPointLine(Vector2 point, Vector2 p1, Vector2 p2, int threshold);` | 检测点是否在线段 p1-p2 上（容差 threshold 像素） |
| `bool CheckCollisionPointPoly(Vector2 point, const Vector2 *points, int pointCount);` | 检测点是否在顶点数组定义的多边形内 |
| `bool CheckCollisionLines(Vector2 startPos1, Vector2 endPos1, Vector2 startPos2, Vector2 endPos2, Vector2 *collisionPoint);` | 检测两条线段是否相交，通过指针返回交点 |
| `Rectangle GetCollisionRec(Rectangle rec1, Rectangle rec2);` | 获取两矩形相交的重叠矩形 |

<a id="mod-textures"></a>

## rtextures · 纹理模块 · 图像 / 纹理 / 颜色

<a id="textures-s0"></a>

### 图像加载功能

> 注意：这些函数不需要访问 GPU

| 函数签名 | 说明 |
|---|---|
| `Image LoadImage(const char *fileName);` | 从文件加载图像到内存（RAM） |
| `Image LoadImageRaw(const char *fileName, int width, int height, int format, int headerSize);` | 从 RAW 数据加载图像 |
| `Image LoadImageAnim(const char *fileName, int *frames);` | 从文件加载图像序列（各帧追加在 image.data） |
| `Image LoadImageAnimFromMemory(const char *fileType, const unsigned char *fileData, int dataSize, int *frames);` | 从内存缓冲区加载图像序列 |
| `Image LoadImageFromMemory(const char *fileType, const unsigned char *fileData, int dataSize);` | 从内存缓冲区加载图像，fileType 为扩展名（如 '.png'） |
| `Image LoadImageFromTexture(Texture2D texture);` | 从 GPU 纹理数据加载图像 |
| `Image LoadImageFromScreen(void);` | 从屏幕缓冲区加载图像（截屏） |
| `bool IsImageValid(Image image);` | 检查图像是否有效（数据与参数） |
| `void UnloadImage(Image image);` | 从内存（RAM）卸载图像 |
| `bool ExportImage(Image image, const char *fileName);` | 导出图像数据到文件，成功返回 true |
| `unsigned char *ExportImageToMemory(Image image, const char *fileType, int *fileSize);` | 导出图像到内存缓冲区，须用 MemFree() 释放 |
| `bool ExportImageAsCode(Image image, const char *fileName);` | 导出图像为字节数组代码文件，成功返回 true |

<a id="textures-s1"></a>

### 图像生成功能

| 函数签名 | 说明 |
|---|---|
| `Image GenImageColor(int width, int height, Color color);` | 生成纯色图像 |
| `Image GenImageGradientLinear(int width, int height, int direction, Color start, Color end);` | 生成线性渐变图像（方向 0..360 度，0 为垂直渐变） |
| `Image GenImageGradientRadial(int width, int height, float density, Color inner, Color outer);` | 生成径向渐变图像 |
| `Image GenImageGradientSquare(int width, int height, float density, Color inner, Color outer);` | 生成方形渐变图像 |
| `Image GenImageChecked(int width, int height, int checksX, int checksY, Color col1, Color col2);` | 生成棋盘格图像 |
| `Image GenImageWhiteNoise(int width, int height, float factor);` | 生成白噪声图像 |
| `Image GenImagePerlinNoise(int width, int height, int offsetX, int offsetY, float scale);` | 生成柏林噪声图像 |
| `Image GenImageCellular(int width, int height, int tileSize);` | 生成细胞噪声图像（tileSize 越大细胞越大） |
| `Image GenImageText(int width, int height, const char *text);` | 由文本生成灰度图像 |

<a id="textures-s2"></a>

### 图像处理功能

| 函数签名 | 说明 |
|---|---|
| `Image ImageCopy(Image image);` | 复制图像副本（便于变换） |
| `Image ImageFromImage(Image image, Rectangle rec);` | 从另一图像的局部创建图像 |
| `Image ImageFromChannel(Image image, int selectedChannel);` | 从另一图像的指定通道创建图像（灰度） |
| `Image ImageText(const char *text, int fontSize, Color color);` | 由文本创建图像（默认字体） |
| `Image ImageTextEx(Font font, const char *text, float fontSize, float spacing, Color tint);` | 由文本创建图像（自定义字体） |
| `void ImageFormat(Image *image, int newFormat);` | 转换图像数据格式 |
| `void ImageToPOT(Image *image, Color fill);` | 将图像尺寸转换为 2 的幂（POT） |
| `void ImageCrop(Image *image, Rectangle crop);` | 按矩形裁剪图像 |
| `void ImageAlphaCrop(Image *image, float threshold);` | 按 alpha 阈值裁剪图像 |
| `void ImageAlphaClear(Image *image, Color color, float threshold);` | 将 alpha 通道清除为指定颜色 |
| `void ImageAlphaMask(Image *image, Image alphaMask);` | 为图像应用 alpha 遮罩 |
| `void ImageAlphaPremultiply(Image *image);` | 预乘 alpha 通道 |
| `void ImageBlurGaussian(Image *image, int blurSize);` | 高斯模糊（盒式模糊近似） |
| `void ImageKernelConvolution(Image *image, const float *kernel, int kernelSize);` | 对图像应用自定义方形卷积核 |
| `void ImageResize(Image *image, int newWidth, int newHeight);` | 调整图像大小（双三次插值） |
| `void ImageResizeNN(Image *image, int newWidth, int newHeight);` | 调整图像大小（最近邻插值） |
| `void ImageResizeCanvas(Image *image, int newWidth, int newHeight, int offsetX, int offsetY, Color fill);` | 调整画布大小并填充颜色 |
| `void ImageMipmaps(Image *image);` | 生成图像的全部 mipmap 层级 |
| `void ImageDither(Image *image, int rBpp, int gBpp, int bBpp, int aBpp);` | 将图像抖动至 16bpp 或更低（Floyd-Steinberg 抖动） |
| `void ImageFlipVertical(Image *image);` | 垂直翻转图像 |
| `void ImageFlipHorizontal(Image *image);` | 水平翻转图像 |
| `void ImageRotate(Image *image, int degrees);` | 按角度旋转图像（-359 到 359 度） |
| `void ImageRotateCW(Image *image);` | 顺时针旋转 90 度 |
| `void ImageRotateCCW(Image *image);` | 逆时针旋转 90 度 |
| `void ImageColorTint(Image *image, Color color);` | 修改图像颜色：色调叠加 |
| `void ImageColorInvert(Image *image);` | 修改图像颜色：反色 |
| `void ImageColorGrayscale(Image *image);` | 修改图像颜色：灰度化 |
| `void ImageColorContrast(Image *image, int contrast);` | 修改图像颜色：对比度（-100 到 100） |
| `void ImageColorBrightness(Image *image, int brightness);` | 修改图像颜色：亮度（-255 到 255） |
| `void ImageColorReplace(Image *image, Color color, Color replace);` | 修改图像颜色：替换指定颜色 |
| `Color *LoadImageColors(Image image);` | 加载图像颜色数据为 Color 数组（RGBA 32 位） |
| `Color *LoadImagePalette(Image image, int maxPaletteSize, int *colorCount);` | 加载图像调色板为 Color 数组（RGBA 32 位） |
| `void UnloadImageColors(Color *colors);` | 卸载 LoadImageColors() 加载的颜色数据 |
| `void UnloadImagePalette(Color *colors);` | 卸载 LoadImagePalette() 加载的调色板 |
| `Rectangle GetImageAlphaBorder(Image image, float threshold);` | 获取图像 alpha 边界矩形 |
| `Color GetImageColor(Image image, int x, int y);` | 获取图像 (x, y) 处像素颜色 |

<a id="textures-s3"></a>

### 图像绘制功能（CPU 软件渲染）

> 注意：这些是图像软件渲染函数（CPU 端）

| 函数签名 | 说明 |
|---|---|
| `void ImageClearBackground(Image *dst, Color color);` | 用指定颜色清空图像背景 |
| `void ImageDrawPixel(Image *dst, int posX, int posY, Color color);` | 在图像内绘制像素 |
| `void ImageDrawPixelV(Image *dst, Vector2 position, Color color);` | 在图像内绘制像素（向量版） |
| `void ImageDrawLine(Image *dst, int startPosX, int startPosY, int endPosX, int endPosY, Color color);` | 在图像内绘制线段 |
| `void ImageDrawLineV(Image *dst, Vector2 start, Vector2 end, Color color);` | 在图像内绘制线段（向量版） |
| `void ImageDrawLineEx(Image *dst, Vector2 start, Vector2 end, int thick, Color color);` | 在图像内绘制指定粗细的线段 |
| `void ImageDrawLineStrip(Image *dst, const Vector2 *points, int pointCount, Color color);` | 在图像内绘制连续折线 |
| `void ImageDrawTriangle(Image *dst, Vector2 v1, Vector2 v2, Vector2 v3, Color color);` | 在图像内绘制三角形 |
| `void ImageDrawTriangleGradient(Image *dst, Vector2 v1, Vector2 v2, Vector2 v3, Color c1, Color c2, Color c3);` | 在图像内绘制颜色插值渐变三角形 |
| `void ImageDrawTriangleLines(Image *dst, Vector2 v1, Vector2 v2, Vector2 v3, Color color);` | 在图像内绘制三角形轮廓 |
| `void ImageDrawTriangleFan(Image *dst, const Vector2 *points, int pointCount, Color color);` | 在图像内绘制三角形扇（首个顶点为中心） |
| `void ImageDrawTriangleStrip(Image *dst, const Vector2 *points, int pointCount, Color color);` | 在图像内绘制三角形条带 |
| `void ImageDrawRectangle(Image *dst, int posX, int posY, int width, int height, Color color);` | 在图像内绘制矩形 |
| `void ImageDrawRectangleV(Image *dst, Vector2 position, Vector2 size, Color color);` | 在图像内绘制矩形（向量版） |
| `void ImageDrawRectangleRec(Image *dst, Rectangle rec, Color color);` | 在图像内绘制矩形（Rectangle 版） |
| `void ImageDrawRectanglePro(Image *dst, Rectangle rec, Vector2 origin, float rotation, Color color);` | 在图像内绘制填充矩形（高级参数） |
| `void ImageDrawRectangleLines(Image *dst, int posX, int posY, int width, int height, Color color);` | 在图像内绘制矩形轮廓 |
| `void ImageDrawRectangleLinesEx(Image *dst, Rectangle rec, int thick, Color color);` | 在图像内绘制指定线宽的矩形轮廓 |
| `void ImageDrawRectangleGradientEx(Image *dst, Rectangle rec, Color col1, Color col2, Color col3, Color col4);` | 在图像内绘制渐变矩形（颜色逆时针顺序） |
| `void ImageDrawCircle(Image *dst, int centerX, int centerY, int radius, Color color);` | 在图像内绘制填充圆 |
| `void ImageDrawCircleV(Image *dst, Vector2 center, int radius, Color color);` | 在图像内绘制填充圆（向量版） |
| `void ImageDrawCircleLines(Image *dst, int centerX, int centerY, int radius, Color color);` | 在图像内绘制圆形轮廓 |
| `void ImageDrawCircleLinesV(Image *dst, Vector2 center, int radius, Color color);` | 在图像内绘制圆形轮廓（向量版） |
| `void ImageDrawCircleGradient(Image *dst, Vector2 center, float radius, Color inner, Color outer);` | 在图像内绘制渐变填充圆 |
| `void ImageDrawImage(Image *dst, Image src, int posX, int posY, Color tint);` | 在图像内绘制另一图像 |
| `void ImageDrawImageEx(Image *dst, Image src, Vector2 position, float rotation, float scale, Color tint);` | 在图像内绘制另一图像（缩放与旋转） |
| `void ImageDrawImageRec(Image *dst, Image src, Rectangle srcRec, Vector2 position, Color tint);` | 在图像内绘制另一图像的矩形局部 |
| `void ImageDrawImagePro(Image *dst, Image src, Rectangle srcRec, Rectangle dstRec, Vector2 origin, float rotation, Color tint);` | 将源矩形区域绘制到目标矩形（缩放与旋转） |
| `void ImageDrawText(Image *dst, const char *text, int posX, int posY, int fontSize, Color color);` | 在图像内绘制文本（默认字体） |
| `void ImageDrawTextEx(Image *dst, Font font, const char *text, Vector2 position, float fontSize, float spacing, Color tint);` | 在图像内绘制文本（自定义字体） |
| `void ImageDrawTextPro(Image *dst, Font font, const char *text, Vector2 position, Vector2 origin, float rotation, float fontSize, float spacing, Color tint);` | 在图像内绘制文本（高级参数：旋转） |

<a id="textures-s4"></a>

### 纹理加载功能

> 注意：这些函数需要访问 GPU

| 函数签名 | 说明 |
|---|---|
| `Texture2D LoadTexture(const char *fileName);` | 从文件加载纹理到显存（VRAM） |
| `Texture2D LoadTextureFromImage(Image image);` | 从图像数据加载纹理 |
| `TextureCubemap LoadTextureCubemap(Image image, int layout);` | 从图像加载立方体贴图（支持多种布局） |
| `RenderTexture2D LoadRenderTexture(int width, int height);` | 加载渲染纹理（帧缓冲） |
| `RenderTexture2D LoadRenderTextureEx(int width, int height, int format);` | 加载渲染纹理（指定格式） |
| `bool IsTextureValid(Texture2D texture);` | 检查纹理是否有效（已加载到 GPU） |
| `void UnloadTexture(Texture2D texture);` | 从显存（VRAM）卸载纹理 |
| `bool IsRenderTextureValid(RenderTexture2D target);` | 检查渲染纹理是否有效（已加载到 GPU） |
| `void UnloadRenderTexture(RenderTexture2D target);` | 从显存（VRAM）卸载渲染纹理 |
| `void UpdateTexture(Texture2D texture, const void *pixels);` | 用新数据更新 GPU 纹理（像素须填满纹理） |
| `void UpdateTextureRec(Texture2D texture, Rectangle rec, const void *pixels);` | 用新数据更新纹理矩形区域（数据与矩形须在纹理内） |

<a id="textures-s5"></a>

### 纹理配置功能

| 函数签名 | 说明 |
|---|---|
| `void GenTextureMipmaps(Texture2D *texture);` | 为纹理生成 GPU mipmap |
| `void SetTextureFilter(Texture2D texture, int filter);` | 设置纹理缩放过滤模式 |
| `void SetTextureWrap(Texture2D texture, int wrap);` | 设置纹理环绕模式 |

<a id="textures-s6"></a>

### 纹理绘制功能

| 函数签名 | 说明 |
|---|---|
| `void DrawTexture(Texture2D texture, int posX, int posY, Color tint);` | 绘制 Texture2D |
| `void DrawTextureV(Texture2D texture, Vector2 position, Color tint);` | 绘制 Texture2D（Vector2 位置） |
| `void DrawTextureEx(Texture2D texture, Vector2 position, float rotation, float scale, Color tint);` | 绘制 Texture2D（旋转与缩放） |
| `void DrawTextureRec(Texture2D texture, Rectangle rec, Vector2 position, Color tint);` | 绘制纹理的矩形局部 |
| `void DrawTexturePro(Texture2D texture, Rectangle srcrec, Rectangle dstrec, Vector2 origin, float rotation, Color tint);` | 将纹理源矩形绘制到目标矩形（缩放与旋转） |
| `void DrawTextureNPatch(Texture2D texture, NPatchInfo nPatchInfo, Rectangle dstrec, Vector2 origin, float rotation, Color tint);` | 绘制可优雅拉伸/收缩的纹理（九宫格 NPatch） |

<a id="textures-s7"></a>

### 颜色/像素相关功能

| 函数签名 | 说明 |
|---|---|
| `bool ColorIsEqual(Color col1, Color col2);` | 检查两个颜色是否相等 |
| `Color Fade(Color color, float alpha);` | 获取应用透明度后的颜色（alpha 0.0f..1.0f） |
| `int ColorToInt(Color color);` | 获取颜色的十六进制值（0xRRGGBBAA） |
| `Vector4 ColorNormalize(Color color);` | 将颜色归一化为 float [0..1] |
| `Color ColorFromNormalized(Vector4 normalized);` | 从归一化值 [0..1] 获取颜色 |
| `Vector3 ColorToHSV(Color color);` | 获取颜色的 HSV 值（色相 0..360，饱和度/明度 0..1） |
| `Color ColorFromHSV(float hue, float saturation, float value);` | 从 HSV 值获取颜色（色相 0..360，饱和度/明度 0..1） |
| `Color ColorTint(Color color, Color tint);` | 获取两颜色相乘的结果 |
| `Color ColorBrightness(Color color, float factor);` | 亮度校正（系数 -1.0f..1.0f） |
| `Color ColorContrast(Color color, float contrast);` | 对比度校正（系数 -1.0f..1.0f） |
| `Color ColorAlpha(Color color, float alpha);` | 获取应用透明度后的颜色（alpha 0.0f..1.0f） |
| `Color ColorAlphaBlend(Color dst, Color src, Color tint);` | 将 src 按 alpha 混合到 dst（带色调） |
| `Color ColorLerp(Color color1, Color color2, float factor);` | 两颜色线性插值（factor 0.0f..1.0f） |
| `Color GetColor(unsigned int hexValue);` | 从十六进制值获取 Color 结构体 |
| `Color GetPixelColor(const void *srcPtr, int format);` | 从指定格式的像素指针获取颜色 |
| `void SetPixelColor(void *dstPtr, Color color, int format);` | 将颜色按格式写入目标像素指针 |
| `int GetPixelDataSize(int width, int height, int format);` | 获取指定格式像素数据的字节大小 |

<a id="mod-text"></a>

## rtext · 文本模块 · 字体 / 文本 / 码点 / 字符串

<a id="text-s0"></a>

### 字体加载/卸载功能

| 函数签名 | 说明 |
|---|---|
| `Font GetFontDefault(void);` | 获取默认字体 |
| `Font LoadFont(const char *fileName);` | 从文件加载字体到显存（VRAM） |
| `Font LoadFontEx(const char *fileName, int fontSize, const int *codepoints, int codepointCount);` | 从文件按指定码点与字号加载字体；codepoints 传 NULL、codepointCount 传 0 加载默认字符集；字号为像素高度 |
| `Font LoadFontFromImage(Image image, Color key, int firstChar);` | 从图像加载字体（XNA 风格） |
| `Font LoadFontFromMemory(const char *fileType, const unsigned char *fileData, int dataSize, int fontSize, const int *codepoints, int codepointCount);` | 从内存缓冲区加载字体，fileType 为扩展名（如 '.ttf'） |
| `bool IsFontValid(Font font);` | 检查字体是否有效（字体数据已加载；注意：不检查 GPU 纹理） |
| `GlyphInfo *LoadFontData(const unsigned char *fileData, int dataSize, int fontSize, const int *codepoints, int codepointCount, int type, int *glyphCount);` | 加载字体数据供后续使用 |
| `Image GenImageFontAtlas(const GlyphInfo *glyphs, Rectangle **glyphRecs, int glyphCount, int fontSize, int padding, int packMethod);` | 用字符信息生成字体图集图像 |
| `void UnloadFontData(GlyphInfo *glyphs, int glyphCount);` | 卸载字体字符信息数据（RAM） |
| `void UnloadFont(Font font);` | 从显存（VRAM）卸载字体 |
| `bool ExportFontAsCode(Font font, const char *fileName);` | 导出字体为代码文件，成功返回 true |

<a id="text-s1"></a>

### 文本绘制功能

| 函数签名 | 说明 |
|---|---|
| `void DrawFPS(int posX, int posY);` | 绘制当前帧率 |
| `void DrawText(const char *text, int posX, int posY, int fontSize, Color color);` | 绘制文本（默认字体） |
| `void DrawTextEx(Font font, const char *text, Vector2 position, float fontSize, float spacing, Color tint);` | 绘制文本（自定义字体及附加参数） |
| `void DrawTextPro(Font font, const char *text, Vector2 position, Vector2 origin, float rotation, float fontSize, float spacing, Color tint);` | 绘制文本（高级参数：旋转） |
| `void DrawTextCodepoint(Font font, int codepoint, Vector2 position, float fontSize, Color tint);` | 绘制单个字符（码点） |
| `void DrawTextCodepoints(Font font, const int *codepoints, int codepointCount, Vector2 position, float fontSize, float spacing, Color tint);` | 绘制多个字符（码点数组） |

<a id="text-s2"></a>

### 文本字体信息功能

| 函数签名 | 说明 |
|---|---|
| `void SetTextLineSpacing(int spacing);` | 设置换行绘制时的垂直行距 |
| `int MeasureText(const char *text, int fontSize);` | 测量默认字体下字符串宽度 |
| `Vector2 MeasureTextEx(Font font, const char *text, float fontSize, float spacing);` | 测量指定字体下字符串尺寸 |
| `Vector2 MeasureTextCodepoints(Font font, const int *codepoints, int length, float fontSize, float spacing);` | 测量指定字体下码点数组的尺寸 |
| `int GetGlyphIndex(Font font, int codepoint);` | 获取码点在字体中的字形索引，未找到回退到 '?' |
| `GlyphInfo GetGlyphInfo(Font font, int codepoint);` | 获取码点的字形信息，未找到回退到 '?' |
| `Rectangle GetGlyphAtlasRec(Font font, int codepoint);` | 获取码点在字体图集中的矩形，未找到回退到 '?' |

<a id="text-s3"></a>

### 文本码点管理功能（Unicode 字符）

| 函数签名 | 说明 |
|---|---|
| `char *LoadUTF8(const int *codepoints, int length);` | 将码点数组编码为 UTF-8 文本 |
| `void UnloadUTF8(char *text);` | 卸载由码点数组编码的 UTF-8 文本 |
| `int *LoadCodepoints(const char *text, int *count);` | 从 UTF-8 字符串加载全部码点，数量经参数返回 |
| `void UnloadCodepoints(int *codepoints);` | 从内存卸载码点数据 |
| `int GetCodepointCount(const char *text);` | 获取 UTF-8 字符串中的码点总数 |
| `int GetCodepoint(const char *text, int *codepointSize);` | 获取 UTF-8 字符串的下一个码点，失败返回 0x3f（'?'） |
| `int GetCodepointNext(const char *text, int *codepointSize);` | 获取 UTF-8 字符串的下一个码点，失败返回 0x3f（'?'） |
| `int GetCodepointPrevious(const char *text, int *codepointSize);` | 获取 UTF-8 字符串的上一个码点，失败返回 0x3f（'?'） |
| `const char *CodepointToUTF8(int codepoint, int *utf8Size);` | 将单个码点编码为 UTF-8 字节数组（长度经参数返回） |

<a id="text-s4"></a>

### 文本字符串管理功能（非 UTF-8，按字节处理）

> 警告 1：多数函数使用内部静态缓冲区，建议在用户侧保存返回数据以便复用
> 警告 2：部分函数内部为返回字符串分配了内存，须由用户调用 MemFree() 释放

| 函数签名 | 说明 |
|---|---|
| `char **LoadTextLines(const char *text, int *count);` | 按行（'\n'）拆分加载文本 |
| `void UnloadTextLines(char **text, int lineCount);` | 卸载文本行 |
| `int TextCopy(char *dst, const char *src);` | 复制字符串，返回复制字节数 |
| `bool TextIsEqual(const char *text1, const char *text2);` | 检查两个字符串是否相等 |
| `unsigned int TextLength(const char *text);` | 获取文本长度（检查 '\0' 结尾） |
| `const char *TextFormat(const char *text, ...);` | 格式化文本（sprintf() 风格） |
| `const char *TextSubtext(const char *text, int position, int length);` | 截取文本片段 |
| `const char *TextRemoveSpaces(const char *text);` | 移除文本空格并拼接单词 |
| `char *GetTextBetween(const char *text, const char *begin, const char *end);` | 获取两个标记字符串之间的文本 |
| `char *TextReplace(const char *text, const char *search, const char *replacement);` | 替换文本为新的字符串 |
| `char *TextReplaceAlloc(const char *text, const char *search, const char *replacement);` | 替换文本为新的字符串（须 MemFree() 释放） |
| `char *TextReplaceBetween(const char *text, const char *begin, const char *end, const char *replacement);` | 替换两个标记字符串之间的文本 |
| `char *TextReplaceBetweenAlloc(const char *text, const char *begin, const char *end, const char *replacement);` | 替换两标记间文本（须 MemFree() 释放） |
| `char *TextInsert(const char *text, const char *insert, int position);` | 在指定字节位置插入文本 |
| `char *TextInsertAlloc(const char *text, const char *insert, int position);` | 在指定字节位置插入文本（须 MemFree() 释放） |
| `char *TextJoin(char **textList, int count, const char *delimiter);` | 用分隔符连接多个字符串 |
| `char **TextSplit(const char *text, char delimiter, int *count);` | 将文本拆分为多个字符串（使用 MAX_TEXTSPLIT_COUNT 静态字符串） |
| `void TextAppend(char *text, const char *append, int *position);` | 在指定位置追加文本并移动光标 |
| `int TextFindIndex(const char *text, const char *search);` | 查找子串首次出现位置，未找到返回 -1 |
| `char *TextToUpper(const char *text);` | 获取字符串的大写版本 |
| `char *TextToLower(const char *text);` | 获取字符串的小写版本 |
| `char *TextToPascal(const char *text);` | 获取字符串的 Pascal 命名版本（PascalCase） |
| `char *TextToSnake(const char *text);` | 获取字符串的蛇形命名版本（snake_case） |
| `char *TextToCamel(const char *text);` | 获取字符串的驼峰命名版本（camelCase） |
| `int TextToInteger(const char *text);` | 从文本获取整数值 |
| `float TextToFloat(const char *text);` | 从文本获取浮点值 |

<a id="mod-models"></a>

## rmodels · 模型模块 · 3D 形状 / 模型 / 网格 / 材质 / 动画

<a id="models-s0"></a>

### 基本 3D 几何形状绘制功能

| 函数签名 | 说明 |
|---|---|
| `void DrawLine3D(Vector3 startPos, Vector3 endPos, Color color);` | 在 3D 世界空间绘制线段 |
| `void DrawPoint3D(Vector3 position, Color color);` | 在 3D 空间绘制点（实际是短线段） |
| `void DrawCircle3D(Vector3 center, float radius, Vector3 rotationAxis, float rotationAngle, Color color);` | 在 3D 世界空间绘制圆 |
| `void DrawTriangle3D(Vector3 v1, Vector3 v2, Vector3 v3, Color color);` | 绘制填充三角形（顶点逆时针顺序） |
| `void DrawTriangleStrip3D(const Vector3 *points, int pointCount, Color color);` | 绘制点集定义的三角形条带 |
| `void DrawCube(Vector3 position, float width, float height, float length, Color color);` | 绘制立方体 |
| `void DrawCubeV(Vector3 position, Vector3 size, Color color);` | 绘制立方体（向量版） |
| `void DrawCubeWires(Vector3 position, float width, float height, float length, Color color);` | 绘制立方体线框 |
| `void DrawCubeWiresV(Vector3 position, Vector3 size, Color color);` | 绘制立方体线框（向量版） |
| `void DrawSphere(Vector3 centerPos, float radius, Color color);` | 绘制球体 |
| `void DrawSphereEx(Vector3 centerPos, float radius, int rings, int slices, Color color);` | 绘制球体（指定经纬分段数） |
| `void DrawSphereWires(Vector3 centerPos, float radius, int rings, int slices, Color color);` | 绘制球体线框 |
| `void DrawCylinder(Vector3 position, float radiusTop, float radiusBottom, float height, int sides, Color color);` | 绘制圆柱/圆锥 |
| `void DrawCylinderEx(Vector3 startPos, Vector3 endPos, float startRadius, float endRadius, int sides, Color color);` | 绘制圆柱（底面在 startPos，顶面在 endPos） |
| `void DrawCylinderWires(Vector3 position, float radiusTop, float radiusBottom, float height, int sides, Color color);` | 绘制圆柱/圆锥线框 |
| `void DrawCylinderWiresEx(Vector3 startPos, Vector3 endPos, float startRadius, float endRadius, int sides, Color color);` | 绘制圆柱线框（底面 startPos，顶面 endPos） |
| `void DrawCapsule(Vector3 startPos, Vector3 endPos, float radius, int rings, int slices, Color color);` | 绘制胶囊体（两端半球球心在 startPos 与 endPos） |
| `void DrawCapsuleWires(Vector3 startPos, Vector3 endPos, float radius, int rings, int slices, Color color);` | 绘制胶囊体线框（两端半球球心在 startPos 与 endPos） |
| `void DrawPlane(Vector3 centerPos, Vector2 size, Color color);` | 绘制 XZ 平面 |
| `void DrawRay(Ray ray, Color color);` | 绘制射线 |
| `void DrawGrid(int slices, float spacing);` | 绘制网格地面（中心在 (0,0,0)） |

<a id="models-s1"></a>

### 模型管理功能

| 函数签名 | 说明 |
|---|---|
| `Model LoadModel(const char *fileName);` | 从文件加载模型（网格与材质） |
| `Model LoadModelFromMesh(Mesh mesh);` | 从生成的网格加载模型（默认材质） |
| `bool IsModelValid(Model model);` | 检查模型是否有效（已加载到 GPU，VAO/VBO） |
| `void UnloadModel(Model model);` | 从内存（RAM/VRAM）卸载模型（含网格） |
| `BoundingBox GetModelBoundingBox(Model model);` | 计算模型包围盒（考虑所有网格） |

<a id="models-s2"></a>

### 模型绘制功能

| 函数签名 | 说明 |
|---|---|
| `void DrawModel(Model model, Vector3 position, float scale, Color tint);` | 绘制模型（若设置了纹理则带纹理） |
| `void DrawModelEx(Model model, Vector3 position, Vector3 rotationAxis, float rotationAngle, Vector3 scale, Color tint);` | 绘制模型（自定义变换） |
| `void DrawModelWires(Model model, Vector3 position, float scale, Color tint);` | 绘制模型线框（若设置了纹理则带纹理） |
| `void DrawModelWiresEx(Model model, Vector3 position, Vector3 rotationAxis, float rotationAngle, Vector3 scale, Color tint);` | 绘制模型线框（自定义变换） |
| `void DrawBoundingBox(BoundingBox box, Color color);` | 绘制包围盒（线框） |
| `void DrawBillboard(Camera camera, Texture2D texture, Vector3 position, float scale, Color tint);` | 绘制公告板纹理（始终面向相机） |
| `void DrawBillboardRec(Camera camera, Texture2D texture, Rectangle rec, Vector3 position, Vector2 size, Color tint);` | 绘制矩形区域的公告板纹理 |
| `void DrawBillboardPro(Camera camera, Texture2D texture, Rectangle rec, Vector3 position, Vector3 up, Vector2 size, Vector2 origin, float rotation, Color tint);` | 绘制公告板纹理（源矩形 + 缩放旋转） |

<a id="models-s3"></a>

### 网格管理功能

| 函数签名 | 说明 |
|---|---|
| `void UploadMesh(Mesh *mesh, bool dynamic);` | 上传网格顶点数据到 GPU 并生成 VAO/VBO ID |
| `void UpdateMeshBuffer(Mesh mesh, int index, const void *data, int dataSize, int offset);` | 更新 GPU 中指定缓冲索引的网格顶点数据 |
| `void UnloadMesh(Mesh mesh);` | 从 CPU 与 GPU 卸载网格数据 |
| `void DrawMesh(Mesh mesh, Material material, Matrix transform);` | 用材质与变换绘制 3D 网格 |
| `void DrawMeshInstanced(Mesh mesh, Material material, const Matrix *transforms, int instances);` | 实例化绘制多个网格（不同变换） |
| `BoundingBox GetMeshBoundingBox(Mesh mesh);` | 计算网格包围盒 |
| `void GenMeshTangents(Mesh *mesh);` | 计算网格切线 |
| `bool ExportMesh(Mesh mesh, const char *fileName);` | 导出网格数据到文件，成功返回 true |
| `bool ExportMeshAsCode(Mesh mesh, const char *fileName);` | 导出网格为代码文件（.h，多个顶点属性数组） |

<a id="models-s4"></a>

### 网格生成功能

| 函数签名 | 说明 |
|---|---|
| `Mesh GenMeshPoly(int sides, float radius);` | 生成多边形网格 |
| `Mesh GenMeshPlane(float width, float length, int resX, int resZ);` | 生成平面网格（带细分） |
| `Mesh GenMeshCube(float width, float height, float length);` | 生成长方体网格 |
| `Mesh GenMeshSphere(float radius, int rings, int slices);` | 生成球体网格（标准球） |
| `Mesh GenMeshHemiSphere(float radius, int rings, int slices);` | 生成半球网格（无底盖） |
| `Mesh GenMeshCylinder(float radius, float height, int slices);` | 生成圆柱网格 |
| `Mesh GenMeshCone(float radius, float height, int slices);` | 生成圆锥/棱锥网格 |
| `Mesh GenMeshTorus(float radius, float size, int radSeg, int sides);` | 生成圆环体网格 |
| `Mesh GenMeshKnot(float radius, float size, int radSeg, int sides);` | 生成三叶结网格 |
| `Mesh GenMeshHeightmap(Image heightmap, Vector3 size);` | 从图像数据生成高度图网格 |
| `Mesh GenMeshCubicmap(Image cubicmap, Vector3 cubeSize);` | 从图像数据生成立方体地图网格 |

<a id="models-s5"></a>

### 材质加载/卸载功能

| 函数签名 | 说明 |
|---|---|
| `Material *LoadMaterials(const char *fileName, int *materialCount);` | 从模型文件加载材质 |
| `Material LoadMaterialDefault(void);` | 加载默认材质（支持 DIFFUSE/SPECULAR/NORMAL 贴图） |
| `bool IsMaterialValid(Material material);` | 检查材质是否有效（着色器已指定、贴图已加载到 GPU） |
| `void UnloadMaterial(Material material);` | 从显存（VRAM）卸载材质 |
| `void SetMaterialTexture(Material *material, int mapType, Texture2D texture);` | 为材质贴图类型设置纹理（MATERIAL_MAP_DIFFUSE 等） |
| `void SetModelMeshMaterial(Model *model, int meshId, int materialId);` | 为模型网格设置材质 |

<a id="models-s6"></a>

### 模型动画加载/卸载功能

| 函数签名 | 说明 |
|---|---|
| `ModelAnimation *LoadModelAnimations(const char *fileName, int *animCount);` | 从文件加载模型动画 |
| `void UpdateModelAnimation(Model model, ModelAnimation anim, float frame);` | 更新模型动画姿势（顶点缓冲与骨骼矩阵） |
| `void UpdateModelAnimationEx(Model model, ModelAnimation animA, float frameA, ModelAnimation animB, float frameB, float blend);` | 更新模型动画姿势（两个动画混合） |
| `void UnloadModelAnimations(ModelAnimation *animations, int animCount);` | 卸载动画数组数据 |
| `bool IsModelAnimationValid(Model model, ModelAnimation anim);` | 检查动画与模型骨架是否匹配 |

<a id="models-s7"></a>

### 碰撞检测功能

| 函数签名 | 说明 |
|---|---|
| `bool CheckCollisionSpheres(Vector3 center1, float radius1, Vector3 center2, float radius2);` | 检测两球体是否碰撞 |
| `bool CheckCollisionBoxes(BoundingBox box1, BoundingBox box2);` | 检测两包围盒是否碰撞 |
| `bool CheckCollisionBoxSphere(BoundingBox box, Vector3 center, float radius);` | 检测包围盒与球体是否碰撞 |
| `RayCollision GetRayCollisionSphere(Ray ray, Vector3 center, float radius);` | 获取射线与球体的碰撞信息 |
| `RayCollision GetRayCollisionBox(Ray ray, BoundingBox box);` | 获取射线与包围盒的碰撞信息 |
| `RayCollision GetRayCollisionMesh(Ray ray, Mesh mesh, Matrix transform);` | 获取射线与网格的碰撞信息 |
| `RayCollision GetRayCollisionTriangle(Ray ray, Vector3 p1, Vector3 p2, Vector3 p3);` | 获取射线与三角形的碰撞信息 |
| `RayCollision GetRayCollisionQuad(Ray ray, Vector3 p1, Vector3 p2, Vector3 p3, Vector3 p4);` | 获取射线与四边形的碰撞信息 |

<a id="mod-audio"></a>

## raudio · 音频模块 · 设备 / 音效 / 音乐 / 音频流

<a id="audio-s0"></a>

### 音频设备管理功能

| 函数签名 | 说明 |
|---|---|
| `void InitAudioDevice(void);` | 初始化音频设备与上下文 |
| `void CloseAudioDevice(void);` | 关闭音频设备与上下文 |
| `bool IsAudioDeviceReady(void);` | 检查音频设备是否已成功初始化 |
| `void SetMasterVolume(float volume);` | 设置主音量（听者） |
| `float GetMasterVolume(void);` | 获取主音量（听者） |

<a id="audio-s1"></a>

### 波形/音效加载与卸载功能

| 函数签名 | 说明 |
|---|---|
| `Wave LoadWave(const char *fileName);` | 从文件加载波形数据 |
| `Wave LoadWaveFromMemory(const char *fileType, const unsigned char *fileData, int dataSize);` | 从内存缓冲区加载波形，fileType 为扩展名（如 '.wav'） |
| `bool IsWaveValid(Wave wave);` | 检查波形数据是否有效（数据与参数） |
| `Sound LoadSound(const char *fileName);` | 从文件加载音效 |
| `Sound LoadSoundFromWave(Wave wave);` | 从波形数据加载音效 |
| `Sound LoadSoundAlias(Sound source);` | 加载音效别名：与源音效共享采样数据，不拥有数据 |
| `bool IsSoundValid(Sound sound);` | 检查音效是否有效（数据已加载、缓冲区已初始化） |
| `void UpdateSound(Sound sound, const void *data, int frameCount);` | 用新数据更新音效缓冲区（默认格式：32 位浮点、立体声） |
| `void UnloadWave(Wave wave);` | 卸载波形数据 |
| `void UnloadSound(Sound sound);` | 卸载音效 |
| `void UnloadSoundAlias(Sound alias);` | 卸载音效别名（不释放采样数据） |
| `bool ExportWave(Wave wave, const char *fileName);` | 导出波形数据到文件，成功返回 true |
| `bool ExportWaveAsCode(Wave wave, const char *fileName);` | 导出波形采样为代码（.h），成功返回 true |

<a id="audio-s2"></a>

### 波形/音效管理功能

| 函数签名 | 说明 |
|---|---|
| `void PlaySound(Sound sound);` | 播放音效 |
| `void StopSound(Sound sound);` | 停止播放音效 |
| `void PauseSound(Sound sound);` | 暂停音效 |
| `void ResumeSound(Sound sound);` | 恢复暂停的音效 |
| `bool IsSoundPlaying(Sound sound);` | 检查音效是否正在播放 |
| `void SetSoundVolume(Sound sound, float volume);` | 设置音效音量（1.0 为最大） |
| `void SetSoundPitch(Sound sound, float pitch);` | 设置音效音调（1.0 为基准） |
| `void SetSoundPan(Sound sound, float pan);` | 设置音效声像（-1.0 左，0.0 中，1.0 右） |
| `Wave WaveCopy(Wave wave);` | 复制波形为新波形 |
| `void WaveCrop(Wave *wave, int initFrame, int finalFrame);` | 按帧范围裁剪波形 |
| `void WaveFormat(Wave *wave, int sampleRate, int sampleSize, int channels);` | 转换波形数据格式 |
| `float *LoadWaveSamples(Wave wave);` | 加载波形采样为 32 位浮点数组 |
| `void UnloadWaveSamples(float *samples);` | 卸载 LoadWaveSamples() 加载的采样数据 |

<a id="audio-s3"></a>

### 音乐管理功能

| 函数签名 | 说明 |
|---|---|
| `Music LoadMusicStream(const char *fileName);` | 从文件加载音乐流 |
| `Music LoadMusicStreamFromMemory(const char *fileType, const unsigned char *data, int dataSize);` | 从数据加载音乐流 |
| `bool IsMusicValid(Music music);` | 检查音乐流是否有效（上下文与缓冲区已初始化） |
| `void UnloadMusicStream(Music music);` | 卸载音乐流 |
| `void PlayMusicStream(Music music);` | 开始播放音乐 |
| `bool IsMusicStreamPlaying(Music music);` | 检查音乐是否正在播放 |
| `void UpdateMusicStream(Music music);` | 更新音乐流缓冲区 |
| `void StopMusicStream(Music music);` | 停止播放音乐 |
| `void PauseMusicStream(Music music);` | 暂停音乐 |
| `void ResumeMusicStream(Music music);` | 恢复暂停的音乐 |
| `void SeekMusicStream(Music music, float position);` | 跳转音乐播放位置（秒） |
| `void SetMusicVolume(Music music, float volume);` | 设置音乐音量（1.0 为最大） |
| `void SetMusicPitch(Music music, float pitch);` | 设置音乐音调（1.0 为基准） |
| `void SetMusicPan(Music music, float pan);` | 设置音乐声像（-1.0 左，0.0 中，1.0 右） |
| `float GetMusicTimeLength(Music music);` | 获取音乐总时长（秒） |
| `float GetMusicTimePlayed(Music music);` | 获取音乐已播放时长（秒） |

<a id="audio-s4"></a>

### 音频流管理功能

| 函数签名 | 说明 |
|---|---|
| `AudioStream LoadAudioStream(unsigned int sampleRate, unsigned int sampleSize, unsigned int channels);` | 加载音频流（用于流式播放原始 PCM 数据） |
| `bool IsAudioStreamValid(AudioStream stream);` | 检查音频流是否有效（缓冲区已初始化） |
| `void UnloadAudioStream(AudioStream stream);` | 卸载音频流并释放内存 |
| `void UpdateAudioStream(AudioStream stream, const void *data, int frameCount);` | 用数据更新音频流缓冲区 |
| `bool IsAudioStreamProcessed(AudioStream stream);` | 检查是否有音频流缓冲区需要重新填充 |
| `void PlayAudioStream(AudioStream stream);` | 播放音频流 |
| `void PauseAudioStream(AudioStream stream);` | 暂停音频流 |
| `void ResumeAudioStream(AudioStream stream);` | 恢复音频流 |
| `bool IsAudioStreamPlaying(AudioStream stream);` | 检查音频流是否正在播放 |
| `void StopAudioStream(AudioStream stream);` | 停止音频流 |
| `void SetAudioStreamVolume(AudioStream stream, float volume);` | 设置音频流音量（1.0 为最大） |
| `void SetAudioStreamPitch(AudioStream stream, float pitch);` | 设置音频流音调（1.0 为基准） |
| `void SetAudioStreamPan(AudioStream stream, float pan);` | 设置音频流声像（-1.0 左，0.0 中，1.0 右） |
| `void SetAudioStreamBufferSizeDefault(int size);` | 设置新音频流的默认缓冲区大小 |
| `void SetAudioStreamCallback(AudioStream stream, AudioCallback callback);` | 设置音频线程请求新数据的回调 |
| `void AttachAudioStreamProcessor(AudioStream stream, AudioCallback processor);` | 为音频流挂接处理器（接收 帧数×2 个 float 采样，立体声） |
| `void DetachAudioStreamProcessor(AudioStream stream, AudioCallback processor);` | 从音频流移除处理器 |
| `void AttachAudioMixedProcessor(AudioCallback processor);` | 为整个音频管线挂接处理器（接收 帧数×2 个 float 采样，立体声） |
| `void DetachAudioMixedProcessor(AudioCallback processor);` | 从整个音频管线移除处理器 |

<a id="mod-structs"></a>

## 数据结构 structs

| 结构体 | 说明 |
|---|---|
| `Vector2` | 二维向量（2 个分量） |
| `Vector3` | 三维向量（3 个分量） |
| `Vector4` | 四维向量（4 个分量） |
| `Matrix` | 4x4 矩阵，列主序，OpenGL 风格，右手系 |
| `Color` | 颜色，4 分量，R8G8B8A8（32 位） |
| `Rectangle` | 矩形（4 个分量：x, y, width, height） |
| `Image` | 图像，像素数据存于内存（RAM） |
| `Texture` | 纹理，数据存于显存（VRAM） |
| `RenderTexture` | 渲染纹理，用于离屏渲染的帧缓冲（FBO） |
| `NPatchInfo` | 九宫格（N-Patch）布局信息 |
| `GlyphInfo` | 字体字形信息 |
| `Font` | 字体，含字体纹理与 GlyphInfo 数组 |
| `Camera3D` | 3D 相机，定义位置与朝向 |
| `Camera2D` | 2D 相机，定义位置与朝向 |
| `Mesh` | 网格，顶点数据与 VAO/VBO |
| `Shader` | 着色器 |
| `MaterialMap` | 材质贴图 |
| `Material` | 材质，含着色器与贴图 |
| `Transform` | 变换，顶点变换数据 |
| `BoneInfo` | 骨骼信息（骨骼动画） |
| `ModelSkeleton` | 骨架，动画骨骼层级 |
| `Model` | 模型，含网格、材质与动画数据 |
| `ModelAnimation` | 模型动画，一段完整动画序列 |
| `Ray` | 射线（用于射线检测） |
| `RayCollision` | 射线命中信息 |
| `BoundingBox` | 包围盒 |
| `Wave` | 波形，音频波形数据 |
| `AudioStream` | 自定义音频流 |
| `Sound` | 音效 |
| `Music` | 音乐（音频流；超过约 10 秒的音频建议流式播放） |
| `VrDeviceInfo` | VR 头显设备参数 |
| `VrStereoConfig` | VR 模拟器立体渲染配置 |
| `FilePathList` | 文件路径列表 |
| `AutomationEvent` | 自动化事件 |
| `AutomationEventList` | 自动化事件列表 |

<a id="mod-colors"></a>

## 颜色宏 colors

自定义颜色示例：`Color myColor = (Color){ 255, 109, 194, 255 };`

| 宏 | 预览值 | RGBA | 说明 |
|---|---|---|---|
| `LIGHTGRAY` | `#C8C8C8FF` | 200, 200, 200, 255 | 浅灰 |
| `GRAY` | `#828282FF` | 130, 130, 130, 255 | 灰 |
| `DARKGRAY` | `#505050FF` | 80, 80, 80, 255 | 深灰 |
| `YELLOW` | `#FDF900FF` | 253, 249, 0, 255 | 黄 |
| `GOLD` | `#FFCB00FF` | 255, 203, 0, 255 | 金 |
| `ORANGE` | `#FFA100FF` | 255, 161, 0, 255 | 橙 |
| `PINK` | `#FF6DC2FF` | 255, 109, 194, 255 | 粉 |
| `RED` | `#E62937FF` | 230, 41, 55, 255 | 红 |
| `MAROON` | `#BE2137FF` | 190, 33, 55, 255 | 栗红 |
| `GREEN` | `#00E430FF` | 0, 228, 48, 255 | 绿 |
| `LIME` | `#009E2FFF` | 0, 158, 47, 255 | 青柠绿 |
| `DARKGREEN` | `#00752CFF` | 0, 117, 44, 255 | 深绿 |
| `SKYBLUE` | `#66BFFFFF` | 102, 191, 255, 255 | 天蓝 |
| `BLUE` | `#0079F1FF` | 0, 121, 241, 255 | 蓝 |
| `DARKBLUE` | `#0052ACFF` | 0, 82, 172, 255 | 深蓝 |
| `PURPLE` | `#C87AFFFF` | 200, 122, 255, 255 | 紫 |
| `VIOLET` | `#873CBEFF` | 135, 60, 190, 255 | 紫罗兰 |
| `DARKPURPLE` | `#701F7EFF` | 112, 31, 126, 255 | 深紫 |
| `BEIGE` | `#D3B083FF` | 211, 176, 131, 255 | 米色 |
| `BROWN` | `#7F6A4FFF` | 127, 106, 79, 255 | 棕 |
| `DARKBROWN` | `#4C3F2FFF` | 76, 63, 47, 255 | 深棕 |
| `WHITE` | `#FFFFFFFF` | 255, 255, 255, 255 | 白 |
| `BLACK` | `#000000FF` | 0, 0, 0, 255 | 黑 |
| `BLANK` | `#00000000` | 0, 0, 0, 0 | 全透明 |
| `MAGENTA` | `#FF00FFFF` | 255, 0, 255, 255 | 品红 |
| `RAYWHITE` | `#F5F5F5FF` | 245, 245, 245, 255 | raylib 白（作者自定的白色，logo 同款） |

---

*来源：raylib quick reference card v6.2 — Copyright (c) 2013-2026 Ramon Santamaria (@raysan5)。本译文供学习参考，函数行为以 `raylib.h` 与官方英文说明为准。*
