# 项目使用方法
## 1. 安装依赖
1. 安装 `uv`(官方说明)[https://uv.doczh.com/getting-started/installation/]: 
  1. 使用pip: `pip install uv`
  2. windows: `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`
  3. macOS 和 Linux: `curl -LsSf https://astral.sh/uv/install.sh | sh`
2. 安装项目依赖: `uv sync`(这会自动创建虚拟环境, 安装所需依赖)

## 2. 配置文件
1. 编辑项目根目录下名为 `config.yaml` 的文件，填入你的机器人信息：
  ```yaml
  appId: "your_app_id"
  clientSecret: "your_client_secret"
  ```
2. 编辑 `plugin/GlmAi_d/config.yaml`, 填入你的密钥
3. 编辑 `plugin/Weather_d/config.yaml`, 填入你的密钥

## 3. 运行项目
1. 执行 `uv run uvicorn main:server.app --host=0.0.0.0 --port=8000 --workers 1`
2. 也可使用 `bash run.sh` 简化操作
