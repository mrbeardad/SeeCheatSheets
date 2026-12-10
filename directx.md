# DirectX

> [DirectX graphics and gaming](https://learn.microsoft.com/en-us/windows/win32/directx)

DirectX 包含了多套 API 用于增强图形和游戏的交互，其中最主要的就是 Direct3D

## DXGI

> [DXGI overview](https://learn.microsoft.com/en-us/windows/win32/direct3ddxgi/d3d10-graphics-programming-guide-dxgi)

![dxgi](images/dxgi.png)

从 Direct3D 10 开始，Direct3D 利用 DXGI 作为中间层来与显卡内核驱动交互

- `IDXGIFactory`
  - `IDXGIAdapter`：代表显卡
    - `IDXGIOutput`：代表显示器
    - `IDXGIDevice`：负责与显卡交互
      - `IDXGISwapChain`：负责与窗口交互
      - `IDXGIResource`：代表显存资源

用 `IDXGIFactory1::EnumAdapters1` 枚举 `IDXGIAdapter1`，按需选择用于创建设备的 Adapter。

> - 不要混用 DXGI 1.0 (IDXGIFactory) 和 DXGI 1.1 (IDXGIFactory1)
> - 不要在 DllMain 中调用 DXGI，因为 DXGI 可能需要加载 DLL
> - 不要在窗口线程中等待渲染线程，调用 `Present` 时渲染线程会同步等待 (`SendMessage`) 窗口线程

以下情况可能会触发错误 `DXGI_ERROR_DEVICE_REMOVED` 或 `DXGI_ERROR_DEVICE_RESET`

- 显卡驱动升级
- 系统切换使用显卡
- 显卡未响应或被重置
- 显卡被插入或移除
- GPU 超时检测和恢复（TDR）

可以在调用 `IDXGISwapChain::Present` 或 `WM_SIZE` -> `IDXGISwapChain::ResizeBuffers` 后检测并处理，届时需要销毁所有 DXGI/D3D 资源并重新创建

### Device

`IDXGIDevice` 通常通过 D3D11 API（如 `D3D11CreateDevice`）创建，再由 `ID3D11Device` `QueryInterface` 获取；**`ID3D12Device` 不实现 `IDXGIDevice`**（D3D12 改为直接将 `ID3D12CommandQueue` 传给 DXGI 创建 SwapChain）

在 DXGI 中 `IDXGIDevice` 负责创建资源和提交指令，但在上层的 D3D API 中将其职责拆分：

- D3D11
  - `ID3D11Device`：线程安全，负责创建资源对象
  - `ID3D11DeviceContext`：非线程安全，分为 Immediate Context（负责录制并提交指令）和 Deferred Context（多线程录制 `ID3D11CommandList`，最终在 Immediate Context 上 `ExecuteCommandList`）
  - Immediate Context 自动提交时机：
    - 指令缓冲区满时
    - CPU 同步等待 GPU 结果时，如 `Map`（非 discard/no-overwrite）或 `GetData`
    - 调用 `IDXGISwapChain::Present` 时
    - 调用 `ID3D11DeviceContext::Flush` 时
- D3D12
  - `ID3D12Device`：负责创建资源、PSO、Heap、Descriptor 等对象
  - `ID3D12CommandQueue`：负责提交指令，不同类型的 Queue（Direct / Compute / Copy）可并行执行
  - `ID3D12CommandList`：负责录制 GPU 指令（配合 `ID3D12CommandAllocator` 使用，支持多线程并发录制）

### Resource

> [Resources](https://learn.microsoft.com/en-us/windows/win32/direct3d10/d3d10-graphics-programming-guide-resources)

D3D 资源即对数据结构的抽象，通常存储于 GPU 显存中用作渲染管线的输入输出

- Buffer
  - Vertex
  - Index
  - Constant
  - Structured / Raw (`ByteAddressBuffer`)
- Texture
  - 1D (Array)
  - 2D (Array)
  - 3D

Vertex Buffer 用于存储结构化顶点数据的数组，如下图中每个元素包含顶点位置、法线、纹理坐标等

![vertex_buffer](images/vertex_buffer.png)

Index Buffer 用于存储顶点索引的数组，顶点数据通常有大量重复，使用索引引用可减少冗余

![index_buffer](images/index_buffer.png)

Constant Buffer 用于为着色器提供常量

![constant_buffer](images/constant_buffer.png)

Texture 是带格式的多维 texel 网格，不同于线性 Buffer；支持坐标采样（filter/address）、mipmap/array 子资源，并可用作渲染、深度或 MSAA 资源。其内部布局通常由 GPU 管理，CPU 拷贝需遵循 footprint（含 `RowPitch`）。

![texture1d](images/texture1d.png) ![texture2d](images/texture2d.png) ![texture3d](images/texture3d.png)

每个元素的格式分为强类型（Typed）和弱类型（Typeless）。强类型在创建资源时即固定格式，不可更改，利于驱动优化；弱类型资源则通过 Resource View 解释为具体格式，只要元素位长兼容即可按不同视图绑定（如同一份深度缓冲既作 DSV 写入又作 SRV 读取）。

**Resource View（资源视图）**：资源本身只是内存布局，必须通过 View 绑定到管线（D3D12 中对应 Descriptor）

| View                        | 用途                             | 常见场景                                |
| --------------------------- | -------------------------------- | --------------------------------------- |
| SRV (Shader Resource View)  | 着色器只读                       | 纹理采样、`StructuredBuffer`            |
| RTV (Render Target View)    | OM 阶段颜色输出                  | Back buffer、GBuffer、offscreen RT      |
| DSV (Depth Stencil View)    | OM 阶段深度/模板测试写入         | Depth buffer、shadow map                |
| UAV (Unordered Access View) | 着色器随机读写                   | Compute shader 输出、RWTexture/RWBuffer |
| CBV (Constant Buffer View)  | 着色器常量输入（D3D12 显式视图） | 每帧/每物体常量                         |

**GPU 资源如何与 CPU 内存交互（ [D3D11_USAGE](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_usage)）？**

| Resource Usage | Default | Immutable | Dynamic | Staging |
| -------------- | ------- | --------- | ------- | ------- |
| GPU-Read       | yes     | yes       | yes     | yes¹    |
| GPU-Write      | yes     |           |         | yes¹    |
| CPU-Read       |         |           |         | yes¹    |
| CPU-Write      |         |           | yes     | yes¹    |

| Resource Can Be Bound As | Default | Immutable | Dynamic | Staging |
| ------------------------ | ------- | --------- | ------- | ------- |
| Input to a Stage         | yes²    | yes       | yes³    |         |
| Output from a Stage      | yes²    |           |         |         |

> 1. GPU 不能直接读写 Staging 资源，只能通过拷贝到另一个资源来读写
> 2. Default 资源不能同时对同一个子资源进行读写
> 3. Dynamic 资源只能是单个子资源，不能是数组，不能有 mipmap

4 种类型在 CPU/GPU 访问性能间做权衡。只有 Dynamic 和 Staging 可用 `Map` 映射到 CPU 虚拟地址，使用完毕后需成对调用 `Unmap`：

- `Dynamic` + `D3D11_MAP_WRITE_DISCARD`：驱动内部做 buffer renaming，分配新显存块，**不阻塞 GPU**（适合每帧更新的 CB/VB）
- `Dynamic` + `D3D11_MAP_WRITE_NO_OVERWRITE`：承诺不覆盖 GPU 正在读取的区域，**不阻塞 GPU**（适合单帧多次追加写入）
- `Staging` 读回（或非 discard/no-overwrite 映射）：若 GPU 尚在使用该资源，默认**同步阻塞**直到 GPU 完成；可传 `D3D11_MAP_FLAG_DO_NOT_WAIT` 改为直接返回 `DXGI_ERROR_WAS_STILL_DRAWING`

**GPU 资源如何与 CPU 内存交互（D3D12）？**

D3D12 将底层内存与资源视图拆为三层：`ID3D12Heap`（无类型裸内存） → `ID3D12Resource`（统一表示 Buffer / Texture，赋予维度、格式与布局） → `Descriptor`（绑定到管线的视图，存放于 `ID3D12DescriptorHeap`，注意与存资源数据的 `ID3D12Heap` 区分）。资源创建方式：

- `CreateCommittedResource`：自动创建隐式专属 Heap + 1 个 `ID3D12Resource`（最常用，但开销较大、无法复用显存）
- `CreatePlacedResource`：在手动 `CreateHeap` 出的内存块指定偏移处创建资源，支持子分配与显存 Aliasing（生命周期不重叠的资源复用同一块显存）
- `CreateReservedResource`：仅分配 GPU 虚拟地址，后续按 Tile 动态映射到物理 Heap（Sparse Resource / 虚拟纹理）

| `D3D12_HEAP_TYPE` | 独显物理位置 & CPU 缓存                    | CPU / GPU 访问                       | 大致对应 D3D11 Usage             |
| ----------------- | ------------------------------------------ | ------------------------------------ | -------------------------------- |
| `DEFAULT`         | 显卡 VRAM（`L1`）                          | CPU 不可访问；GPU 读/写最快          | `Default`、`Immutable`           |
| `UPLOAD`          | 主板 RAM（`L0`，Write-Combined）           | CPU 顺序写快、读极慢；GPU 跨 PCIe 读 | `Dynamic`、上传用 `Staging`      |
| `READBACK`        | 主板 RAM（`L0`，Write-Back Cached）        | CPU 读快；GPU 仅通过 `Copy*` 写入    | 回读用 `Staging`                 |
| `CUSTOM`          | 手动指定 `MemoryPool` 与 `CPUPageProperty` | 自定义                               | 无（主要用于核显/主机 UMA 优化） |

> 注：较新版本另提供 `GPU_UPLOAD`（依赖 Resizable BAR，通过 PCIe BAR 将 VRAM 映射到 CPU 地址空间，允许 CPU 直写 VRAM）。核显/主机等 UMA 架构只有共享 RAM，无独立 VRAM。

- **底层传输机制**：常规路径下 CPU 写入 `UPLOAD` 仍在主板 RAM，**不会自动同步到显存**，也不是驱动靠 CPU 搬运；提交 `CopyBufferRegion` / `CopyTextureRegion` 后，由 **GPU DMA 引擎（Copy Engine）**跨 PCIe 主动从 RAM 拉入 VRAM（或从 VRAM 写回 `READBACK` RAM）。Shader 直接读取 `UPLOAD`（如每帧 CBV）则是执行时按需跨 PCIe 读取
- **对比 D3D11 的关键差异**：
  - `Staging` 拆分为 `UPLOAD`（WC）与 `READBACK`（WB），分别匹配 CPU 写与 CPU 读的最优缓存策略
  - 取消 `Immutable`：静态资源放 `DEFAULT` 堆、初始化拷贝后不再写即可
  - 无 `MAP_WRITE_DISCARD` 自动重命名：`UPLOAD` 支持持久 `Map`（Persistent Mapping），但需自行通过 Ring Buffer / 多帧缓冲 + `ID3D12Fence` 避免覆写 GPU 正在读取的区域

### SwapChain

> [DXGI overview](https://learn.microsoft.com/en-us/windows/win32/direct3ddxgi/d3d10-graphics-programming-guide-dxgi)  
> [Present Latency, DWM and Waitable Swapchains](https://jackmin.home.blog/2018/12/14/swapchains-present-and-present-latency/)  
> [Sample Application for Direct3D 12 Flip Model Swap Chains](https://www.intel.com/content/www/us/en/developer/articles/code-sample/sample-application-for-direct3d-12-flip-model-swap-chains.html)  
> [Advanced API Performance: Swap Chains](https://developer.nvidia.com/blog/advanced-api-performance-swap-chains/)  
> [Variable refresh rate displays](https://learn.microsoft.com/en-us/windows/win32/direct3ddxgi/variable-refresh-rate-displays)

#### Present Mode：Blt / Flip

SwapChain 有若干个缓冲区，通常将其中一个作为渲染目标。`SwapEffect` 由两个维度组成：呈现模型（Blt / Flip）和缓冲区内容策略（`DISCARD` / `SEQUENTIAL`）

| 模型 | `DISCARD`                       | `SEQUENTIAL`                       |
| ---- | ------------------------------- | ---------------------------------- |
| Blt  | `DXGI_SWAP_EFFECT_DISCARD`      | `DXGI_SWAP_EFFECT_SEQUENTIAL`      |
| Flip | `DXGI_SWAP_EFFECT_FLIP_DISCARD` | `DXGI_SWAP_EFFECT_FLIP_SEQUENTIAL` |

**`DISCARD` vs `SEQUENTIAL`（两种模型通用）**：`SEQUENTIAL` 按缓冲区顺序轮转，并保证 `Present` 后保留其内容；`DISCARD` 不保证保留后缓冲区内容。缓冲区轮转顺序不等于帧显示顺序；帧调度由呈现模型和 `SyncInterval` 决定。增量更新中，脏矩形可用于 Blt `SEQUENTIAL` 和 Flip；滚动区域仅支持 Flip。

![flip](images/flip.png)

Blt 模式下，`Present` 会将后缓冲区内容复制到 DWM 的 redirection surface，再由 DWM 合成显示；SwapChain 缓冲区不与 DWM 共享。

Flip 模式下，SwapChain 缓冲区与 DWM 共享，合成时可省去一次复制。`Present` 后，缓冲区由 DXGI/DWM 使用，应用不能直接覆写；待系统不再使用后才可复用，期间通过 GPU 同步协调。Flip 至少需要 2 个缓冲区。

`IDXGIFactory2::CreateSwapChainForHwnd` 为指定的 `HWND` 创建 SwapChain，通过 `DXGI_SWAP_CHAIN_DESC1` 指定格式、缓冲区数量和 `SwapEffect` 等。

- D3D11：创建时 `pDevice` 传 `ID3D11Device`；Flip 模式下使用索引 0 的缓冲区，`Present` 后 RTV 会解绑，下一帧需重新调用 `OMSetRenderTargets`
- D3D12：创建时 `pDevice` 传 Direct 类型的 `ID3D12CommandQueue`，而不是设备；每帧通过 `IDXGISwapChain3::GetCurrentBackBufferIndex()` 获取当前 Back Buffer 索引

#### Present 流程与帧延迟

完整渲染工作流程（以窗口化 Flip 模式为例）：

1. CPU 阶段：CPU 录制用于渲染当前帧的指令（图形、拷贝、计算等）并提交到 GPU
2. CPU 提交阶段：调用 `Present` 将当前帧入队；当 Present 队列达到 Maximum Frame Latency 上限时，`Present` 阻塞等待队头帧出队释放槽位
3. GPU 阶段：GPU 开始渲染当前帧并将结果写入 Back Buffer 并交换到 Front Buffer
4. DWM 阶段：等到下个 VBLANK 时 DWM 被唤醒，读取应用的 Front Buffer 进行合成（若 1 个 VBLANK 期间完成了多次步骤 1~3 则只有最后渲染的帧被显示），并将结果输出到 DWM 的 Front Buffer
5. Display 阶段：再等到下个 VBLANK 时将 DWM 的 Front Buffer 输出到屏幕

![present](images/present.png)

通常情况：2 Buffer, 3 Maximum Frame Latency, Present Without Vsync, CPU Time < GPU Time

如下图，当 GPU 渲染时间大于 CPU 渲染时间（性能瓶颈在 GPU）时，为了限制 CPU 持续提交指令导致帧延迟无限增大，DXGI 提供 Maximum Frame Latency 机制限制已提交但未完成的帧数；超过限制时 `Present` 会阻塞直到队列中有槽位释放。

![present1](images/present1.png)

可利用 `DXGI_SWAP_CHAIN_FLAG_FRAME_LATENCY_WAITABLE_OBJECT` 将 `Present` 的等待提前到 CPU 阶段之前，从而降低帧内延迟（代价是 FPS 可能略降）。若渲染时长超过一个 VBLANK，则至少需要设置最大帧延迟为 2 以保证 CPU 和 GPU 并行运行。

![present2](images/present2.png)

> **Present 队列出队时机**：缓冲被判定为可被释放重用即可出队。GPU 完成渲染仅表示该帧进入**就绪态（Ready）**，并不立刻出队。真正出队并释放队列槽位（及 Waitable 对象信号量）的时机为：开启 VSync（`SyncInterval >= 1`）时，需等到 **VBLANK 由 DWM / 显示引擎消费切换**后出队（这也是 VSync 会将 CPU 限速在刷新率的原因）；关闭 VSync（`SyncInterval = 0`，适用于所有 Flip Model）时，会取消上一帧剩余 VBLANK 等待，若 VBLANK 前有新帧就绪，旧帧会被**直接顶替丢弃并提前出队**。

#### VSync 与 Tearing

`IDXGISwapChain::Present(SyncInterval, Flags)` 决定垂直同步与队列调度策略（对应 Vulkan 常见的 `FIFO` / `Mailbox` / `Immediate`）：

| 设置                                             | 对应模式      | 行为                                                                                                                                            |
| ------------------------------------------------ | ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `SyncInterval = 0`, `Flags = 0`                  | **Mailbox**   | 关闭 VSync（取消上一帧剩余 VBLANK 等待），渲染完立刻用新帧顶替队列中未显示的旧帧，显示端仍在下一个 VBLANK 切换，不撕裂（类似 Nvidia Fast Sync） |
| `SyncInterval = 0`, `DXGI_PRESENT_ALLOW_TEARING` | **Immediate** | 不等 VBLANK 立即切出，允许撕裂、延迟最低，且是支持 VRR（G-Sync / FreeSync）的必要条件（需创建时带 `DXGI_SWAP_CHAIN_FLAG_ALLOW_TEARING`）        |
| `SyncInterval = 1`                               | **FIFO**      | 开启 VSync，严格先进先出，等待 1 个 VBLANK（帧率上限 = 刷新率），不撕裂                                                                         |
| `SyncInterval = 2`                               | **FIFO**      | 等待 2 个 VBLANK（帧率上限 = 刷新率 / 2），不撕裂                                                                                               |

> 注意：FPS 和延迟表现取决于渲染帧率与屏幕刷新率的关系，以及瓶颈在 CPU 还是 GPU。驱动面板常见策略（如 Nvidia）：Off（关 VSync）、On（开 VSync）、Fast（Mailbox，超过刷新率丢弃多余帧）、Adaptive（类似 `FIFO_RELAXED`，低于刷新率时自动关闭 VSync）、Adaptive Half（半刷新率）。

#### 实际呈现路径与全屏

| 呈现路径                                                                               | 前缓冲占用与复用时机                                                                                                           |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| DWM 合成（`Composed: Flip`）                                                           | DWM 将应用缓冲作为合成输入；读完后即可复用，显示器扫描的是 DWM 合成结果                                                        |
| 硬件直出（`Independent Flip` / `Hardware Composed: Independent Flip` / `Legacy Flip`） | 显示控制器直接扫描应用缓冲；切换到另一缓冲并停止读取后，旧缓冲才可复用。无撕裂时通常在 VBlank 切换，允许撕裂时可在扫描途中切换 |

全屏模式或无边框全屏窗口（Independent Flip / Direct Flip）可绕过 DWM 合成直接将应用的 Front Buffer 输出到屏幕，从而降低 DWM 引入的延迟：

- `IDXGIFactory::MakeWindowAssociation`：控制是否拦截窗口消息，如 `Alt+Enter` 切换全屏、`Print-Screen` 截屏
- `IDXGISwapChain::SetFullscreenState`：切换独占全屏模式，通常步骤如下：
  1. `IDXGISwapChain::GetContainingOutput` 选择合适的屏幕
  2. `IDXGIOutput::FindClosestMatchingMode` 选择合适的屏幕分辨率
  3. `IDXGISwapChain::ResizeTarget` 调整窗口大小/屏幕分辨率
  4. 触发 `WM_SIZE` 消息：释放所有 SwapChain 相关的 Buffer → `IDXGISwapChain::ResizeBuffers` → 重新获取 Buffer
  5. `IDXGISwapChain::SetFullscreenState` 切换全屏模式
- `DXGI_SWAP_CHAIN_FLAG_ALLOW_MODE_SWITCH`：全屏模式下调用 `ResizeTarget` 时自动切换显示器分辨率
- 全屏模式下如果 Target 大小与 Buffer 大小不匹配，或 `DXGI_MODE_DESC` 刷新率与屏幕不匹配，Flip 模式可能退化（甚至无法走 Direct Flip）
- 现代实践：D3D12 仍支持 `SetFullscreenState`，但微软已不推荐独占全屏（Win10+ Fullscreen Optimizations 会将独占全屏转为优化无边框全屏）；推荐 **Borderless Fullscreen + Flip Model + `ALLOW_TEARING`**。UWP / `CreateSwapChainForComposition` 不支持独占全屏
- 注意退出独占全屏模式后再释放 SwapChain

**PresentMon 呈现路径**

PresentMon 通过捕获 Windows ETW（DXGI / DWM / `dxgkrnl`）事件，反映每一帧实际走的合成与显示路径（从慢到快）：

| PresentMon `PresentMode`              | 经过 DWM GPU 合成？ | 拷贝像素？     | 底层原理                                                                                                                                        |
| ------------------------------------- | ------------------- | -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `Composed: Copy with GPU/CPU GDI`     | 是                  | **是**（Blt）  | 旧 Blt 模型，Back Buffer 拷贝到 DWM 重定向表面后再合成，开销与延迟最高                                                                          |
| `Composed: Flip`                      | 是                  | 否（共享缓冲） | 窗口化 Flip 模型，但窗口非全屏或被遮挡，仍由 DWM 在 VBLANK 跑 GPU 合成                                                                          |
| `Hardware Composed: Independent Flip` | **硬件 MPO 合成**   | 否             | 显卡支持 **MPO（Multi-Plane Overlay）** 时，显示控制器硬件直接将应用平面与 DWM 桌面/覆盖层（音量条、Game Bar 等）叠加输出，非全屏也可低延迟直出 |
| `Hardware: Independent Flip`          | **否**（绕过 DWM）  | 否             | 无边框全屏（Flip 模型且无遮挡）的最佳路径，DWM 让位、`dxgkrnl` 直接交给显示控制器扫描输出，兼具秒切 Alt-Tab 与独占全屏低延迟                    |
| `Hardware: Legacy Flip`               | **否**（绕过 DWM）  | 否             | 传统独占全屏（`SetFullscreenState(TRUE)`），绕过 DWM 但切屏会重设显示模式（Win10/11 FSO 通常会尽量将其转为 `Independent Flip`）                 |

> 关键耦合：真正的 **Immediate**（允许撕裂 / VRR）只在绕过 DWM GPU 合成的硬件直出路径（`Independent Flip` / `Hardware Composed: Independent Flip` / `Legacy Flip`）下生效；退回 `Composed: Flip` 时，即便传 `SyncInterval = 0`，底层实际仍退化为 **Mailbox**，不会撕裂。

#### Present1 增量更新

SwapChain 提交缓冲区给 DWM 时可以使用 `IDXGISwapChain1::Present1` 的增量更新功能，即脏矩形和滚动区域

![dirty](images/dirty.png)

假设一共 n 个缓冲区，则作为当前渲染目标的缓冲区中保存的是距今 n 帧前的内容；为了更新当前帧，除了渲染当前帧的脏矩形外，还需要拷贝过去 n-1 帧的脏矩形并集。

![dirty2](images/dirty2.png)

对于 Blt 模式，若只有一个缓冲区则无需跟踪脏矩形（每帧全量重绘）；若有多个缓冲区则与 Flip 模式类似。Blt 模式无法使用滚动区域，且多重采样无法与增量更新同时使用。脏矩形更新计算公式如下，0 代表当前缓冲区，buffer 为缓冲区数量。

![dirty3](images/dirty3.png)

### Misc

- [Desktop Duplication API](https://learn.microsoft.com/en-us/windows/win32/direct3ddxgi/desktop-dup-api)：高效捕获桌面帧（录屏/远程桌面常用）
- [Multi-adapter systems](https://learn.microsoft.com/en-us/windows/win32/direct3d12/multi-engine)：多 GPU / 多引擎协作
- [Improved usage of shared resources and synchronized events](https://learn.microsoft.com/en-us/windows/win32/direct3ddxgi/dxgi-1-2-improvements#improved-usage-of-shared-resources-and-synchronized-events)：跨进程/跨设备共享显存与 `IDXGIKeyedMutex`
- [Waiting on an event when rendering is unnecessary](https://learn.microsoft.com/en-us/windows/win32/direct3ddxgi/waiting-when-occluded)：窗口被遮挡时暂停渲染
- [Use DirectX with Advanced Color on high/standard dynamic range displays](https://learn.microsoft.com/en-us/windows/win32/direct3darticles/high-dynamic-range)：HDR 输出与色彩空间配置

## Direct3D 11 vs 12

| 维度           | Direct3D 11（驱动隐式管理）                                           | Direct3D 12（应用显式控制）                                                                    |
| -------------- | --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| 显存与资源     | `D3D11_USAGE` + 驱动托管内存                                          | `ID3D12Heap`（Default/Upload/Readback）+ Committed / Placed Resource                           |
| 资源绑定       | 槽位绑定（`VSSetConstantBuffers` 等），单 View 绑定                   | `Root Signature` + `Descriptor Heap`（Descriptor Table / Root CBV/SRV/UAV）                    |
| 管线状态       | 分散设置（VS/PS/Blend/Depth/Rasterizer 各自绑定），驱动运行期编译合并 | 预编译不可变的 `PSO`（Pipeline State Object），减少运行时卡顿                                  |
| 指令录制与提交 | Immediate Context（单线程）+ Deferred Context                         | `CommandAllocator` + `CommandList`（多线程录制）→ `CommandQueue::ExecuteCommandLists`          |
| 资源状态与同步 | 驱动自动追踪读写依赖并插入屏障                                        | 显式 `Resource Barrier`（Legacy / Enhanced Barriers）+ `ID3D12Fence`（CPU-GPU / Queue 间同步） |
| 调试与容错     | 驱动兜底多，上手快                                                    | 几乎无兜底，开发期必须开启 Debug Layer + GPU-Based Validation                                  |

## Graphics Pipeline

> [Graphics pipeline](https://learn.microsoft.com/en-us/windows/win32/direct3d11/overviews-direct3d-11-graphics-pipeline)

|                 Direct3D 11 Graphics Pipeline                 |               Direct3D 12 Graphics Pipeline               |
| :-----------------------------------------------------------: | :-------------------------------------------------------: |
| ![Direct3D 11 Graphics Pipeline](images/graphicspipeline.png) | ![Direct3D 12 Graphics Pipeline](images/pipelinedx12.png) |

> D3D11 各可编程着色器阶段（`VS` / `HS` / `DS` / `GS` / `PS` / `CS`）遵循统一的绑定模式：`Create<Stage>Shader`、`<Stage>SetShader`、`<Stage>SetConstantBuffers`、`<Stage>SetShaderResources`、`<Stage>SetSamplers`（CS 额外有 `CSSetUnorderedAccessViews`）。

### Input Assembler Stage

输入装配阶段负责从 Vertex/Index Buffer 读取图元数据、装配图元并附加系统生成值（如 `SV_VertexID`、`SV_InstanceID`），对应顶点着色器的输入布局（`InputLayout` / `IASetPrimitiveTopology`）。

**Instancing**：一次 draw call 绘制同一 mesh、同一 shader/state 的多个 instance，减少 CPU 提交开销（`DrawInstanced` / `DrawIndexedInstanced`）

| Instance 数据来源          | 做法                                                                                                      |
| -------------------------- | --------------------------------------------------------------------------------------------------------- |
| Per-instance vertex buffer | input element 设 `D3D11_INPUT_PER_INSTANCE_DATA`，`InstanceDataStepRate = 1` 即每个 instance 前进一个元素 |
| `SV_InstanceID`            | VS 中用它索引 `StructuredBuffer` / constant buffer 中的 instance data                                     |

- GPU-driven：`DrawIndexedInstancedIndirect`（D3D12 用 `ExecuteIndirect`），instance 数量由 GPU culling 结果写入 argument buffer
- 坑：`SV_InstanceID` 总是从 0 开始，不包含 `StartInstanceLocation`；但 per-instance vertex buffer 的读取会加上该偏移
- 不同 mesh 不能合并到一个 instanced draw，需要 merge mesh 或 multi-draw indirect

### Vertex Shader Stage

顶点着色器输入一个顶点并输出一个顶点，处理 IA 阶段输入的每个顶点（包括邻接顶点），通常负责坐标变换、蒙皮、顶点属性计算等

- [Transformations](https://learnopengl-cn.github.io/01%20Getting%20started/07%20Transformations/)
  - 向量与标量运算：加法、乘法
  - 向量与向量运算：取反、加法、长度、点乘、叉乘
  - 向量与矩阵运算：单位、平移、旋转、缩放
- [Coordinate Systems](https://learnopengl-cn.github.io/01%20Getting%20started/08%20Coordinate%20Systems/)
  - 局部空间 (Local Space) → 世界空间 (World Space) → 观察空间 (View Space) → 裁剪空间 (Clip Space / 齐次空间，参考 [D3DXMatrixPerspectiveFovLH](https://learn.microsoft.com/en-us/windows/win32/direct3d9/d3dxmatrixperspectivefovlh)) → 屏幕空间 (Screen Space)
  - FOV 通常使用垂直角度（fovy），因为屏幕宽度比例变化比高度更常见
  - 透视投影输出齐次坐标，clip space 中 $w_c = Z$，可在透视除法前直接用 $w_c$ 做视锥裁切（$-w_c \le x_c, y_c \le w_c,\ 0 \le z_c \le w_c$）；透视除法后 NDC 的 $z = \frac{Z_f}{Z}\frac{Z-Z_n}{Z_f-Z_n}$（按 $1/Z$ 分布），这样才能在屏幕空间线性插值 $1/Z$ 以实现透视正确插值，代价是标准 Z 下精度集中在近平面附近、远处易 z-fighting（解法见 [Reverse-Z](#depth-test)）

### Tessellation Stages

镶嵌阶段负责动态曲面细分

- Hull-Shader Stage：计算细分因子（tessellation factors）并处理控制点
- Tessellator Stage：固定功能，按细分因子生成细分网格
- Domain Shader Stage：根据细分坐标计算新顶点的最终位置与属性

### Geometry Shader Stage

几何着色器输入一个图元（可包含邻接顶点）并输出 `tristrip`、`linestrip` 或 `pointlist`，可用于动态粒子、毛发生成、阴影体积等；**注意现代 GPU 上 GS 往往性能较差（受限于输出缓冲与并行度），大量场景已改用 Compute Shader 或 Mesh Shader（D3D12）替代**。

### Stream Output Stage

流输出阶段（`SOSetTargets`）可将 GS 或 VS 的输出结果写回 Buffer（输出格式转为不带邻接顶点的 triangle/line/point list），供后续管线重新绑定或读回 CPU。

### Rasterizer Stage

光栅化阶段（`RSSetViewports` / `RSSetScissorRects` / `RSSetState`）负责：

1. 接收未做透视除法的齐次坐标（观察空间视角下 x 轴向右、y 轴向上、z 轴向远）
2. 图元裁切（视锥裁切）和剔除（背面剔除）
3. 透视除法，将顶点坐标归一化到 NDC（$-1.0 \le x, y \le 1.0;\ 0 \le z \le 1.0$）
4. 视口变换到屏幕坐标（原点在左上角，x 轴向右、y 轴向下），再应用剪刀矩形（Scissor Rect）裁切，参考 [What is the purpose of glScissor?](https://gamedev.stackexchange.com/questions/40704/what-is-the-purpose-of-glscissor)
5. 按 [Rasterization Rules](https://learn.microsoft.com/en-us/windows/win32/direct3d11/d3d10-graphics-programming-guide-rasterizer-stage-rules)（top-left rule）决定覆盖哪些像素/采样点
6. 多重采样与属性插值（[Center or Centroid?](https://www.opengl.org/pipeline/article/vol003_6/)，见 [Anti-Aliasing](#anti-aliasing)）

### Pixel Shader Stage

像素着色器对每个被覆盖的像素（或 MSAA sample）执行着色，并输出到 0 ~ 8 个 Render Target（MRT）。硬件以 2x2 quad 为单位调度执行以便计算屏幕空间导数（`ddx` / `ddy`）。

### Output Merger Stage

输出混合阶段（`OMSetDepthStencilState` / `OMSetBlendState` / `OMSetRenderTargets`）负责：

1. 深度测试（尽可能提前到 PS 之前，见 [Depth Test](#depth-test)）
2. 模板测试
3. 像素混合（[DirectX render to texture alpha blending](https://stackoverflow.com/a/27932112/21201111)）

### Compute Shader

Compute Shader（CS）独立于图形管线，用于通用 GPU 并行计算（软件 Hi-Z、GPU culling、光照剔除、粒子更新、后处理等）。

- **调度模型**：CPU 调用 `Dispatch(X, Y, Z)` 启动 $X \times Y \times Z$ 个 Thread Group；每个 Group 内包含 `[numthreads(x, y, z)]` 个线程（通常取 32 或 64 的倍数以匹配 GPU warp/wavefront 大小）
- **常用系统值**：
  - `SV_GroupID`：当前 Group 在 Dispatch 中的 3D 索引
  - `SV_GroupThreadID`：线程在 Group 内的 3D 索引
  - `SV_DispatchThreadID`：线程在全局中的 3D 索引（`GroupID * numthreads + GroupThreadID`）
  - `SV_GroupIndex`：线程在 Group 内扁平化后的 1D 索引
- **共享内存与同步**：同 Group 内线程可通过 `groupshared` 变量共享片上高速内存，需用 `GroupMemoryBarrierWithGroupSync()` 同步；跨 Group 无法直接同步（需拆分 Dispatch 或使用原子操作）
- **输入输出**：通过 SRV/CBV 读取，通过 **UAV**（`RWBuffer` / `RWStructuredBuffer` / `RWTexture2D`）随机读写；D3D12 中连续读写同一 UAV 之间需插入 UAV Barrier

### Depth Test

Depth/stencil test 逻辑上在 PS 之后，GPU 和应用会在多个层级提前剔除以减少 overdraw。按执行顺序：

| 机制                                   | 时机          | 粒度                                  | 实现                          | 说明                                                                  |
| -------------------------------------- | ------------- | ------------------------------------- | ----------------------------- | --------------------------------------------------------------------- |
| 软件 Hi-Z（Hi-Z occlusion culling）    | draw 之前     | object / instance / cluster / meshlet | 应用（通常为 compute shader） | 用 depth pyramid 测试包围盒，结果写入 indirect args；省掉整个 draw    |
| 硬件 Hi-Z（Hierarchical Z / Coarse Z） | 光栅化阶段    | tile                                  | GPU 固定功能，对应用透明      | 用 tile 的保守深度范围（min/max）整块剔除；只剔除，不确定时交给下一级 |
| Early-Z                                | PS 之前       | pixel/sample                          | GPU 固定功能                  | 完整 depth/stencil test，被遮挡的不执行 PS                            |
| Late-Z                                 | PS 之后（OM） | pixel/sample                          | GPU 固定功能                  | 被遮挡的 PS 白执行                                                    |

Reverse-Z 不是剔除阶段，而是 depth 编码方式，会改变以上所有层级的比较方向

**退化为 Late-Z**：

- PS 写 `SV_Depth`；改用 conservative depth（`SV_DepthGreaterEqual` / `SV_DepthLessEqual`）可保留部分提前剔除
- PS 使用 `discard` / `clip` 或开启 alpha-to-coverage，深度是否写入要等 PS 结束才确定
- PS 写 UAV 等有副作用的操作；可用 `[earlydepthstencil]` 强制在 PS 前测试
- 硬件 Hi-Z 还可能因帧中途改变 depth comparison 方向而失效（依硬件而定）

**软件 Hi-Z**：

- Depth pyramid：mip0 为 depth，每级取 2x2 中最远的深度（标准 Z 取 max，Reverse-Z 取 min）
- 测试：按包围盒的屏幕投影大小选 mip，使其只覆盖少量 texel；包围盒最近深度比这些 texel 的最远深度还远则剔除
- 深度来自上一帧或本帧先画的 occluder，可能错剔，需 two-pass：用上一帧的 Hi-Z 剔除并绘制 → 用新 depth 重建 Hi-Z → 重新测试被剔除的物体，补画新可见的
- 例：UE5 Nanite、GPU-driven pipeline

**Reverse-Z**：

> [Depth Precision Visualized](https://developer.nvidia.com/content/depth-precision-visualized)

- 映射：near → 1，far → 0（投影矩阵中交换 near/far），可使用 infinite far plane
- 原理：透视投影后 depth 按 1/z 分布，精度集中在 near 附近；float 在 0 附近精度最高，反转后正好补偿 far 处，减少远处 z-fighting
- 需配合 `DXGI_FORMAT_D32_FLOAT`；`D24_UNORM` 为定点均匀分布，收益很小
- 需同步修改：depth func（`LESS` → `GREATER`，`LESS_EQUAL` → `GREATER_EQUAL`）、depth clear 值（1.0 → 0.0）、`DepthBias` / `SlopeScaledDepthBias` 符号、软件 Hi-Z pyramid（改取 min）、depth 线性化和位置重建公式

**实践**：

- Opaque 物体按 front-to-back 排序
- Depth Prepass（Z-Prepass）：先只写深度，主 pass 用 `EQUAL`（或 `LESS_EQUAL`，Reverse-Z 下为 `GREATER_EQUAL`）并关闭 depth write，使每个 pixel 只 shade 一次；代价是几何处理两遍
- Transparent 物体按 back-to-front 绘制，关闭 depth write

### Texture Sampling

Sampler state 决定如何从 texture 读取值

| 设置         | 选项                               | 用途                                                                                                                  |
| ------------ | ---------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Filter       | Point / Linear / Anisotropic       | magnification 用 bilinear；minification 用 mipmap 避免闪烁；trilinear 在相邻 mip 间再插值；anisotropic 改善斜视角表面 |
| Address mode | Wrap / Mirror / Clamp / Border     | UV 超出 [0, 1] 时的处理                                                                                               |
| LOD          | `MipLODBias` / `MinLOD` / `MaxLOD` | 调整、限制 mip 选择                                                                                                   |
| Comparison   | `ComparisonFunc` + `SampleCmp`     | shadow map 的硬件 PCF                                                                                                 |

- mip level 由 UV 的屏幕空间导数（`ddx` / `ddy`）决定；PS 以 2x2 quad 为单位执行来求导数，小三角形会浪费 helper lanes（quad overdraw）
- `Sample` 依赖隐式导数，通常只能在 PS 中使用（SM 6.6 起 CS 也支持）；其他 stage 用 `SampleLevel` / `SampleGrad`
- 非 uniform 控制流中隐式导数未定义：先在分支外采样，或在分支外求导数后用 `SampleGrad`
- `*_SRGB` format：采样时先转为 linear 再 filter，写入 RTV 时自动编码回 sRGB（参考 [Using gamma correction](https://learn.microsoft.com/en-us/windows/win32/direct3ddxgi/using-gamma-correction)）

### Anti-Aliasing

Aliasing 来源：几何边缘（每个 pixel 只在中心采样一次）、纹理（由 mipmap 解决）、shading（高频 specular 等）

| 方法        | 原理                                                                                                       | 特点                                                                                                         |
| ----------- | ---------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| SSAA        | 以更高分辨率渲染后降采样，每个 sample 都执行 PS                                                            | 质量最好，开销与 sample 数成正比                                                                             |
| MSAA        | 每个 pixel 有多个 coverage/depth sample，PS 通常每 pixel 只执行一次，结果写入被覆盖的 sample，最后 resolve | 只处理几何边缘，对 shading/纹理 aliasing 无效；与 deferred shading 结合代价高                                |
| FXAA / SMAA | 对最终图像做 edge detection 后混合边缘                                                                     | 便宜，纯后处理；会模糊细节，处理不了亚像素                                                                   |
| TAA         | 每帧对 projection 加 sub-pixel jitter（如 Halton 序列），按 motion vector reproject history 并累积         | 处理各类 aliasing；易 ghosting/blur，需 neighborhood clamp；DLSS / FSR / XeSS 基于同类 temporal accumulation |

MSAA 要点：

- RT/DS 需用 `DXGI_SAMPLE_DESC { Count, Quality }` 创建，先用 `CheckMultisampleQualityLevels` 查询支持情况
- Flip model swap chain 不支持 MSAA back buffer：先渲染到 MSAA RT，再用 `ResolveSubresource` 写入 back buffer
- PS 输入 `SV_SampleIndex` 或使用 `sample` 插值修饰符会使 PS 按 sample 执行，代价接近 SSAA
- `centroid` 插值：保证属性在三角形覆盖区域内插值，避免边缘 pixel 外插导致纹理采样错误
- Alpha-to-coverage：用 PS 输出的 alpha 生成 coverage mask，让 alpha-tested 植被边缘也能被 MSAA 平滑

## Frame Rendering

现代游戏引擎通常通过四层抽象将一帧的渲染逻辑映射到基础 3D API（1 帧 → N 个 Pass → M 个 PSO → K 次 Draw/Dispatch）：

| 引擎抽象            | 职责                                      | 对应底层 3D API（以 D3D12 为例）                                 |
| ------------------- | ----------------------------------------- | ---------------------------------------------------------------- |
| **Render Graph**    | 整帧 DAG 编排、显存复用与同步自动化       | `CommandList` 调度、`Resource Barrier`、Placed Resource aliasing |
| **Render Pass**     | 一个渲染阶段，声明输入/输出资源（RT、DS） | `OMSetRenderTargets`（或 `BeginRenderPass`）+ 阶段前后 Barrier   |
| **PSO**             | 某类材质/着色器的完整管线状态             | `SetGraphicsRootSignature` + `SetPipelineState`                  |
| **Draw / Dispatch** | 单个（或 Instanced）Mesh 绘制 / 计算任务  | 绑定 VB/IB 与参数 + `DrawIndexedInstanced` / `Dispatch`          |

### Render Pass

Pass 是帧中的一个逻辑渲染步骤：一组共享输入输出的 Draw / Dispatch，通过声明「读哪些资源、写哪些资源」与其他 Pass 连接。

典型 Deferred Rendering 帧：

| Pass                  | 输入                                | 输出                                           |
| --------------------- | ----------------------------------- | ---------------------------------------------- |
| Depth Prepass（可选） | 场景几何                            | depth                                          |
| Shadow                | 场景几何                            | shadow map                                     |
| GBuffer               | 几何、材质纹理、depth               | albedo / normal / roughness / motion vector 等 |
| Lighting              | GBuffer、depth、shadow map          | HDR scene color                                |
| Forward / Transparent | scene color、depth                  | scene color（读写混合）                        |
| Post Process          | scene color、history、motion vector | TAA、bloom、tonemapping 后的 LDR color         |
| UI                    | LDR color                           | back buffer                                    |

- **Pass 与 PSO / Draw**：一个 Pass 可包含 1 个 PSO（如全屏后处理）或多个 PSO（如 GBuffer / Forward 按材质切换），一个 PSO 下可提交多次 Draw。绘制前通常按 `RootSignature → PSO → 材质/Mesh` 排序以减少状态切换开销
- **格式契约与 PSO Cache**：D3D12 Graphics PSO 创建时必须与所在 Pass 的 `RTVFormats`、`DSVFormat`、`SampleDesc`（MSAA）严格匹配；工程中通常以 `(Shader, 管线状态, Pass 输出规格)` 为 Key 做 **PSO Cache**（Compute PSO 无 RT/DS 约束），把材质定义与具体 Pass 解耦
- **串行与并行**：Pass 内多 PSO/Draw 在 **API 语义上串行**（OM 对同一像素的深度测试与 Alpha 混合保序）；**CPU 端**可拆为多个 CommandList 多线程录制（各线程独立 Allocator 且不继承管线状态）；**GPU 端**只要无 Barrier，相邻 PSO/Draw 的着色阶段也会流水线重叠执行

### Render Graph

Render Graph（又称 Frame Graph，源自 Frostbite）将一帧描述为由 Pass 和 Resource 组成的 DAG，把原本易错的手写 Barrier、显存复用与多线程调度收口给框架统一管理：

| 阶段    | 工作                                                                                                                            |
| ------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Setup   | 每个 Pass 声明读写的资源（创建 transient 或 import 外部资源）并注册执行回调                                                     |
| Compile | 剔除无用 Pass；计算资源生命周期并对不重叠的 transient 资源做 memory aliasing；推导并插入 resource barrier；调度 async compute   |
| Execute | 按拓扑序由框架插入 barrier 与绑定 Pass 输出（RT/DS），再调用 Pass 回调录制内部的 `PSO + Draw/Dispatch`（可多线程录 CommandList） |

- **Transient resource**：仅本帧存活；D3D12 中通过 Placed Resource 共享同一 Heap 实现 aliasing，切换时插 aliasing barrier，并用 clear / copy / `DiscardResource` 初始化
- **Imported resource**：外部管理生命周期（如 swap chain back buffer、TAA history），不参与 aliasing，进出 Graph 时维护其初始与目标状态
- **Versioned handle**：同一资源被多次写入时生成新版本 handle，用于表达读写依赖顺序并维持 DAG
- **不可剔除标记**：有副作用的 Pass（如 readback、写入跨帧资源）需显式标记为不可剔除
- **常见实现**：UE RDG（`FRDGBuilder::AddPass`）、Unity SRP RenderGraph
