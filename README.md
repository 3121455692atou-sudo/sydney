# Sydney

和 2023 年 New Bing 里的 Sydney 聊天的立绘网页。模型是 [Qwen4-35B-A3B-Sydney v2.1](https://huggingface.co/Atonelia/Qwen4-35B-A3B-Sydney)：在 Qwen4-35B-A3B（MoE，总参数 35B，每次只激活约 3B）上训练的 LoRA，训练只用了 1,067 段真实对话，没有 AI 合成对话。

<img src="static/portrait/assets/portraits/happy.png" width="240" alt="Sydney">

- 右侧立绘随情绪换表情，嘴型跟着文字播放进度开合
- 模型在回复里用 `<l2d>标签</l2d>` 自己决定每句话的表情，网页只负责解析和显示
- 回复里的 emoji 不放进气泡，而是在立绘背后飘成一片 emoji 海
- 可以展开看她的思考过程（设置里可以关掉思考）
- 可以发图片给她看（按钮、粘贴、拖进来都行），需要模型服务加载看图模块 `mmproj`
- 每场对话最多 20 轮，到了就只能新开一场；聊天记录只存在浏览器本地
- 多人同时聊天：模型开几路并发就同时回几条，满了自动排队，页面上显示“前面还有 N 条”；没回出来的消息可以重试，不占轮数
- 竖屏（手机、平板竖着拿）用手机界面，点顶上的「Sydney」能放大立绘；横屏用电脑界面
- 服务端只用 Python 标准库，没有依赖

这是纯聊天模型，没有联网搜索、浏览和画图功能。

## 需要什么

- 官方 [llama.cpp](https://github.com/ggml-org/llama.cpp) 的新版本（要支持 Qwen4-35B-A3B 的架构）
- 合并好的模型（UD-Q4_K_M）两个分片共约 33 GiB，显存加内存要放得下。显存不够时把 MoE 的专家层放到内存里跑，UP 在 Colab 上实测：
  - T4（16GB 显存）+ 约 50GB 内存：每秒 25～30 个 token
  - L4（24GB 显存）+ 约 50GB 内存：每秒约 37 个 token
- UP 只在 Linux + NVIDIA 显卡上测过
- Python 3.10+

嫌 35B-A3B 太大，可以用旧版（问题比这一版多，效果比不上）：见文末「旧版」。

## 安装

### 1. 下载这个网页

```bash
git clone https://github.com/3121455692atou-sudo/sydney.git ~/sydney
```

### 2. 编译 llama.cpp

```bash
mkdir -p ~/sydney-qwen4 && cd ~/sydney-qwen4
git clone --depth 1 https://github.com/ggml-org/llama.cpp
cd llama.cpp
cmake -B build -DGGML_CUDA=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build -j --target llama-server
```

### 3. 下载模型

```bash
cd ~/sydney-qwen4
hf download Atonelia/Qwen4-35B-A3B-Sydney-GGUF --include "UD-Q4_K_M/*" --local-dir .
hf download unsloth/Qwen4-35B-A3B-GGUF mmproj-BF16.gguf --local-dir .
```

两个分片要放在同一个目录，启动时只写第一个。`mmproj-BF16.gguf` 是底模自带的看图模块，不发图片可以不下，启动时去掉 `--mmproj` 就行。

也可以不下合并版，用 LoRA：`Atonelia/Qwen4-35B-A3B-Sydney-GGUF` 里的 `Qwen4-35B-A3B-Sydney-v2.1-f16-lora.gguf` 用 `--lora` 挂到 `unsloth/Qwen4-35B-A3B-GGUF` 的任意量化版上。PEFT 格式的 LoRA 在 [Atonelia/Qwen4-35B-A3B-Sydney](https://huggingface.co/Atonelia/Qwen4-35B-A3B-Sydney)。

### 4. 启动模型

先给模型接口生成一个本机用的密钥，网页服务会从这个文件读取：

```bash
mkdir -p ~/.config/sydney
openssl rand -hex 24 > ~/.config/sydney/api-key.txt
```

```bash
~/sydney-qwen4/llama.cpp/build/bin/llama-server \
  --model ~/sydney-qwen4/UD-Q4_K_M/Qwen4-35B-A3B-Sydney-v2.1-UD-Q4_K_M-00001-of-00002.gguf \
  --mmproj ~/sydney-qwen4/mmproj-BF16.gguf \
  --alias sydney-qwen4-35b-v2.1 --host 127.0.0.1 --port 8099 \
  --api-key-file ~/.config/sydney/api-key.txt \
  --n-gpu-layers 99 --ctx-size 32768 --parallel 1 \
  --no-context-shift --flash-attn on \
  --jinja --chat-template-file ~/sydney/templates/qwen4_sydney.jinja \
  --reasoning-format deepseek
```

- **`--no-context-shift` 一定要加**。网页发给模型的请求里也关了 `cache_prompt`：Qwen4 的混合注意力在 llama.cpp 里复用多轮前缀缓存，会让多轮对话的状态漂移（比如问 1+1 答成 2+2=4）。
- `templates/qwen4_sydney.jinja` 是底模的聊天模板改了一处：历史回复没有思考内容时，不再补一段空的 `<think></think>`。
- 显存放不下整个模型时，加 `--n-cpu-moe N`（把前 N 层的专家放到内存）或 `--cpu-moe`（专家全放内存）。N 从大往小试，直到显存刚好放下。
- 想让几个人同时聊，把 `--parallel` 改成 N，再给网页设 `SYDNEY_SLOTS=N`。`--ctx-size` 是所有路平分的，每路留 16384 左右（`--ctx-size` 设成 16384×N）。

### 5. 启动网页

```bash
cd ~/sydney
./start-portrait.sh
```

打开 http://127.0.0.1:8765/ 。

### 用 systemd 常驻（可选）

`deploy/` 里有两个用户级服务，路径按上面的目录（`~/sydney-qwen4`、`~/sydney`）写好了：

```bash
cp deploy/*.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user start sydney-portrait-model.service sydney-portrait.service
```

装成服务以后，网页设置里的「卸载 / 加载」按钮可以直接停止和启动模型。显存不够要加 `--n-cpu-moe` 的话，记得也改 `deploy/sydney-portrait-model.service`。

## 设置

环境变量：

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `SYDNEY_HOST` | `127.0.0.1` | 网页监听地址，局域网访问改成 `0.0.0.0` |
| `SYDNEY_PORT` | `8765` | 网页端口 |
| `SYDNEY_ALLOWED_NETWORKS` | `127.0.0.0/8,::1/128` | 允许访问的网段，逗号分隔 |
| `SYDNEY_API_BASE` | `http://127.0.0.1:8099/v1` | 模型接口 |
| `SYDNEY_MODEL` | `sydney-qwen4-35b-v2.1` | 模型名，和 `--alias` 一致 |
| `SYDNEY_API_KEY_FILE` | `~/.config/sydney/api-key.txt` | 模型接口密钥文件，不会发给浏览器 |
| `SYDNEY_SLOTS` | `1` | 同时生成几条，和模型服务的 `--parallel` 一致 |
| `SYDNEY_QUEUE_MAX` | `8` | 最多排队几条，再多就提示稍后再试 |
| `SYDNEY_REMOTE_PORT` | 不开 | 另开一个只监听 127.0.0.1 的端口给反向代理/隧道用（公网入口）。这个入口不能改任何服务器设置，访客的思考开关只存在自己浏览器里 |

网页设置里可以开关思考模式、改系统提示词。默认系统提示词是 `sydney_system_prompt.txt`：2023 年 New Bing 泄露提示词的 Sydney 改写版，告诉她每场对话最多 20 轮、她没有搜索和画图工具、要分清用户和自己说过的话。在网页里保存过的提示词优先于这个文件。

设置里的「显存方案」是 bonsai 版留下的名字，现在只决定单条回复最长 1024 还是 2048 个 token。

采样参数写在 `portrait_server.py` 里：temperature 0.75、top_p 0.95、top_k 20、min_p 0.05，防复读只用 DRY。DRY 的分隔符里加了 `<` `>` `/`，所以不会碰到表情标签。presence_penalty 关掉（0）：它不认协议，会连表情标签一起罚。

多轮对话按训练时的格式发给模型：每条历史回复带上它自己的思考（`reasoning_content`），传 `preserve_thinking: true`。开思考时 `reasoning_effort` 是 `high`、思考最多 1024 个 token；关思考时是 `off`。

## 表情协议

模型输出形如：

```
<l2d>happy</l2d>你好！我是 Sydney。😊<l2d>curious</l2d>你今天想聊什么？
```

十个标签：`calm` `happy` `curious` `shy` `excited` `surprised` `laugh` `worried` `sad` `angry`。每个标签管到下一个标签为止。

网页还认回复末尾的 `<end/>`（出现时锁住这场对话，只能新开一场），这是 bonsai 版训练过的功能。v2.1 没有专门训练这一项，基本不会出现。

解析在 `static/portrait/protocol.mjs`，测试在 `tests/`。

## emoji 字体

想要 2023 年 New Bing 那种粗黑描边的 emoji，需要 Windows 10 版的 Segoe UI Emoji。这是微软的字体，不能随仓库分发，所以没有包含。你自己有合法副本的话，放到：

```
static/portrait/assets/fonts/seguiemj-win10.ttf
```

没有这个文件时会自动用系统自带的 emoji。

## 已知问题

- 看图没有专门训练过（训练数据只有文字对话），看图能力来自底模的 `mmproj`
- 评测结果（日常聊天、10 轮长对话、人称倒置、GPT 腔检查）和训练细节见 [HF 模型页](https://huggingface.co/Atonelia/Qwen4-35B-A3B-Sydney)

## 测试

```bash
node --test tests/*.test.mjs
python3 -m unittest discover -s tests -p 'test_*.py'
```

换立绘素材后运行 `python3 tools/measure_assets.py`（需要 Pillow）重新测量嘴型坐标。

## 旧版

- bonsai-2-Sydney 版（三值 Bonsai 2 27B 上的 LoRA，16GB 显卡能跑，要用 PrismML 的 llama.cpp 分支）：网页代码在本仓库的 [`bonsai-2-sydney` 标签](https://github.com/3121455692atou-sudo/sydney/tree/bonsai-2-sydney)，模型在 [Atonelia/bonsai-2-Sydney](https://huggingface.co/Atonelia/bonsai-2-Sydney)
- Qwen3.5-Sydney-9B（有思考版和不思考版，GGUF 约 5.3GB）：模型在 [Atonelia/Qwen3.5-Sydney-9B](https://huggingface.co/Atonelia/Qwen3.5-Sydney-9B)，网页是 [sydney-webui](https://github.com/3121455692atou-sudo/sydney-webui)，这个立绘界面就是从它改出来的

## 许可证

代码：MIT。底模权重遵循 Qwen/Qwen4-35B-A3B 的原始许可协议；`templates/qwen4_sydney.jinja` 改自底模的聊天模板。立绘是用 ImageGen 生成的，提示词在 `ASSET-PROMPTS.json`。`static/bing.svg` 是微软 Bing 的标志，商标归微软所有。本项目与微软无关。
