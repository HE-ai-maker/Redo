# Flask GenAI & Web3 应用

这是一个结合了Google生成式AI (Gemini) 和 Web3智能合约的Flask Web应用。

## 功能特性

1. **用户登录系统** - 简单的名字输入登录
2. **生成式AI对话** - 使用Google Gemini API进行智能对话
3. **Web3智能合约** - 连接MetaMask与以太坊智能合约交互

## 项目结构

```
flask_genai_web3/
├── app.py                  # Flask主应用
├── requirements.txt        # Python依赖
├── .env                    # 环境变量配置
├── .gitignore             # Git忽略文件
├── README.md              # 项目说明
└── templates/             # HTML模板文件夹
    ├── index.html         # 登录页面
    ├── main.html          # 主页面
    ├── genAI.html         # AI回复页面
    └── dapp.html          # 去中心化应用页面
```

## 安装步骤

### 1. 克隆或下载项目

```bash
cd flask_genai_web3
```

### 2. 创建虚拟环境（推荐）

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. 安装依赖

```bash
pip install -r requirements.txt
```

### 4. 配置API密钥

编辑 `.env` 文件，添加你的Google API密钥：

```
GOOGLE_API_KEY=你的实际API密钥
```

#### 如何获取Google API密钥：

1. 访问 [Google AI Studio](https://makersuite.google.com/app/apikey)
2. 创建或选择一个项目
3. 点击 "Create API Key"
4. 复制密钥并粘贴到 `.env` 文件中

### 5. 运行应用

```bash
# 开发模式
python app.py

# 生产模式（使用gunicorn）
gunicorn app:app
```

应用将在 `http://localhost:5000` 运行

## 使用说明

### 1. 登录页面
- 访问 `http://localhost:5000`
- 输入你的名字
- 点击"进入"

### 2. 主页面
- 选择"生成式AI"进行AI对话
- 选择"去中心化应用"访问Web3功能

### 3. AI对话
- 输入问题
- 获得Gemini AI的回答

### 4. Web3智能合约
- 需要安装 [MetaMask](https://metamask.io/) 浏览器插件
- 连接MetaMask钱包
- 存储和查看智能合约中的数据

## Web3配置说明

当前智能合约地址：`0xcE4e4f2fbE1E77d6Fec3f99795Dd9A3e8e725Fc6`

### 修改智能合约

如果你需要使用自己的智能合约：

1. 打开 `templates/dapp.html`
2. 修改以下内容：

```javascript
const contractAddress = '你的合约地址';  
const abi = [
    // 你的合约ABI
];
```

## 依赖说明

- **Flask**: Web框架
- **google-generativeai**: Google Gemini API客户端
- **gunicorn**: WSGI HTTP服务器（生产环境）
- **python-dotenv**: 环境变量管理

## 安全注意事项

⚠️ **重要：**
- 不要将 `.env` 文件提交到Git仓库
- 不要在代码中硬编码API密钥
- 使用 `.gitignore` 忽略敏感文件
- 在生产环境中使用环境变量

## 常见问题

### Q: API密钥无效
A: 确保你的Google API密钥正确，并且已启用Gemini API

### Q: MetaMask连接失败
A: 确保已安装MetaMask插件，并且已解锁钱包

### Q: 智能合约调用失败
A: 检查合约地址和ABI是否正确，以及网络是否正确

## 开发者信息

- 框架: Flask 3.x
- Python版本: 3.8+
- AI模型: Google Gemini Pro
- 区块链: 以太坊

## 许可证

MIT License

## 联系方式

如有问题，请提交Issue或Pull Request。
