# API 文档模板

## 目录
1. [项目概述](#项目概述)
2. [快速开始](#快速开始)
3. [认证](#认证)
4. [API 端点](#api-端点)
5. [数据模型](#数据模型)
6. [错误处理](#错误处理)
7. [代码示例](#代码示例)
8. [SDK 和客户端库](#sdk-和客户端库)
9. [最佳实践](#最佳实践)
10. [常见问题](#常见问题)

## 项目概述

### 项目描述
[在此描述您的项目的主要功能和目的]

### 主要特性
- 特性 1
- 特性 2
- 特性 3

### 技术栈
- 后端: [技术栈]
- 前端: [技术栈]
- 数据库: [数据库类型]

## 快速开始

### 安装
```bash
# 克隆仓库
git clone [repository-url]
cd [project-name]

# 安装依赖
npm install  # 或 pip install -r requirements.txt
```

### 基本配置
```bash
# 设置环境变量
export API_KEY=your_api_key
export BASE_URL=https://api.example.com
```

### 第一个请求
```bash
curl -X GET "https://api.example.com/v1/health" \
  -H "Authorization: Bearer your_api_key"
```

## 认证

### API 密钥认证
所有API请求都需要在请求头中包含API密钥：

```http
Authorization: Bearer your_api_key
```

### 获取API密钥
1. 登录到您的账户
2. 导航到设置页面
3. 生成新的API密钥

## API 端点

### 基础URL
```
https://api.example.com/v1
```

### 端点列表

#### 健康检查
```http
GET /health
```

**描述**: 检查API服务状态

**响应**:
```json
{
  "status": "ok",
  "timestamp": "2024-01-01T00:00:00Z"
}
```

#### 用户管理

##### 获取用户列表
```http
GET /users
```

**描述**: 获取所有用户列表

**查询参数**:
- `page` (integer, optional): 页码，默认为1
- `limit` (integer, optional): 每页数量，默认为20
- `search` (string, optional): 搜索关键词

**响应**:
```json
{
  "data": [
    {
      "id": 1,
      "name": "John Doe",
      "email": "john@example.com",
      "created_at": "2024-01-01T00:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "pages": 5
  }
}
```

##### 创建用户
```http
POST /users
```

**描述**: 创建新用户

**请求体**:
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "securepassword"
}
```

**响应**:
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john@example.com",
  "created_at": "2024-01-01T00:00:00Z"
}
```

##### 获取单个用户
```http
GET /users/{id}
```

**描述**: 根据ID获取用户信息

**路径参数**:
- `id` (integer, required): 用户ID

**响应**:
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john@example.com",
  "created_at": "2024-01-01T00:00:00Z"
}
```

## 数据模型

### 用户模型
```json
{
  "id": "integer",
  "name": "string",
  "email": "string",
  "password": "string (hashed)",
  "created_at": "datetime",
  "updated_at": "datetime"
}
```

### 错误模型
```json
{
  "error": {
    "code": "string",
    "message": "string",
    "details": "object (optional)"
  }
}
```

## 错误处理

### HTTP 状态码
- `200` - 成功
- `201` - 创建成功
- `400` - 请求错误
- `401` - 未授权
- `403` - 禁止访问
- `404` - 资源未找到
- `500` - 服务器错误

### 错误响应格式
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "请求数据验证失败",
    "details": {
      "field": "email",
      "reason": "邮箱格式不正确"
    }
  }
}
```

## 代码示例

### JavaScript/Node.js
```javascript
const axios = require('axios');

const api = axios.create({
  baseURL: 'https://api.example.com/v1',
  headers: {
    'Authorization': 'Bearer your_api_key',
    'Content-Type': 'application/json'
  }
});

// 获取用户列表
async function getUsers(page = 1, limit = 20) {
  try {
    const response = await api.get('/users', {
      params: { page, limit }
    });
    return response.data;
  } catch (error) {
    console.error('获取用户列表失败:', error.response.data);
    throw error;
  }
}

// 创建用户
async function createUser(userData) {
  try {
    const response = await api.post('/users', userData);
    return response.data;
  } catch (error) {
    console.error('创建用户失败:', error.response.data);
    throw error;
  }
}
```

### Python
```python
import requests
import json

class APIClient:
    def __init__(self, api_key, base_url='https://api.example.com/v1'):
        self.api_key = api_key
        self.base_url = base_url
        self.headers = {
            'Authorization': f'Bearer {api_key}',
            'Content-Type': 'application/json'
        }
    
    def get_users(self, page=1, limit=20):
        """获取用户列表"""
        response = requests.get(
            f'{self.base_url}/users',
            headers=self.headers,
            params={'page': page, 'limit': limit}
        )
        response.raise_for_status()
        return response.json()
    
    def create_user(self, user_data):
        """创建用户"""
        response = requests.post(
            f'{self.base_url}/users',
            headers=self.headers,
            json=user_data
        )
        response.raise_for_status()
        return response.json()

# 使用示例
client = APIClient('your_api_key')
users = client.get_users()
new_user = client.create_user({
    'name': 'John Doe',
    'email': 'john@example.com',
    'password': 'securepassword'
})
```

### cURL
```bash
# 获取用户列表
curl -X GET "https://api.example.com/v1/users" \
  -H "Authorization: Bearer your_api_key" \
  -H "Content-Type: application/json"

# 创建用户
curl -X POST "https://api.example.com/v1/users" \
  -H "Authorization: Bearer your_api_key" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "securepassword"
  }'
```

## SDK 和客户端库

### 官方SDK
- [JavaScript SDK](https://github.com/example/js-sdk)
- [Python SDK](https://github.com/example/python-sdk)
- [Go SDK](https://github.com/example/go-sdk)

### 安装SDK
```bash
# JavaScript
npm install @example/api-sdk

# Python
pip install example-api-sdk

# Go
go get github.com/example/go-sdk
```

## 最佳实践

### 请求频率限制
- 每个API密钥每分钟最多1000次请求
- 超过限制将返回429状态码
- 建议实现指数退避重试机制

### 缓存策略
- GET请求支持ETag缓存
- 设置适当的Cache-Control头
- 使用条件请求减少带宽使用

### 安全建议
- 始终使用HTTPS
- 定期轮换API密钥
- 不要在客户端代码中暴露API密钥
- 验证所有输入数据

## 常见问题

### Q: 如何获取API密钥？
A: 登录您的账户，在设置页面可以生成新的API密钥。

### Q: 请求频率限制是多少？
A: 每个API密钥每分钟最多1000次请求。

### Q: 支持哪些数据格式？
A: 目前只支持JSON格式。

### Q: 如何处理错误？
A: 检查HTTP状态码和响应体中的错误信息，根据错误代码采取相应措施。

---

## 更新日志

### v1.2.0 (2024-01-15)
- 新增用户搜索功能
- 优化分页性能
- 修复已知问题

### v1.1.0 (2024-01-01)
- 初始版本发布
- 基础用户管理功能

---

## 支持

如果您在使用过程中遇到问题，请通过以下方式联系我们：

- 邮箱: support@example.com
- 文档: https://docs.example.com
- GitHub Issues: https://github.com/example/api/issues