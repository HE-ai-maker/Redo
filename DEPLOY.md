# 部署指南

## 本地开发环境部署

### Windows系统

1. **安装Python**
   - 下载并安装 Python 3.8 或更高版本
   - 确保勾选 "Add Python to PATH"

2. **打开命令提示符**
   ```cmd
   cd flask_genai_web3
   ```

3. **创建虚拟环境**
   ```cmd
   python -m venv venv
   venv\Scripts\activate
   ```

4. **安装依赖**
   ```cmd
   pip install -r requirements.txt
   ```

5. **配置API密钥**
   - 编辑 `.env` 文件
   - 添加你的Google API密钥

6. **运行应用**
   ```cmd
   python app.py
   # 或直接双击 run.bat
   ```

### macOS/Linux系统

1. **安装Python**
   ```bash
   # macOS (使用Homebrew)
   brew install python3
   
   # Ubuntu/Debian
   sudo apt-get update
   sudo apt-get install python3 python3-pip python3-venv
   ```

2. **打开终端**
   ```bash
   cd flask_genai_web3
   ```

3. **创建虚拟环境**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

4. **安装依赖**
   ```bash
   pip install -r requirements.txt
   ```

5. **配置API密钥**
   - 编辑 `.env` 文件
   - 添加你的Google API密钥

6. **运行应用**
   ```bash
   python3 app.py
   # 或运行脚本
   ./run.sh
   ```

## 云服务器部署

### 使用Gunicorn (推荐)

1. **安装依赖**
   ```bash
   pip install -r requirements.txt
   ```

2. **配置环境变量**
   ```bash
   export GOOGLE_API_KEY="你的API密钥"
   ```

3. **运行Gunicorn**
   ```bash
   gunicorn -w 4 -b 0.0.0.0:5000 app:app
   ```

### 使用Nginx反向代理

1. **安装Nginx**
   ```bash
   sudo apt-get install nginx
   ```

2. **配置Nginx**
   创建配置文件 `/etc/nginx/sites-available/flask_app`：
   ```nginx
   server {
       listen 80;
       server_name your-domain.com;

       location / {
           proxy_pass http://127.0.0.1:5000;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
       }
   }
   ```

3. **启用配置**
   ```bash
   sudo ln -s /etc/nginx/sites-available/flask_app /etc/nginx/sites-enabled/
   sudo nginx -t
   sudo systemctl restart nginx
   ```

### 使用Systemd服务（保持运行）

1. **创建服务文件** `/etc/systemd/system/flask_app.service`：
   ```ini
   [Unit]
   Description=Flask GenAI Web3 App
   After=network.target

   [Service]
   User=www-data
   WorkingDirectory=/path/to/flask_genai_web3
   Environment="GOOGLE_API_KEY=你的API密钥"
   ExecStart=/path/to/venv/bin/gunicorn -w 4 -b 127.0.0.1:5000 app:app

   [Install]
   WantedBy=multi-user.target
   ```

2. **启动服务**
   ```bash
   sudo systemctl start flask_app
   sudo systemctl enable flask_app
   sudo systemctl status flask_app
   ```

## Docker部署

1. **创建Dockerfile**
   ```dockerfile
   FROM python:3.11-slim

   WORKDIR /app

   COPY requirements.txt .
   RUN pip install --no-cache-dir -r requirements.txt

   COPY . .

   EXPOSE 5000

   CMD ["gunicorn", "-w", "4", "-b", "0.0.0.0:5000", "app:app"]
   ```

2. **构建镜像**
   ```bash
   docker build -t flask-genai-web3 .
   ```

3. **运行容器**
   ```bash
   docker run -d -p 5000:5000 -e GOOGLE_API_KEY="你的API密钥" flask-genai-web3
   ```

## 常见云平台部署

### Heroku

1. **创建Procfile**
   ```
   web: gunicorn app:app
   ```

2. **部署**
   ```bash
   heroku login
   heroku create your-app-name
   heroku config:set GOOGLE_API_KEY="你的API密钥"
   git push heroku main
   ```

### AWS EC2

1. SSH连接到EC2实例
2. 按照Linux部署步骤操作
3. 配置安全组开放5000端口（或80端口）

### Google Cloud Platform

1. 使用Cloud Run部署
2. 创建Dockerfile
3. 使用gcloud命令部署

## 环境变量配置

在生产环境中，使用以下方式配置环境变量：

```bash
# Linux/Mac
export GOOGLE_API_KEY="你的API密钥"

# Windows
set GOOGLE_API_KEY=你的API密钥

# 或在.env文件中配置（不推荐用于生产）
```

## 安全检查清单

- [ ] 已配置API密钥
- [ ] .env文件已添加到.gitignore
- [ ] 在生产环境中设置环境变量
- [ ] 已关闭Flask的debug模式
- [ ] 已配置防火墙规则
- [ ] 已使用HTTPS（推荐）
- [ ] 已设置合适的CORS策略

## 性能优化

1. **使用Gunicorn多进程**
   ```bash
   gunicorn -w 4 app:app  # 4个工作进程
   ```

2. **启用缓存**
   - 考虑使用Redis缓存AI响应
   - 缓存静态资源

3. **使用CDN**
   - 将Web3.js等库托管到CDN

## 监控和日志

1. **日志配置**
   ```python
   import logging
   logging.basicConfig(level=logging.INFO)
   ```

2. **监控工具**
   - 使用Prometheus + Grafana
   - 或使用云平台自带监控

## 故障排查

### 应用无法启动
- 检查Python版本
- 检查依赖是否安装完整
- 检查端口是否被占用

### API调用失败
- 验证API密钥是否正确
- 检查网络连接
- 查看错误日志

### Web3连接问题
- 确保MetaMask已安装
- 检查智能合约地址
- 验证网络配置
