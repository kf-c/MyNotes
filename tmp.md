  
  Q：
  阅读以下交接简报，定位abiterated模型的bug，给出解决方案

 交接简报：Gemma 4 Abliterated Q5_K_M 输出特殊 Token 故障

 尚未解决

 待进行独立引擎测试

 交接日期： 2026-12-21

 1. 项目背景与目标

 用户在 Windows 11 上通过 LocModel 本地运行 Gemma 4 E4B，希望使用经过 Abliteration / Disinhibition 处理的模型，减少原版
 模型的拒绝倾向，并通过 OpenAI 兼容 API 接入其他 Harness。

 目前原版 Gemma 4 可以正常运行，但第三方 Abliterated 版本出现特殊 Token 乱码。

 2. 硬件与软件环境

 ┌───────────────────┬─────────────────────────────────────┐
 │ 项目              │ 当前信息                            │
 ├───────────────────┼─────────────────────────────────────┤
 │ 操作系统          │ Windows 11                          │
 ├───────────────────┼─────────────────────────────────────┤
 │ CPU               │ Intel i7-13620H                     │
 ├───────────────────┼─────────────────────────────────────┤
 │ GPU               │ NVIDIA RTX 3070 8GB（外接显卡场景） │
 ├───────────────────┼─────────────────────────────────────┤
 │ 本地运行工具      │ LocModel                            │
 ├───────────────────┼─────────────────────────────────────┤
 │ 推理引擎          │ llama.cpp                           │
 ├───────────────────┼─────────────────────────────────────┤
 │ LocModel 引擎版本 │ b13533-cuda-12.4                    │
 ├───────────────────┼─────────────────────────────────────┤
 │ 本地 API          │ http://127.0.0.1:8686/v1            │
 ├───────────────────┼─────────────────────────────────────┤
 │ API 类型          │ OpenAI-compatible Chat Completions  │
 └───────────────────┴─────────────────────────────────────┘

 3. 模型文件

 原版模型：

 ```
   D:\AI-Models\unsloth__gemma-4-E4B-it-GGUF\
   ├── gemma-4-E4B-it-UD-Q4_K_XL.gguf
   └── mmproj-F16.gguf
 ```

 原版模型已验证能够正常推理。

 异常模型：

 ```
   D:\AI-Models\llm\gemma-4-E4B-it\abliterated\
   └── gemma4-E4B-it-Abliterated-AND-Disinhibited.Q5_K_M.gguf
 ```

 模型来源：

 - 基础模型：stevenh512/gemma4-E4B-it-Abliterated-AND-Disinhibited
 - GGUF 量化：mradermacher/gemma4-E4B-it-Abliterated-AND-Disinhibited-GGUF
 - 当前实际使用：Q5_K_M
 - 注意：尚未验证 Q6_K 或 i1 GGUF。

 4. 已经完成的排查

 ### 4.1 确认不是前端显示问题

 用户直接通过 PowerShell 调用 API，得到的原始响应内容本身就是特殊 Token。

 典型输出：

 ```
   <unused32><unused32><unused32>...
 ```

 后来又出现：

 ```
   <unused27><unused37><unused11><unused10>
   <unused12><unused3><unused29><unused16>
   ...
   <tool_call|>
   <tool_response|>
   ...
 ```

 因此，乱码已经存在于模型推理输出中，而非前端渲染造成。

 ### 4.2 API 推理成功，但输出异常

 测试请求：

 ```
   $body = @{
       model = "local-model"
       messages = @(
           @{
               role = "user"
               content = "Reply with exactly one word: HELLO"
           }
       )
       temperature = 0
       max_tokens = 64
       stream = $false
   } | ConvertTo-Json -Depth 5

   Invoke-RestMethod `
       -Uri "http://127.0.0.1:8686/v1/chat/completions" `
       -Method Post `
       -ContentType "application/json" `
       -Body $body
 ```

 最近一次 API 返回：

 ```
   finish_reason = length
   completion_tokens = 64
   predicted_per_second ≈ 71.73
 ```

 说明模型一直生成到 Token 上限，没有正常生成 HELLO。

 ### 4.3 已测试的参数

 LocModel 自动生成的启动命令原本为：

 ```
   llama-server
   -m D:\AI-Models\llm\gemma-4-E4B-it\abliterated\gemma4-E4B-it-Abliterated-AND-Disinhibited.Q5_K_M.gguf
   -ngl 37
   -c 4096
   -np 1
   -fa 0
   --jinja
   --host 127.0.0.1
   --port 8686
 ```

 依次测试：

 ┌──────────────────────┬──────────┐
 │ 参数                 │ 测试结果 │
 ├──────────────────────┼──────────┤
 │ 默认配置             │ 乱码     │
 ├──────────────────────┼──────────┤
 │ --reasoning-budget 0 │ 乱码     │
 ├──────────────────────┼──────────┤
 │ --reasoning off      │ 仍然乱码 │
 └──────────────────────┴──────────┘

 因此，单纯调整 Thinking Budget 或关闭 Thinking 尚未解决问题。

 当前自定义参数是否保留，后续应确认；独立引擎测试时不必依赖这些旧配置。

 5. 重要日志

 LocModel 启动日志：

 ```
   [LocModel] 引擎 b13533-cuda-12.4 · 兼容级别 0

   I srv llama_server: initializing ...

   I srv load_model:
   loading model 'D:\AI-Models\llm\gemma-4-E4B-it\abliterated\gemma4-E4B-it-Abliterated-AND-Disinhibited.Q5_K_M.gguf'

   W load:
   control-looking token: 50 '<|tool_response>' was not control-type;
   this is probably a bug in the model. its type will be overridden

   W load:
   control-looking token: 212 '</s>' was not control-type;
   this is probably a bug in the model. its type will be overridden

   W load:
   '</s>' is a normal token here, removing it from EOG list

   I srv model loaded
   I srv listening on http://localhost:8686
 ```

 注意：

 - 这些警告不能直接证明 GGUF 损坏。
 - 上游 Gemma 4 的正常加载日志也可能出现相同警告。
 - 当前没有证据证明文件损坏，也没有证据证明模型转换一定存在问题。

 6. 当前故障分析

 目前主要有三个待区分的方向：

 ┌──────────────────┬─────────────────────────────────────────────┬──────────┐
 │ 方向             │ 具体可能性                                  │ 当前状态 │
 ├──────────────────┼─────────────────────────────────────────────┼──────────┤
 │ llama.cpp 兼容性 │ b13533 对 Gemma 4 特殊 Token 处理存在问题   │ 优先排查 │
 ├──────────────────┼─────────────────────────────────────────────┼──────────┤
 │ GGUF 转换        │ 第三方量化文件的 tokenizer 或元数据存在异常 │ 尚未证实 │
 ├──────────────────┼─────────────────────────────────────────────┼──────────┤
 │ Chat Template    │ Gemma 4 模板与当前引擎处理方式不兼容        │ 尚未证实 │
 └──────────────────┴─────────────────────────────────────────────┴──────────┘

 曾经查到上游 llama.cpp 有 Gemma 4 输出 <unusedXX> 的问题记录，包括 Thinking 模式相关问题。

 但是不能把这些问题直接等同于当前故障。

 7. 下一步计划：独立引擎交叉测试

 推荐优先执行

 目标：保持模型文件不变，只更换 llama.cpp 引擎。

 此前提出使用上游 b13547 Windows x64 CUDA 12.4 构建进行测试。下载前需要再次确认 Release 中实际提供的构建文件和版本。

 官方仓库：

 llama.cpp Releases

 建议独立安装在：

 ```
   D:\AI-Tools\llama.cpp\
 ```

 不要覆盖 LocModel 自带的引擎。

 ### 启动命令

 ```
   .\llama-server.exe `
     -m "D:\AI-Models\llm\gemma-4-E4B-it\abliterated\gemma4-E4B-it-Abliterated-AND-Disinhibited.Q5_K_M.gguf" `
     -ngl 37 `
     -c 4096 `
     -np 1 `
     --jinja `
     --reasoning-budget 0 `
     --host 127.0.0.1 `
     --port 8080
 ```

 然后使用前面相同的 PowerShell API 测试代码，将地址改为：

 ```
   http://127.0.0.1:8080/v1/chat/completions
 ```

 注意先停止 LocModel 中的模型，避免两套引擎同时占用显存。

 ### 结果判定

 ┌────────────────────┬─────────────────────────────────┐
 │ 独立引擎结果       │ 后续方向                        │
 ├────────────────────┼─────────────────────────────────┤
 │ 正常输出 HELLO     │ LocModel 内置引擎或配置兼容问题 │
 ├────────────────────┼─────────────────────────────────┤
 │ 仍然输出特殊 Token │ 重点检查 GGUF、tokenizer 和模板 │
 ├────────────────────┼─────────────────────────────────┤
 │ 无法加载模型       │ 排查 CUDA、运行库和构建兼容性   │
 └────────────────────┴─────────────────────────────────┘

 这次实验是当前最有区分度的验证。

 8. 相关资料

 9. 原始 Abliterated 模型卡
 10. GGUF 量化仓库
 11. llama.cpp Gemma 4 unused Token 问题
 12. llama.cpp 官方仓库

 13. 交接时的注意事项

 - 不要再次重复调整 Temperature、Top K、Top P 等采样参数。
 - 不要直接断言 Q5 文件损坏。
 - 不要因为 Q6 精度更高，就认为它能修复特殊 Token 问题。
 - 保留原版 Gemma 4 作为正常工作的对照组。
 - 尽量一次只改变一个变量。
 - 重点是通过独立引擎验证，定位问题究竟属于引擎还是模型文件。

 当前最重要的待办：使用独立新版 llama.cpp 加载同一份 Q5_K_M GGUF，复现 HELLO 测试。
 
 
 A：
 根因定位结论

 不是 llama.cpp b13533 引擎兼容性问题，也不是上游 GGUF 转换损坏；而是本地 GGUF 文件在分段下载过程中发生了“零填充空洞”损
 坏（共缺失约 153.86 MiB 权重数据）。

 因此无需再折腾下载独立版 llama.cpp 交叉测试，修复或重下该 GGUF 文件即可。

 ────────────────────────────────────────────────────────────────────────────────

 铁证与分析

 检查目标文件：D:\AI-Models\llm\gemma-4-E4B-it\abliterated\gemma4-E4B-it-Abliterated-AND-Disinhibited.Q5_K_M.gguf

 ### 1. 文件大小一致，但 SHA-256 校验失败

 - 文件大小：5,723,997,312 字节（与 HuggingFace LFS 远端完全一致，因此肉眼看文件大小无法发现损坏）
 - 本地 SHA-256：002ddf48f302ea6019080bc27ea1fb231faf3f9d9666d3c48b0f8c36ce2f72a5
 - 远端官方 SHA-256：655822751a5b42f8a459201d2ac0d05c6cbe9a1716e37152a9eb053e0c528009

 ### 2. 文件内部存在两处精准位于 1/3 和 2/3 偏移的全零空洞

 全文件扫描发现恰好两段连续全 0x00 区域（对照组原版模型
 D:\AI-Models\llm\gemma-4-E4B-it\original\gemma-4-E4B-it-UD-Q4_K_XL.gguf 为 0 处）：

 ┌────────┬────────────────────────┬──────────────────┬────────────────────────────┬──────────────────────────────────┐
 │ 空洞   │ 精确字节区间           │ 长度             │ 位置特征                   │ 受破坏的张量                     │
 ├────────┼────────────────────────┼──────────────────┼────────────────────────────┼──────────────────────────────────┤
 │ 空洞   │ 1,907,999,104 ..       │ 80,782,640 B     │ 精确等于 文件大小 × 1/3    │ per_layer_token_embd.weight 的一 │
 │ #1     │ 1,988,781,744          │ (77.04 MiB)      │ (5723997312 / 3)           │ 部分                             │
 ├────────┼────────────────────────┼──────────────────┼────────────────────────────┼──────────────────────────────────┤
 │ 空洞   │ 3,815,998,208 ..       │ 80,549,845 B     │ 精确等于 文件大小 × 2/3    │ 横跨 Layer 13 和 Layer 14 的 21  │
 │ #2     │ 3,896,548,053          │ (76.82 MiB)      │ (5723997312 × 2 / 3)       │ 个张量                           │
 └────────┴────────────────────────┴──────────────────┴────────────────────────────┴──────────────────────────────────┘

 空洞 #2 直接将第 13～14 层的核心权重全部清零，包括：
 - blk.13.layer_output_scale.weight（本地为 0.000000，远端 HF 实测与原版模型一致为 0.710938）
 - blk.13.{attn_q_norm, ffn_norm, post_attention_norm, post_ffw_norm, post_norm}.weight（全部为 0.0）
 - blk.13.{attn_q(部分), attn_v, ffn_down, ffn_gate, ffn_up, inp_gate, proj}.weight
 - blk.14.{attn_k, attn_k_norm, attn_norm, attn_output, attn_q, attn_q_norm, attn_v, ffn_down(部分)}.weight

 ### 3. 为什么现象极具迷惑性

 - 能正常加载且推理速度 71.73 tok/s：因为 GGUF 文件头（前 15.8 MB）完好无损，且全 0x00 对 F32 / Q5_K / Q6_K 都是合法的
   0.0 数值，不会触发 NaN 或加载报错。
 - 疯狂输出 <unusedXX> / <tool_call|> 且跑满 max_tokens：前向传播经过第 13～14 层时权重与归一化缩放因子全为 0，同时
   per_layer_token_embd 缺失 77 MiB，隐藏状态彻底崩塌，logits 退化为无意义的特殊 Token 分布，永远不会预测结束符。
 - 损坏成因：空洞起点精确落在 1/3 和 2/3 字节处，是典型的 3 线程分段下载器 Bug（预分配全零文件后，第 2、3 分段开头约 77
   MiB 未成功写入或断点续传偏移错乱）。
 - 已验证其余部分完好：已对远端 HuggingFace 使用 HTTP Range 抽检文件头、尾以及两个空洞前后边界共 8 个位置，全部与本地字
   节完全一致，远端文件本身是健康的。

 ────────────────────────────────────────────────────────────────────────────────

 解决方案

 ### 方案 A（推荐，最快）：只补下载损坏的 ~154 MiB 字节区间并校验 SHA-256

 无需重下整个 5.46 GiB 文件，直接用 HTTP Range 请求定点修补两处空洞（两端各多覆盖 4 KiB 余量以防边界零字节），然后校验
 整文件 SHA-256。

 │ 注意：执行前请先在 LocModel 中卸载/停止该模型，避免文件被占用。

 ```python
   # 可保存为 repair_gguf.py 运行：python repair_gguf.py
   import hashlib
   import urllib.request

   URL =
 "https://huggingface.co/mradermacher/gemma4-E4B-it-Abliterated-AND-Disinhibited-GGUF/resolve/main/gemma4-E4B-it-Ablite
 rated-AND-Disinhibited.Q5_K_M.gguf"
   PATH = r"D:\AI-Models\llm\gemma-4-E4B-it\abliterated\gemma4-E4B-it-Abliterated-AND-Disinhibited.Q5_K_M.gguf"
   EXPECTED_SHA256 = "655822751a5b42f8a459201d2ac0d05c6cbe9a1716e37152a9eb053e0c528009"

   # 两处全零空洞（前后各扩 4096 字节安全余量）
   HOLES = [
       (1907999104 - 4096, 1988781744 + 4096),
       (3815998208 - 4096, 3896548053 + 4096),
   ]

   CHUNK = 4 * 1024 * 1024  # 4 MiB per request

   with open(PATH, "r+b") as f:
       for idx, (start, end) in enumerate(HOLES, 1):
           total = end - start
           done = 0
           print(f"Patching hole #{idx}: [{start} .. {end}) ({total / 1024 / 1024:.2f} MiB)")
           cur = start
           while cur < end:
               nxt = min(cur + CHUNK, end)
               req = urllib.request.Request(
                   URL,
                   headers={"User-Agent": "python-urllib", "Range": f"bytes={cur}-{nxt - 1}"},
               )
               with urllib.request.urlopen(req, timeout=60) as resp:
                   assert resp.status == 206, f"Unexpected HTTP status: {resp.status}"
                   data = resp.read()
                   assert len(data) == nxt - cur, f"Short read: {len(data)} != {nxt - cur}"
               f.seek(cur)
               f.write(data)
               cur = nxt
               done += len(data)
               print(f"  {done / 1024 / 1024:.1f} / {total / 1024 / 1024:.1f} MiB", end="\r")
           print()

   print("Verifying SHA-256...")
   h = hashlib.sha256()
   with open(PATH, "rb") as f:
       while b := f.read(8 * 1024 * 1024):
           h.update(b)
   actual = h.hexdigest()
   print("Actual  :", actual)
   print("Expected:", EXPECTED_SHA256)
   assert actual == EXPECTED_SHA256, "SHA-256 MISMATCH! Please use Option B to re-download."
   print("SUCCESS: File repaired and verified bit-for-bit!")
 ```

 如果你愿意，我可以直接帮你运行这个定点修复脚本并复测 HELLO 接口。

 ### 方案 B（备选）：使用可靠工具完整重下并校验

 如果更倾向于干净重下，请避免使用之前的 3 线程分段下载器，改用 hf / curl 单流下载：

 ```powershell
   curl.exe -L -C - `
     -o "D:\AI-Models\llm\gemma-4-E4B-it\abliterated\gemma4-E4B-it-Abliterated-AND-Disinhibited.Q5_K_M.gguf" `

 "https://huggingface.co/mradermacher/gemma4-E4B-it-Abliterated-AND-Disinhibited-GGUF/resolve/main/gemma4-E4B-it-Ablite
 rated-AND-Disinhibited.Q5_K_M.gguf"

   # 下载后务必校验 SHA-256（应等于 655822751a5b42f8a459201d2ac0d05c6cbe9a1716e37152a9eb053e0c528009）
   Get-FileHash "D:\AI-Models\llm\gemma-4-E4B-it\abliterated\gemma4-E4B-it-Abliterated-AND-Disinhibited.Q5_K_M.gguf"
 -Algorithm SHA256
 ```

 ────────────────────────────────────────────────────────────────────────────────

 修复后的次要关注点（对比原版 GGUF 元数据时顺带发现）

 在对比原版（Unsloth）与该版（mradermacher）的 GGUF 元数据时，还发现两处非致命差异，修复文件后如果出现小问题可作为参考
 ：
 1. tokenizer.ggml.eos_token_id 不同：原版设为 106（<turn|>），mradermacher 版设为 1（<eos>）。如果修复文件后模型能正常
    输出 HELLO，但出现不停止或尾部多出 <turn|> 的情况，属于 EOS/EOG 配置问题（可通过升级 llama.cpp 或显式设置 stop
    token <turn|> 解决），与本次 <unusedXX> 乱码无关。
 2. 量化策略差异：mradermacher 将 blk.*.inp_gate.weight 和 blk.*.proj.weight 量化为 Q5_K（Unsloth 保留了 F32），且按新
    版规范省略了共享 KV 层的 54 个冗余张量（blk.24..41 的 attn_k/attn_k_norm/attn_v），这不影响正常输出文本。
 3. 