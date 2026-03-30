# Copy Audio - 音色复刻与语音合成

基于阿里云百炼平台的CosyVoice模型实现的音色复刻与语音合成工具。

## 功能特点

- 音色复刻：通过上传音频文件复刻特定声音
- 语音合成：使用复刻的音色合成语音
- 命令行参数：支持传入文本进行合成
- 自动命名：音频文件以"录音_日期时间"格式保存

## 环境准备

### 1. 安装依赖

```bash
pip install python-dotenv dashscope
```

### 2. 配置环境变量

创建 `.env` 文件并配置API Key：

```env
DASHSCOPE_API_KEY=your_api_key_here
```

获取API Key：https://help.aliyun.com/zh/model-studio/get-api-key

## 使用方法

### 基本用法

```bash
python main.py "要合成的文本内容"
```

### 示例

```bash
python main.py "恭喜，已成功复刻并合成了属于自己的声音！"
```

## 工作流程

1. **音色复刻**：上传音频文件进行音色复刻
2. **状态轮询**：等待音色部署完成（约1-2分钟）
3. **语音合成**：使用复刻的音色合成语音
4. **保存音频**：自动生成音频文件

## 输出文件

合成的音频文件保存为：`录音_YYYYMMDD_HHMMSS.mp3`

## 注意事项

- 音频URL需要是公网可访问的链接
- 支持的音频格式：MP3、WAV、M4A等
- API Key需要有相应的权限
- 音色复刻需要一定时间，请耐心等待

## 依赖

- dashscope: 阿里云百炼SDK
- python-dotenv: 环境变量管理

## 许可证

MIT License
