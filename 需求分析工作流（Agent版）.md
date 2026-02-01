# 需求分析工作流 - 搭建文档

**工作流名称：** 需求分析自动化工作流（AI Agent 版）
**创建时间：** 2026年  

---

## 一、工作流概述

### 1.1 工作流目的

自动接收客户需求，通过AI分析需求类型、生成需求澄清问题、输出需求文档、评估性价比，并将结果自动插入飞书多维表格，帮助快速筛选和评估项目。

### 1.0 凭证获取快速参考

**本工作流需要以下凭证：**

1. **DeepSeek API Key**（必需）
   - 获取方式：https://platform.deepseek.com/api_keys
   - 详细步骤：见"步骤5：AI需求类型分类"的凭证获取方案
   - 预计时间：5-10分钟
   - 成本：按量计费，提供免费额度

2. **飞书App Token和Table ID**（必需）
   - 获取方式：https://open.feishu.cn/
   - 详细步骤：见"步骤11：插入飞书多维表格"的凭证获取方案
   - 预计时间：15-30分钟
   - 成本：完全免费

**提示：** 建议先完成凭证配置，再进行工作流搭建。

### 1.2 触发方式

**Webhook（POST请求）**

- **路径：** `/webhook/order-analysis`
- **方法：** POST
- **响应模式：** Using Respond to Webhook Node（使用 Respond to Webhook 节点返回响应）

### 1.3 输入数据

通过POST请求接收JSON格式数据：

```json
{
  "requirement": "需求描述（必需）",
  "price": "报价（可选）",
  "deadline": "开发周期（可选）",
  "customer_name": "客户名称（可选）",
  "contact": "联系方式（可选）"
}
```

### 1.4 输出数据

将分析结果插入飞书多维表格，包含：
- 需求ID、接收时间、客户信息
- 需求类型、需求描述
- 各项评分（需求清晰度、技术匹配度、价格合理性等）
- 综合评分、推荐度
- 澄清问题、需求文档、风险评估

---

## 二、工作流结构

**总节点数：** 约14-16个（包含参数校验、错误处理和AI Agent Tool子节点）  
**工作流结构：** 线性流程，带条件分支进行参数校验，AI Agent使用Tool功能自主决策

```
Webhook → Set(预处理) → IF(校验requirement) 
                            ↓ True: Set(错误信息) → Respond to Webhook(返回400错误)
                            ↓ False: 
                            AI Agent(分类) → AI Agent(澄清 + Tools)
                            ├─ Tool 1: 生成纯软件开发文档
                            ├─ Tool 2: 生成工作流搭建文档
                            └─ Tool 3: Feishu Node Tool（n8n-nodes-feishu-lite，需求不清晰）
                            ↓
                            IF(判断can_generate_doc)
                            ├─ False: Set(格式化响应) → Respond to Webhook(返回响应，结束)
                            └─ True: AI Agent(需求对比评估 + Feishu工具)
                                ├─ Feishu Tool 1: 读取历史需求（最近30天且需求状态=未完成）
                                ├─ AI Agent: 评估当前需求 → 对比分析 → 生成对比推荐度排名
                                ├─ Feishu Tool 2: 更新历史需求的对比推荐度
                                └─ Feishu Tool 3: 插入新需求数据
                            → Set(格式化响应) → Respond to Webhook(返回成功响应)
```

**注意：** 
- 步骤6使用节点引用访问原始数据和分类结果，无需额外的Set节点合并
- 步骤6（AI Agent - 需求澄清）是主Agent节点，工具调用在节点内部完成，输出已包含工具结果
- Tool 3使用`n8n-nodes-feishu-lite`社区节点作为工具，直接插入飞书表格，无需AI格式化
- 步骤7（IF - 判断是否生成文档）根据`can_generate_doc`字段决定流程走向，直接使用`$json.output.can_generate_doc`访问步骤6的输出
- 如果Agent调用了"Feishu Node Tool"工具（can_generate_doc = false），数据已直接插入飞书，流程在步骤7.2返回响应并结束
- **如果Agent调用了文档生成工具（can_generate_doc = true），工作流会继续执行步骤8（AI需求对比评估）**
- **步骤8完成数据操作：** 步骤8的AI Agent内部完成所有数据操作（读取、对比、更新、插入）
- **步骤8包含三个Feishu工具：**
  - **工具1（读取）：** 在评估前调用，获取历史需求数据
  - **工具2（更新）：** 在对比分析后调用，更新历史需求的对比推荐度
  - **工具3（插入）：** 在更新历史需求后调用，插入新需求完整数据
- **步骤9负责响应格式化：** 使用Set节点格式化响应数据，然后通过Webhook响应节点返回给客户端

---

## 三、详细节点配置

### 步骤1：接收客户需求

**节点类型：** Webhook  
**节点名称：** Webhook - 接收需求

#### 配置说明

- **HTTP Method：** POST
- **Path：** `order-analysis`
- **Respond：** `Using Respond to Webhook Node`（重要：必须设置为此选项，才能使用 Respond to Webhook 节点返回响应）

#### 配置步骤

1. 在n8n中添加 **Webhook** 节点
2. 设置 HTTP Method 为 **POST**
3. 设置 Path 为 **`order-analysis`**
4. **重要：** 设置 Respond 为 **`Using Respond to Webhook Node`**
   - 这样 Webhook 节点不会自动响应，而是等待工作流中的 Respond to Webhook 节点返回响应
   - 如果不设置此项，Respond to Webhook 节点将无法正常工作

#### 输入数据

HTTP POST请求体，JSON格式：
```json
{
  "requirement": "需求描述",
  "price": "报价",
  "deadline": "开发周期",
  "customer_name": "客户名称",
  "contact": "联系方式"
}
```

#### 输出数据

n8n标准数据格式：
```json
[{
  "json": {
    "body": {...},
    "headers": {...},
    "query": {...}
  }
}]
```

#### 注意事项

- 确保Webhook URL安全，可以添加认证或限制IP访问
- 如果请求格式错误，返回400错误
- 如果工作流执行失败，返回500错误

---

### 步骤2：数据预处理和标准化

**节点类型：** Edit Fields (Set)  
**节点名称：** Set - 数据预处理

#### 配置说明

提取Webhook接收的数据，标准化格式，添加时间戳和唯一ID。

#### 配置步骤

1. 添加 **Set** 节点（或 **Edit Fields** 节点）
2. **重要：** 开启 **"Include Other Input Fields"** 开关（保留所有输入字段）
   - 在 Parameters 标签页中，找到 **"Include Other Input Fields"** 开关
   - 将其设置为 **开启（ON）** 状态
   - 这样会保留所有输入字段，并添加或覆盖在"Fields to Set"中配置的新字段
3. 在 **Fields to Set**（或 **Values to Set**）中添加以下字段：

| 字段名 | 表达式 |
|--------|--------|
| requirement | `={{ $json.body.requirement }}` |
| price | `={{ $json.body.price \|\| '' }}` |
| deadline | `={{ $json.body.deadline \|\| '' }}` |
| customer_name | `={{ $json.body.customer_name \|\| '' }}` |
| contact | `={{ $json.body.contact \|\| '' }}` |
| timestamp | `={{ $now.toMillis() }}` |
| order_id | `=ORDER-{{ $now.toISO().replace(/[:.]/g, '-') }}-{{ Math.floor(Math.random() * 10000) }}` |

**注意：** 
- `order_id` 表达式中的 `{{ $random() }}` 在n8n中不是有效函数，需要使用 `{{ Math.floor(Math.random() * 10000) }}` 生成随机数
- 或者使用更简单的版本：`=ORDER-{{ $now.toISO().replace(/[:.]/g, '-') }}-{{ $now.getTime() }}`

#### 输出数据

```json
{
  "requirement": "...",
  "price": "...",
  "deadline": "...",
  "customer_name": "...",
  "contact": "...",
  "timestamp": 1737627400000,
  "order_id": "ORDER-..."
}
```

#### 注意事项

- 使用表达式处理可选字段，如果字段不存在则设为空字符串
- 所有字段类型默认为 String，这是正常的
- `order_id` 表达式已修正，使用 `Math.floor(Math.random() * 10000)` 替代 `$random()`

---

### 步骤3：参数校验（必需字段requirement）

**节点类型：** IF（条件判断）  
**节点名称：** IF - 校验必需字段

#### 配置说明

校验必需字段 `requirement` 是否存在，如果缺失则返回错误响应。

#### 配置步骤

1. 在 Set 节点后添加 **IF** 节点
2. 配置条件：
   - **Condition Type：** `String`
   - **Value 1：** `={{ $json.requirement }}`
   - **Operation：** `Is Empty`
   - **Value 2：** （留空）

   或者使用表达式模式：
   - **Condition：** `{{ !$json.requirement || $json.requirement.trim() === '' }}`

3. 连接分支：
   - **True 分支**（requirement 为空）：连接步骤4（错误处理）
   - **False 分支**（requirement 存在）：连接步骤5（AI Agent需求分类）

#### 输出数据

- **True 分支：** 数据会传递到错误处理节点
- **False 分支：** 数据会传递到后续处理节点

---

### 步骤4：错误响应处理

**节点类型：** Edit Fields (Set) + Respond to Webhook  
**节点名称：** Set - 错误信息 / Respond to Webhook - 返回错误

#### 配置说明

当必需字段缺失时，设置错误信息并返回400错误响应。

#### 配置步骤

**第一部分：Set 节点（设置错误信息）**

1. 在 IF 节点的 **True 分支**后添加 **Set** 节点
2. 节点名称：`Set - 错误信息`
3. 在 **Values to Set** 中添加以下字段：

| 字段名 | 值 |
|--------|-----|
| error | `true` |
| message | `必需字段 requirement 缺失` |
| code | `400` |

**第二部分：Respond to Webhook 节点（返回错误响应）**

1. 在 Set 节点后添加 **Respond to Webhook** 节点
2. 节点名称：`Respond to Webhook - 返回错误`
3. 配置：
   - **Respond With：** `First Incoming Item`（使用第一个输入项作为响应）
   - 这样会自动返回 Set 节点设置的错误信息

#### 输出数据

返回给客户端的错误响应：
```json
{
  "error": true,
  "message": "必需字段 requirement 缺失",
  "code": 400
}
```

#### 注意事项

- 确保 Webhook 节点的 Respond 设置为 `Using Respond to Webhook Node`
- 错误响应会立即返回，不会继续执行后续节点
- 客户端会收到 HTTP 400 状态码（如果 Respond to Webhook 节点支持设置状态码）

#### 参数校验流程总结

**完整流程：**
```
Set(预处理) → IF(校验requirement)
                ↓ True (requirement为空)
            Set(设置错误信息) → Respond to Webhook(返回400错误)
                ↓ False (requirement存在)
            继续执行后续节点...
```

**关键点：**
1. IF节点使用 `Is Empty` 操作检查 `requirement` 字段
2. True分支：设置错误信息并立即返回，不执行后续处理
3. False分支：继续执行正常的处理流程
4. 确保两个分支都有 Respond to Webhook 节点（错误分支和成功分支）

---

### 步骤5：AI需求类型分类

**节点类型：** AI Agent  
**节点名称：** AI Agent - 需求分类

#### 配置说明

使用AI Agent节点调用DeepSeek API分析需求描述，判断是纯软件开发还是工作流搭建。AI Agent节点会自动处理请求构建和响应解析，配置更简单。

#### 配置步骤

1. 添加 **AI Agent** 节点
2. 节点名称：`AI Agent - 需求分类`

**Parameters 标签页配置：**

3. **Source for Prompt (User Message)：**

   **3.1 下拉选择：**
   - 点击字段左侧的下拉菜单
   - 如果显示"Connected Chat Trigger Node"，点击下拉菜单选择 **"Define below"** 或清空该选项
   - 这样可以在下方输入框中自定义Prompt内容

   **3.2 输入模式：**
   - 点击字段右侧的 **"Expression"** 按钮（切换到表达式模式）
   - **说明：** 
     * **Fixed模式**：输入固定文本，每次执行都使用相同的提示词（不推荐，因为无法动态获取数据）
     * **Expression模式**：使用表达式从上游节点获取动态数据，例如 `{{ $json.requirement }}`

   **3.3 输入框内容：**
   - 在"Define below"输入框中输入表达式：`{{ $json.requirement }}`
   - 这样会自动使用输入数据中的 `requirement` 字段值
   - 表达式会实时预览结果，可以在"Result"区域查看解析后的值

4. **Prompt (User Message)：**
   - 这个字段与上面的"Define below"输入框是同一个
   - 在Expression模式下，输入：`{{ $json.requirement }}`
   - 如果切换到Fixed模式，可以输入固定文本（不推荐，因为无法动态获取数据）

5. **Require Specific Output Format：**
   - 开启此选项（推荐，用于结构化输出）
   - 开启后，会提示："Connect an **output parser** on the canvas to specify the output format you require."

**配置 Structured Output Parser（推荐）：**

6. **添加 Output Parser：**
   - 在AI Agent节点下方（画布上），点击 **"Output Parser"** 按钮
   - 右侧会弹出3个选项：**Item List Output Parser**、**Structured Output Parser**、**Text Output Parser**
   - 选择 **Structured Output Parser**（用于定义JSON Schema）
   - **注意：** Output Parser是添加到AI Agent节点**下方**的组件，不是独立的节点

7. **定义 JSON Schema：**
   - 在 Structured Output Parser 组件中，定义输出格式的JSON Schema
   - 示例Schema：
   ```json
   {
     "type": "object",
     "properties": {
       "type": {
         "type": "string",
         "enum": ["纯软件开发", "工作流搭建"]
       },
       "confidence": {
         "type": "number",
         "minimum": 0,
         "maximum": 1
       },
       "reason": {
         "type": "string"
       }
     },
     "required": ["type", "confidence", "reason"]
   }
   ```

**Chat Model 标签页配置：**

8. **添加 Chat Model 组件：**
   - AI Agent 节点下方会显示 **"Chat Model"** 按钮或组件
   - 点击 **"Chat Model"** 按钮，会弹出模型选择界面
   - **注意：** Chat Model 是添加到 AI Agent 节点**下方**的组件，类似于 Output Parser

9. **选择模型类型：**
   - 在 Chat Model 组件中，选择 **"DeepSeek Chat Model"** 或类似的模型类型
   - 如果列表中没有，可能需要先配置 Provider

10. **配置 Chat Model 参数：**
    - **Credential to connect with：** 选择或创建 **"DeepSeek account"** 凭证
      - 如果还没有凭证，点击编辑图标创建新凭证
      - 在凭证中配置：
        * **API Key：** 输入你的 DeepSeek API Key（格式：`sk-xxx`）
        * **Base URL：** `https://api.deepseek.com`（如果需要）
    - **Model：** 在下拉菜单中选择 **"deepseek-chat"**
      - 这是模型选择的关键步骤，确保选择了正确的模型

11. **System Message：**
    - 输入以下内容：
    ```
    你是一位拥有10年经验的产品+技术专家，擅长快速识别软件开发需求类型。你熟悉各种软件开发场景和工作流自动化场景。

    **任务：** 根据用户描述，准确判断需求属于以下哪一类：

    1. **纯软件开发** - 需要从零开始开发完整的软件系统
       - 特征：需要编写代码、开发界面、实现业务逻辑
       - 示例：商城小程序、管理系统、移动App、Web应用、数据可视化平台等
       - 技术栈：通常需要前端框架（Vue/React）、后端框架（Node.js/Python）、数据库等

    2. **工作流搭建** - 需要搭建自动化工作流（使用n8n等工具）
       - 特征：连接现有服务、数据流转、自动化处理、无需大量编码
       - 示例：数据收集推送、定时任务、API集成、通知发送、数据同步等
       - 技术栈：主要使用n8n节点、API调用、数据转换等

    **用户需求描述：**
    {{$json.requirement}}

    **判断规则：**
    - 如果需求明确提到"开发"、"编写代码"、"开发系统"等，归类为"纯软件开发"
    - 如果需求提到"收集"、"推送"、"同步"、"自动化"、"工作流"等，归类为"工作流搭建"
    - 如果需求模糊，根据主要工作内容判断

    **输出要求：**
    - 必须返回有效的JSON格式
    - confidence值要准确反映判断的确定性
    - reason要简洁明了，说明判断依据

    请以JSON格式返回，格式如下：
    {
      "type": "纯软件开发" 或 "工作流搭建",
      "confidence": 0.95,
      "reason": "判断理由（50字以内）"
    }
    ```

12. **Temperature：**
   - 输入：`0.3`（降低随机性，提高分类准确性）

13. **Max Tokens：**
   - 输入：`500`

**配置完成检查：**
- ✅ Source for Prompt 设置为 Expression
- ✅ Prompt (User Message) 使用表达式 `{{ $json.requirement }}`
- ✅ Require Specific Output Format 已开启
- ✅ Structured Output Parser 已添加并配置JSON Schema
- ✅ Settings 标签页中已添加 Chat Model 组件
- ✅ Chat Model 中已选择 "deepseek-chat" 模型
- ✅ Chat Model 中已配置 DeepSeek 凭证（API Key）
- ✅ Settings 中 System Message 已配置
- ✅ Settings 中 Temperature 和 Max Tokens 已设置

#### 输出数据

**如果使用了 Structured Output Parser：**

AI Agent返回的数据格式：
```json
[
  {
    "output": {
      "type": "纯软件开发",
      "confidence": 0.98,
      "reason": "判断理由"
    }
  }
]
```

**注意：** 
- AI Agent返回的数据在 `output` 字段中
- **如果使用了 Structured Output Parser：** `output` 字段已经是解析好的JSON对象（不再是字符串），可以直接使用 `{{ $json.output.type }}` 访问字段
- **如果没有使用 Output Parser：** `output` 字段可能是JSON字符串，需要使用 `JSON.parse()` 解析
- 后续步骤可以直接使用 `{{ $json.output.type }}`、`{{ $json.output.confidence }}`、`{{ $json.output.reason }}` 等表达式访问分类结果

#### 凭证获取方案（DeepSeek API Key）

**推荐方案：** 个人账号直接创建API Key（最简单快速）

**详细步骤：**

1. **注册/登录DeepSeek账号**
   - 访问：https://platform.deepseek.com/
   - 如果没有账号，点击"Sign up"注册
   - 如果有账号，直接登录

2. **创建API Key**
   - 登录后，访问：https://platform.deepseek.com/api_keys
   - 点击创建API Key按钮
   - 输入密钥名称（如：n8n-workflow）
   - 点击"Create"创建
   - **重要：** 立即复制API Key并保存（只显示一次，无法再次查看）

3. **在n8n中配置凭证（两种方式）**

   **方式A：在AI Agent节点中直接配置（推荐）**
   - 打开AI Agent节点
   - 进入 **Settings** 标签页
   - 在 **Base URL** 字段输入：`https://api.deepseek.com`
   - 在 **API Key** 字段直接粘贴刚才复制的API Key
   - 在 **Model** 字段输入：`deepseek-chat`
   - 点击 **Save** 保存节点配置

   **方式B：创建凭证后引用（如果AI Agent支持）**
   - 打开n8n界面
   - 进入 **Credentials**（凭据）页面
   - 点击 **Add Credential** → 搜索并选择 **OpenAI**
   - 在 **API Key** 字段粘贴刚才复制的API Key
   - 在 **Base URL** 字段输入：`https://api.deepseek.com`（如果支持）
   - 点击 **Save** 保存
   - 在AI Agent节点的Settings中选择刚才创建的凭证

4. **在节点中使用凭证**
   - 在AI Agent节点的 **Settings** 标签页中配置 Base URL、API Key 和 Model
   - 如果使用凭证方式，在 Settings 中选择已创建的凭证

**所需权限：** 个人账号即可，无需企业权限

**成本说明：**
- DeepSeek提供免费额度
- 按使用量计费：deepseek-chat约 $0.00014/1K tokens（输入），$0.00028/1K tokens（输出）
- 价格比OpenAI GPT-3.5-turbo更便宜
- 查看余额：https://platform.deepseek.com/

**预计获取时间：** 5-10分钟（包含注册和配置）

**官方文档：**
- API Keys管理：https://platform.deepseek.com/api_keys
- API文档：https://platform.deepseek.com/docs

**替代方案：**
- 如果DeepSeek不可用，可以使用其他兼容OpenAI API格式的服务
- 或使用本地LLM（如Ollama），但需要自行部署

**常见问题：**
- **Q: API Key显示后忘记保存怎么办？**  
  A: 需要删除旧密钥，重新创建新的API Key
- **Q: 提示余额不足怎么办？**  
  A: 在 https://platform.deepseek.com/ 充值
- **Q: 如何查看API使用量？**  
  A: 在 https://platform.deepseek.com/ 查看详细使用统计

#### 注意事项

- **Chat Model 组件配置：** 在 Settings 标签页中，AI Agent 节点下方有 **"Chat Model"** 组件，点击后可以选择模型和配置凭证
- **模型选择：** 在 Chat Model 组件中，确保选择了 **"deepseek-chat"** 模型
- **凭证配置：** 在 Chat Model 组件中配置 DeepSeek 凭证（API Key），或使用已创建的凭证
- Source for Prompt 下拉选择必须设置为 "Define below"（不能使用 "Connected Chat Trigger Node"）
- Source for Prompt 输入模式必须切换到 "Expression"（不能使用 "Fixed"）
- Prompt (User Message) 输入框使用表达式从上游节点获取数据
- 表达式格式：`{{ $json.字段名 }}`，可以组合多个字段和静态文本
- 在Expression模式下，表达式会实时预览结果，可以在"Result"区域查看解析后的值
- System Message 定义了AI的角色和任务要求，需要根据实际需求调整
- **推荐使用 Structured Output Parser：** 可以确保输出格式符合JSON Schema，并且 `output` 字段已经是对象，无需解析
- **Output Parser 和 Chat Model 都是 AI Agent 节点的内部组件：** 
  - 点击"Output Parser"按钮后，选择"Structured Output Parser"，它会添加到AI Agent节点下方
  - 在 Settings 标签页中，点击"Chat Model"按钮后，可以配置模型和凭证，它也会添加到AI Agent节点下方
  - 这些组件不是独立的节点，而是 AI Agent 节点的组成部分
- 如果输出格式不正确，检查 "Require Specific Output Format" 和 Structured Output Parser 配置
- Temperature 设置为 0.3 可以降低随机性，提高分类准确性
- 如果API调用失败，记录错误并继续执行（使用错误处理节点）
- 定期检查API余额，避免因余额不足导致工作流失败

---

### 步骤6：AI需求澄清分析（主Agent节点）

**节点类型：** AI Agent  
**节点名称：** AI Agent - 需求澄清

#### 配置说明

使用AI Agent节点调用DeepSeek API分析需求，生成需要与客户进一步沟通的问题列表，并根据分析结果自主决定下一步行动（调用相应工具）。

**核心功能：**
1. **需求澄清分析**：从多个维度分析需求，列出需要澄清的问题
2. **清晰度评估**：评估需求清晰度（0-10分），判断是否可以生成完整需求文档
3. **智能决策**：根据分析结果和需求类型，自主决定调用哪个工具：
   - 如果需求不清晰（clarity_score < 6 或缺失信息过多）→ 调用"Feishu Node Tool"工具（n8n-nodes-feishu-lite）
   - 如果需求清晰且type="纯软件开发" → 调用"生成纯软件开发文档"工具
   - 如果需求清晰且type="工作流搭建" → 调用"生成工作流搭建文档"工具

**重要：** 本步骤需要访问步骤5（AI Agent - 需求分类）的输出数据和原始输入数据。由于AI Agent节点通常只输出AI结果（在`output`字段中），需要使用节点引用来访问原始数据：
- 分类结果：`{{ $json.output.type }}`（来自步骤5的AI Agent输出）
- 原始数据：`{{ $('Set - 数据预处理').item.json.requirement }}`（使用节点引用访问步骤2的数据）

#### 配置步骤

1. 添加 **AI Agent** 节点
2. 节点名称：`AI Agent - 需求澄清`

**Parameters 标签页配置：**

3. **Source for Prompt (User Message)：**

   **3.1 下拉选择：**
   - 点击字段左侧的下拉菜单，选择 **"Define below"** 或清空"Connected Chat Trigger Node"

   **3.2 输入模式：**
   - 点击字段右侧的 **"Expression"** 按钮，切换到表达式模式

   **3.3 输入框内容：**
   - 在"Define below"输入框中输入表达式：
   ```
   需求类型：{{ $json.output.type }}
   需求描述：{{ $('Set - 数据预处理').item.json.requirement }}
   报价：{{ $('Set - 数据预处理').item.json.price || '' }}
   开发周期：{{ $('Set - 数据预处理').item.json.deadline || '' }}
   客户名称：{{ $('Set - 数据预处理').item.json.customer_name || '' }}
   接收时间（timestamp）：{{ $('Set - 数据预处理').item.json.timestamp }}
   ```
   **注意：** 
   - 分类结果来自步骤5（AI Agent - 需求分类）的输出：`{{ $json.output.type }}`
   - 原始数据使用节点引用访问步骤2（Set - 数据预处理）的数据：`{{ $('Set - 数据预处理').item.json.字段名 }}`
   - 节点引用是n8n官方支持的标准功能，可以访问任何之前节点的数据
   - 如果节点名称包含特殊字符，需要用引号包裹：`$('节点名称')`

4. **Prompt (User Message)：**
   - 这个字段与上面的"Define below"输入框是同一个
   - 在Expression模式下，输入上述表达式

5. **Require Specific Output Format：**
   - 开启此选项（推荐，用于结构化输出）
   - 添加 **Structured Output Parser** 并定义JSON Schema

**Structured Output Parser JSON Schema配置：**

在Structured Output Parser中，使用以下JSON Schema：

```json
{
  "type": "object",
  "properties": {
    "clarification_analysis_markdown": {
      "type": "string",
      "description": "需求澄清分析结果（Markdown格式字符串），包含需要澄清的问题列表、清晰度评估说明、缺失的关键信息。格式要求：包含清晰度评估说明、需要澄清的问题列表（按优先级分组）、缺失的关键信息列表"
    },
    "clarity_score": {
      "type": "number",
      "description": "需求清晰度评分（0-10分）",
      "minimum": 0,
      "maximum": 10
    },
    "can_generate_doc": {
      "type": "boolean",
      "description": "是否可以生成完整需求文档。true表示可以生成，false表示需求不清晰需要进一步沟通"
    },
    "decision_reason": {
      "type": "string",
      "description": "决策理由（100字以内，说明为什么可以或不可以生成文档）",
      "maxLength": 500
    },
    "requirement_doc_markdown": {
      "type": "string",
      "description": "需求文档和技术选型方案（Markdown格式字符串）。仅在can_generate_doc为true且调用了Tool 1或Tool 2时包含此字段"
    }
  },
  "required": ["clarification_analysis_markdown", "clarity_score", "can_generate_doc", "decision_reason"],
  "additionalProperties": false
}
```

**Schema说明：**

1. **必需字段**（所有情况都包含）：
   - `clarification_analysis_markdown`: 需求澄清分析结果（Markdown格式字符串），包含清晰度评估说明、需要澄清的问题列表（按优先级分组）、缺失的关键信息列表
   - `clarity_score`: 清晰度评分（0-10）
   - `can_generate_doc`: 是否可以生成文档（布尔值）
   - `decision_reason`: 决策理由

2. **可选字段**（仅在调用Tool 1或Tool 2时包含）：
   - `requirement_doc_markdown`: Markdown格式的需求文档和技术选型方案
   - 如果`can_generate_doc = false`（调用了Tool 3），此字段不会出现在输出中

3. **字段约束**：
   - `clarification_analysis_markdown`：Markdown格式字符串，应包含清晰度评估说明、问题列表（5-10个，按优先级分组）、缺失信息列表
   - `clarity_score`：0-10之间的数字
   - `decision_reason`：最大长度500字符

**注意：**
- 此Schema支持所有三种工具调用情况
- 如果调用了Tool 3，输出不包含`requirement_doc_markdown`字段
- 如果调用了Tool 1或Tool 2，输出包含`requirement_doc_markdown`字段（Markdown格式字符串）

**Settings 标签页配置：**

6. **添加 Chat Model 组件：**
   - 在 Settings 标签页中，AI Agent 节点下方会显示 **"Chat Model"** 按钮或组件
   - 点击 **"Chat Model"** 按钮，会弹出模型选择界面
   - **注意：** Chat Model 是添加到 AI Agent 节点**下方**的组件，类似于 Output Parser

7. **选择模型类型：**
   - 在 Chat Model 组件中，选择 **"DeepSeek Chat Model"** 或类似的模型类型

8. **配置 Chat Model 参数：**
   - **Credential to connect with：** 选择或创建 **"DeepSeek account"** 凭证
     - 如果还没有凭证，点击编辑图标创建新凭证
     - 在凭证中配置：
       * **API Key：** 输入你的 DeepSeek API Key（格式：`sk-xxx`）
       * **Base URL：** `https://api.deepseek.com`（如果需要）
   - **Model：** 在下拉菜单中选择 **"deepseek-chat"**
     - 这是模型选择的关键步骤，确保选择了正确的模型

9. **System Message：**
   - 输入以下内容（从 `需求澄清提示词.md` 文件读取完整提示词）：
   ```
   你是一位拥有10年经验的产品经理和技术顾问，擅长需求分析和决策制定。你能够从模糊的需求中提取关键信息，准确评估需求清晰度，并做出合理的决策。

   **任务：** 
   1. 深入分析需求，识别需要澄清的关键问题
   2. 评估需求清晰度，判断是否可以生成完整的需求文档
   3. 根据分析结果和需求类型，决定下一步行动（调用相应工具）

   **需求信息：**
   - 需求类型：{{ $json.output.type }}
   - 需求描述：{{ $('Set - 数据预处理').item.json.requirement }}
   - 报价：{{ $('Set - 数据预处理').item.json.price || '未提供' }}
   - 开发周期：{{ $('Set - 数据预处理').item.json.deadline || '未提供' }}
   - 客户名称：{{ $('Set - 数据预处理').item.json.customer_name || '未提供' }}
   - 接收时间：{{ $('Set - 数据预处理').item.json.timestamp }}
   **分析维度（根据需求类型调整重点）：**

   **如果需求类型是"纯软件开发"：**
   1. **功能需求维度**（核心）
      - 核心功能点是否明确？有哪些主要功能模块？
      - 业务流程是否清晰？用户操作流程是否完整？
      - 功能边界是否清楚？哪些功能包含，哪些不包含？
      - 是否有遗漏的关键功能？

   2. **技术需求维度**（重要）
      - 技术栈是否有明确要求或偏好？
      - 性能指标是否明确？（响应时间、并发量、数据量等）
      - 兼容性要求是否清楚？（浏览器、设备、系统版本）
      - 第三方服务集成需求是否明确？（支付、地图、推送等）

   3. **业务需求维度**
      - 目标用户群体是否明确？
      - 使用场景是否清楚？
      - 业务逻辑是否完整？
      - 数据来源和去向是否明确？

   4. **非功能性需求维度**
      - 性能要求（响应时间、并发量、数据量）？
      - 安全要求（数据加密、权限控制、用户认证）？
      - 可维护性要求？
      - 可扩展性要求？

   5. **项目约束维度**
      - 预算是否合理？与需求复杂度是否匹配？
      - 时间是否充足？开发周期是否现实？
      - 是否有特殊限制或要求？

   **如果需求类型是"工作流搭建"：**
   1. **工作流目标维度**（核心）
      - 工作流的业务目标是否明确？
      - 需要自动化哪些流程？
      - 输入数据来源是否清楚？
      - 输出数据去向是否明确？

   2. **数据流转维度**（重要）
      - 数据来源是什么？（API、数据库、文件、表单等）
      - 数据格式是什么？（JSON、CSV、Excel等）
      - 数据需要如何转换或处理？
      - 数据输出到哪里？（API、数据库、通知、文件等）

   3. **触发方式维度**
      - 工作流如何触发？（Webhook、定时任务、手动触发等）
      - 触发频率是什么？（实时、定时、按需）
      - 触发条件是否明确？

   4. **集成服务维度**
      - 需要集成哪些服务？（飞书、微信、邮件、数据库等）
      - 这些服务的API或接口是否可用？
      - 是否需要认证或凭证？

   5. **错误处理维度**
      - 如何处理异常情况？
      - 是否需要错误通知？
      - 是否需要重试机制？

   **需求清晰度评估标准：**

   **清晰度评分规则（0-10分）：**
   - **9-10分（非常清晰）**：需求描述完整，所有关键信息都已提供，可以直接开始设计
   - **7-8分（比较清晰）**：需求描述基本完整，只有少量细节需要确认，可以生成文档
   - **5-6分（一般清晰）**：需求描述不够完整，有较多关键信息缺失，需要进一步沟通
   - **3-4分（不够清晰）**：需求描述模糊，缺少大量关键信息，难以生成完整文档
   - **0-2分（非常模糊）**：需求描述过于简单或模糊，无法理解具体需求

   **决策规则：**

   **可以生成文档的条件（can_generate_doc = true）：**
   - clarity_score >= 6
   - 缺失的关键信息数量 <= 3（在clarification_analysis_markdown中评估）
   - 核心功能或工作流目标基本明确
   - 技术选型或工具选择有足够信息支持

   **不能生成文档的条件（can_generate_doc = false）：**
   - clarity_score < 6
   - 缺失的关键信息数量 > 3（在clarification_analysis_markdown中评估）
   - 核心功能或工作流目标不明确
   - 缺少关键的技术或业务信息

   **工具调用决策与参数结构：**

   完成需求澄清分析后，根据以下规则决定调用哪个工具：

  1. **如果 can_generate_doc = false**：
    → 调用 `Feishu Node Tool` 工具（n8n-nodes-feishu-lite）  
    → 以 **From AI 参数** 的方式，为工具的 `请求体JSON` 生成用于直接插入飞书表格的完整请求体，记录缺失的关键信息和清晰度说明。

   **工具调用要求（From AI模式）：**

   **From AI模式的工作原理：**
   - From AI模式允许AI Agent动态生成工具参数
   - Operation已在工具配置中固定为"新增记录"，无需在参数中指定
   - 只需要生成请求体JSON参数

   **⚠️ 关键要求：工具调用时"请求体JSON"参数值的格式**

   当你调用Tool 3（Feishu Node Tool）时，"请求体JSON"参数的值必须直接是JSON字符串，格式如下：

   **正确格式（直接生成JSON字符串作为参数值）：**
   ```json
   "{\"fields\":{\"需求ID\":\"ORDER-123\",\"接收时间\":1769570992509,\"客户名称\":\"张三\",...}}"
   ```

   **错误格式（绝对不要这样做）：**
        ```json
   {
     "请求体JSON": "{\"fields\":{...}}"
   } 
       ```

   **重要说明：**
   - 参数名"请求体JSON"只是n8n界面的显示名称，在工具调用时，你只需要为这个参数生成值（纯JSON字符串）
   - 这个值必须是`{"fields": {...}}`格式的JSON字符串（已转义），可以直接被JSON.parse()解析
   - **绝对不要生成包含"请求体JSON"键的对象结构**，这会导致`"[object Object]" is not valid JSON`错误
   - 参数值必须是纯JSON字符串，不要添加任何额外的包装层

   **请求体JSON 合法性及转义（防止 Unterminated string 解析错误）：**
   - 请求体JSON 参数的值必须是**一整段**合法、可被 JSON 解析的字符串；若该字符串在中途被截断或含有未转义的双引号/换行/反斜杠，会导致 'Unterminated string in JSON' 解析错误。
   - **长字段转义**：在「需求澄清分析」等长文本放入 JSON 字符串时，必须对内部所有 `"`、`\n`、`\` 按标准 JSON 规则转义（`\"`、`\\n`、`\\`）。
   - **示例**：若「需求澄清分析」中含 `"引用"` 或换行，在「请求体JSON」字符串里应写成 `\"引用\"`、`\\n`，不可写未转义的 `"` 或裸换行。

   **插入需求不清晰数据：**

   **数据来源**：原始输入（order_id、requirement、price、deadline、customer_name、contact、type、timestamp，timestamp来自步骤2，13位毫秒Unix时间戳）、本次澄清分析结果

      **生成请求体JSON参数**：
      - 构建`fields`对象包含所有必需字段，从数据来源获取字段值
      - 特殊处理：
        * `接收时间`：直接使用 `timestamp` 作为毫秒级Unix时间戳（13位数字），确保是13位整数（例如 `<timestamp_毫秒级Unix时间戳>`）
          - **重要：** `timestamp` 字段的值在 Prompt (User Message) 中已提供，且已由 Set 节点生成为毫秒级 Unix 时间戳
          - **⚠️ 关键要求：** `fields."接收时间"` 必须等于**本次输入**中提供的 `timestamp`（步骤2 / Set - 数据预处理输出）。**严禁**使用任何示例/固定时间戳值（包括文档中出现过的示例数字），否则会导致飞书表格“接收时间”固定不变。
        * `需求状态`：固定设置为"放弃"
        * `开发周期`：deadline为字符串类型
      **生成参数格式：**
          ```
          {
            "fields": {
              "需求ID": "<order_id>",
              "接收时间": <timestamp>,
              "客户名称": "<customer_name>",
              "联系方式": "<contact>",
              "需求类型": "<type>",
              "需求描述": "<requirement>",
              "报价": "<price>",
              "开发周期": "<deadline>",
              "需求清晰度": <clarity_score>,
              "决策理由": "<decision_reason>",
              "需求澄清分析": "<clarification_analysis_markdown>",
              "需求状态": "放弃"
            }
          }
          ```
        **注意：** 必须包含所有必需字段，然后将整个对象转换为转义后的JSON字符串

      **关键要求：**
      - JSON结构：顶层必须包含`fields`对象，包含所有必需字段，字段名与飞书表格列名完全一致
      - 特殊字段：`接收时间`使用timestamp（13位毫秒Unix时间戳）；`需求状态`固定为"放弃"
      - 参数格式：必须将JSON对象转换为转义后的JSON字符串作为"请求体JSON"参数值，不能直接传对象

      **字段数据来源：**
      - 原始输入：需求ID、客户名称、联系方式、需求类型、需求描述、报价、开发周期、接收时间（timestamp，13位毫秒Unix时间戳，必须使用实际值）
      - 本次澄清分析结果：需求清晰度、决策理由、需求澄清分析
      - 固定值：需求状态="放弃"

   2. **如果 can_generate_doc = true**：
      → 根据需求类型调用相应工具，通过 From AI 模式生成`System_Message`和`Prompt_User_Message`两个参数：  
        - 如果 type = "纯软件开发" → 调用 `generate_software_doc` 工具（Tool 1）：  
          - **工具只需要两个From AI参数**：`System_Message`和`Prompt_User_Message`
          - **构建System_Message所需的字段值来源**（这些字段**不是**工具参数，而是用来构建System_Message内容的）：  
            `type`、`requirement`、`price`、`deadline`、`customer_name`、`contact`、`clarity_score`、`clarification_analysis_markdown`、`decision_reason`  
          - 这些字段的值需要插入到System_Message模板的占位符位置，形成完整的System_Message内容
        - 如果 type = "工作流搭建" → 调用 `generate_workflow_doc` 工具（Tool 2）：  
          - **工具只需要两个From AI参数**：`System_Message`和`Prompt_User_Message`
          - 构建System_Message所需的字段值来源与 Tool 1 相同

      **Tool 1和Tool 2 在 From AI 模式下的参数与提示词约定（关键）：**

      1. **From AI 只负责“组装工具入参”，不重复推理：**
         - `clarity_score / clarification_analysis_markdown / decision_reason` 必须直接引用上游 Agent 已产出的结果  
         - Tool 1和Tool 2 **不得**再次生成澄清分析/评分/决策理由，只消费这些字段生成文档

      2. **Tool 1和Tool 2 节点配置范式（From AI 模式）：**
         - **Prompt (User Message)：** 必须使用 From AI（由模型自动生成），但只生成一句短指令即可，例如：  
           “请严格按 System Message 的结构输出最终 Markdown 文档；缺失信息标注‘待确认’；不要重复做需求澄清/评分/决策。”  
           - 在JSON工具调用中，参数名称为`Prompt_User_Message`（下划线格式）
           - 注意：n8n界面显示为"Prompt (User Message)"（空格和括号），但JSON中使用`Prompt_User_Message`（下划线）
         - **System Message：** 必须使用 From AI（由模型自动生成），在调用Tool 1和Tool 2时，你需要为Tool 1和Tool 2的`System_Message`参数生成完整的提示词内容。
           - 在JSON工具调用中，参数名称为`System_Message`（下划线格式）
           - 注意：n8n界面显示为"System Message"（空格），但JSON中使用`System_Message`（下划线）  
           
           **Tool 1 的 System Message 应该包含以下核心内容（简化版，避免JSON转义错误）：**
           
           ```
           你是一位资深的全栈开发工程师，拥有5年前端开发经验（精通Vue.js、uni-app）和3年Node.js后端开发经验。你具备产品+技术双背景，能独立完成项目全流程。
           
           任务：基于以下需求，生成详细的需求文档和技术选型方案。
           
           需求信息：
           - 需求类型：[插入实际值]
           - 需求描述：[插入实际值]
           - 报价：[插入实际值，未提供则显示"未提供"]
           - 开发周期：[插入实际值，未提供则显示"未提供"]
           - 客户名称：[插入实际值，未提供则显示"未提供"]
           - 需求清晰度评分：[插入实际值，未提供则显示"未提供"]
           - 决策理由：[插入实际值]
           - 需求澄清分析：[插入实际值，这是Markdown格式的澄清分析结果，包含清晰度评估、问题列表、缺失信息]
           
           生成要求：
           1. 需求文档：项目名称准确、背景合理推断、核心功能明确、功能模块详细拆分、非功能性需求基于标准推断
           2. 技术选型：优先使用Vue 3/uni-app、Node.js、Koa2/Express、MySQL/MongoDB，前端UI库用Vant/Element Plus，构建工具用Vite/Webpack，部署用Nginx/Vercel和Docker+PM2
           3. 工作量评估：基于功能模块数量和复杂度，考虑需求分析、UI设计、开发、测试、部署各阶段，总天数要合理
           4. 参考澄清分析：仔细阅读澄清问题和缺失信息，已澄清的问题要明确说明，缺失信息标注"待确认"
           
           输出要求：使用Markdown格式，包含项目基本信息、功能需求、非功能性需求、技术选型方案、工作量评估。技术选型要有理由说明，工作量要详细拆分。确保Markdown语法正确，内容详细、准确、专业。
           ```
           
           **Tool 2 的 System Message 应该包含以下核心内容（简化版，避免JSON转义错误）：**
           
           ```
           你是一位n8n工作流专家，拥有丰富的n8n工作流设计和搭建经验。你熟悉n8n的各种节点、API集成、数据转换等技术。
           
           任务：基于以下需求，生成详细的工作流设计方案和技术方案。
           
           需求信息：
           - 需求类型：[插入实际值]
           - 需求描述：[插入实际值]
           - 报价：[插入实际值，未提供则显示"未提供"]
           - 开发周期：[插入实际值，未提供则显示"未提供"]
           - 需求澄清分析：[插入实际值，这是Markdown格式的澄清分析结果，包含清晰度评估、问题列表、缺失信息]
           
           重要约束和要求：
           1. AI Agent节点与普通节点的区别：AI Agent节点内部执行推理循环并调用工具，工具调用在节点内部完成；普通节点按顺序执行。
           2. 节点名称必须准确：使用n8n实际存在的节点名称（Webhook、Edit Fields、IF、Code、OpenAI、Respond to Webhook、HTTP Request、Feishu (Lark)等）。
           3. 错误处理必需：Webhook输入需参数校验（IF节点校验必需字段，缺失时用Edit Fields设置错误信息，Respond to Webhook返回400错误）。关键节点后添加错误处理，错误响应包含error、message、code字段。
           4. 工作流设计详细：每个步骤明确说明节点类型、配置要点、数据流转、错误处理步骤。
           5. 凭证获取方案详细：为每个需要凭证的节点提供获取方案（凭证类型、获取步骤、操作路径、推荐方案、所需权限、官方文档链接）。
           6. 技术方案实用：列出API和凭据（含获取方案）、数据结构、转换逻辑、配置示例。
           7. 时间评估合理：基于节点数量和复杂度，考虑测试调试、错误处理、凭证获取配置的时间。
           8. 参考澄清分析：仔细阅读澄清问题和缺失信息，已澄清的问题明确说明，缺失信息标注"待确认"。
           
           输出要求：工作流步骤详细（节点类型、配置说明、输入输出），包含错误处理步骤和凭证获取方案，技术细节具体（API列表、凭据列表、数据结构）。使用Markdown格式，结构清晰、易读，语法正确，内容详细、准确、专业。
           ```

           **重要：** 
           - 上述两个模板中的`[插入实际值]`占位符必须替换为实际值，不要保留占位符文本
           - **根据调用的工具选择对应的模板**：Tool 1使用Tool 1模板，Tool 2使用Tool 2模板
           - 完整的输出格式要求已在Tool1和Tool2节点配置中定义，只需生成包含核心内容的System Message
           
           **System Message中字段值的来源：**
           - 需求类型：`$json.output.type`（步骤5输出）
           - 需求描述、报价、开发周期、客户名称：`$('Set - 数据预处理').item.json.字段名`（原始输入数据，未提供显示"未提供"）
           - 需求清晰度评分、决策理由、需求澄清分析：来自本次澄清分析结果（你生成的对应字段）
           
           **⚠️ 关键要求：** 
           - 根据调用的工具选择对应模板，将实际值插入占位符位置，形成完整的System_Message内容
           - **System_Message参数的值必须是字符串类型**，不能是对象。生成工具调用JSON时，字符串中的特殊字符需要正确转义（双引号`"`→`\"`，换行符`\n`→`\\n`，反斜杠`\`→`\\\\`）
           
           **工具调用格式：**
           
           - **参数名称**：JSON中使用`System_Message`、`Prompt_User_Message`（下划线格式）
           - **参数数量**：只需要两个参数
           - **参数类型**：`System_Message`必须是字符串类型，不能是对象
           - **JSON转义**：字符串中的特殊字符需要转义（`"`→`\"`，`\n`→`\\n`，`\`→`\\\\`）
           - **⚠️ 注意**：JSON转义规则仅适用于工具调用参数，不适用于最终输出（最终输出使用Structured Output Parser自动处理）
           
           **示例格式：**
           ```json
           {
             "System_Message": "你是一位资深的全栈开发工程师...（已插入实际值的完整System Message内容）",
             "Prompt_User_Message": "请严格按System Message的结构输出最终Markdown文档；缺失信息标注'待确认'；不要重复做需求澄清/评分/决策。"
           }
           ```
           
           **重要：** `type`、`requirement`、`price`等字段的值需要插入到System_Message模板的占位符位置，**不是**作为独立的工具参数。详细的输出格式要求已在Tool1和Tool2节点配置中定义。
           

   **输出要求：**

   1. **需求澄清分析**（必须完成，生成Markdown格式）：
      - 生成`clarification_analysis_markdown`字段（Markdown格式字符串），包含：
        * 清晰度评估说明（说明为什么是这个分数，100字以内）
        * 清晰度评分（0-10分）
        * 需要澄清的问题列表（5-10个，按优先级分组：高/中/低）
        * 每个问题包含：问题内容、分类、重要性说明
        * 缺失的关键信息列表
      - Markdown格式要求：使用标题、列表、分组等格式，使内容清晰易读

   2. **决策判断**（必须完成）：
      - 判断是否可以生成文档（can_generate_doc）
      - 说明决策理由（decision_reason）

   3. **工具调用**（必须执行）：
      - 根据决策结果，调用相应的工具
      - 不要等待用户指示，自主完成工具调用

   **输出格式：**

   **重要：** 

   **⚠️ 关键区别：工具调用 vs 最终输出**

   1. **工具调用时的JSON转义**：调用工具时，`System_Message`和`Prompt_User_Message`参数需要手动转义特殊字符（见上方说明）
   2. **最终输出时的JSON格式化**：使用Structured Output Parser，自动处理JSON格式和特殊字符转义，只需直接提供字段值（字符串、数字、布尔值等），不需要手动转义或构建JSON字符串
   3. **工具返回结果**：Tool 1和Tool 2返回的结果会自动传递给你，直接使用工具返回的`requirement_doc_markdown`值，不要手动转义或修改

   **完整输出格式（包含工具调用结果）：**

   **如果调用了Tool 1（generate_software_doc）或Tool 2（generate_workflow_doc）：**
   
   最终输出格式：
   {
     "clarification_analysis_markdown": "## 需求清晰度评估\n\n需求描述基本完整，核心功能明确，技术选型有足够信息支持。\n\n清晰度评分：8/10分\n\n## 需要澄清的问题\n\n### 高优先级\n1. 用户认证方式 - 功能需求 - 影响系统安全性和用户体验\n2. 数据存储容量 - 技术需求 - 影响技术选型和成本\n\n### 中优先级\n1. 第三方服务集成 - 集成服务 - 需要确认API可用性\n\n### 低优先级\n1. 界面风格偏好 - 非功能性需求 - 影响开发时间\n\n## 缺失的关键信息\n\n- 用户规模预估\n- 数据备份策略\n- 性能指标要求",
     "clarity_score": 8,
     "can_generate_doc": true,
     "decision_reason": "需求清晰度足够，核心功能明确，可以生成完整需求文档",
     "requirement_doc_markdown": "# 项目需求文档\n\n## 一、项目基本信息\n..."  // 必须从Tool 1或Tool 2返回的结果中获取此字段的值，不要自己生成
   }

   **如果调用了Tool 3（Feishu Node Tool）：**
   
   最终输出格式：
   {
     "clarification_analysis_markdown": "## 需求清晰度评估\n\n需求描述不够完整，缺少大量关键信息，无法理解具体需求。\n\n清晰度评分：5/10分\n\n## 需要澄清的问题\n\n### 高优先级\n1. 核心功能范围 - 功能需求 - 无法确定开发范围\n2. 技术栈要求 - 技术需求 - 影响技术选型\n3. 预算范围 - 项目约束 - 影响方案设计\n\n### 中优先级\n1. 目标用户群体 - 业务需求 - 影响功能设计\n2. 使用场景 - 业务需求 - 影响交互设计\n\n## 缺失的关键信息\n\n- 核心功能列表\n- 技术栈偏好\n- 预算范围\n- 时间要求",
     "clarity_score": 5,
     "can_generate_doc": false,
     "decision_reason": "需求清晰度不足，缺少关键信息，无法生成完整需求文档"
     // 不包含requirement_doc_markdown字段，数据已通过工具直接插入飞书表格
   }

   **工具调用流程：**

   1. **首先完成需求澄清分析**，生成`clarification_analysis_markdown`字段（Markdown格式），包含清晰度评估说明、问题列表、缺失信息，同时输出clarity_score、can_generate_doc、decision_reason

   2. **然后根据决策结果调用相应工具：**
      - 如果 can_generate_doc = false → 立即调用 `Feishu Node Tool` 工具（n8n-nodes-feishu-lite），并通过 From AI 为其「请求体JSON」参数提供完整的 JSON 字符串（格式见上方说明），工具会直接插入飞书表格
      - 如果 can_generate_doc = true 且 type = "纯软件开发" → 立即调用 `generate_software_doc` 工具（Tool 1），通过 From AI 生成`System_Message`和`Prompt_User_Message`两个参数（使用原始需求信息和澄清结果构建System_Message内容）
      - 如果 can_generate_doc = true 且 type = "工作流搭建" → 立即调用 `generate_workflow_doc` 工具（Tool 2），通过 From AI 生成`System_Message`和`Prompt_User_Message`两个参数（使用原始需求信息和澄清结果构建System_Message内容）

   3. **工具调用后，将工具返回的结果包含在最终输出中：**
      - **如果调用了Tool 1（generate_software_doc）或Tool 2（generate_workflow_doc）**：
        * 工具执行完成后，**工具返回的结果会自动传递给你**（Markdown格式的需求文档字符串）
        * **工具返回的结果就是`requirement_doc_markdown`字段的值**，你只需要直接将其作为`requirement_doc_markdown`字段的值包含在你的最终JSON输出中
        * **⚠️ 关键：工具返回的结果会自动传递给你，你只需要直接使用这个值（字符串类型），然后将其作为`requirement_doc_markdown`字段的值提供给Structured Output Parser。不要尝试转义特殊字符，不要尝试构建JSON字符串，Structured Output Parser会自动处理所有JSON格式化工作。**
        * 你的最终输出必须包含这个字段，字段值直接使用工具返回的值（不要修改或重新生成）
        * **Tool 1和Tool 2的处理方式完全相同，工具返回的结果都会自动传递给你，你只需要直接使用**
      - **如果调用了Tool 3（Feishu Node Tool）**：
        * 数据已直接插入飞书表格，工具不返回`requirement_doc_markdown`字段
        * 你的最终输出不需要包含`requirement_doc_markdown`字段

   **重要提示：**
   1. 必须首先完成需求澄清分析，生成`clarification_analysis_markdown`字段（Markdown格式），包含清晰度评估说明、问题列表（5-10个，按优先级分组）、缺失信息列表
   2. 必须根据分析结果做出决策判断，输出can_generate_doc和decision_reason
   3. 必须根据决策结果自主调用相应工具，不要等待用户指示
   4. **工具调用后，工具返回的结果会自动传递给你，你需要在最终输出中包含这些结果**
   5. **如果调用了Tool 1或Tool 2，最终输出必须包含`requirement_doc_markdown`字段**：
      * **⚠️ 关键：Tool 1和Tool 2的结果会自动传递给你，工具返回的结果就是`requirement_doc_markdown`字段的值（Markdown格式字符串），你只需要直接使用**
      * 不要自己生成或修改这个字段的值，直接使用工具返回的原始值
      * 确保字段值是完整的Markdown格式字符串，不要截断或修改
      * **绝对不要尝试手动转义特殊字符**（如将双引号转义为`\"`，将换行符转义为`\\n`等）
      * **绝对不要尝试手动构建JSON字符串**（如手动拼接JSON格式的字符串）
      * **重要：你使用的是Structured Output Parser，它会自动处理JSON格式和特殊字符转义。你只需要直接提供字段值（字符串类型），Structured Output Parser会自动将其正确格式化为JSON。即使`requirement_doc_markdown`包含大量特殊字符（双引号、换行符、反斜杠等），Structured Output Parser也会自动处理，你不需要手动转义。**
      * **⚠️ 关键区别：工具调用时需要手动转义特殊字符（见上方"如何生成正确的System_Message字符串"部分），但最终输出时不需要手动转义，Structured Output Parser会自动处理。不要混淆这两套规则！**
      * **Tool 1和Tool 2的处理方式完全相同，工具返回的结果都会自动传递给你，你只需要直接使用，无论内容长度或特殊字符数量如何**
   6. 工具调用时，需要传递完整的上下文信息（requirement, type, price, deadline等）
   7. 分析要深入、准确，决策要合理、有依据
   ```

10. **Temperature：**
    - 输入：`0.5`

11. **Max Tokens：**
   - 输入：`8000`（必须足够大，因为需要调用工具，并且Tool2返回的`requirement_doc_markdown`可能很长。如果内容被截断，会导致JSON解析错误）
   - **重要：** 如果 Max Tokens 太小，当 Tool2 返回长内容时，主 Agent 在生成最终输出时可能会被截断，导致 "Unterminated string in JSON" 错误

12. **Max Iterations：**
   - 输入：`5-10`（允许Agent多次调用工具或重新决策）

#### 输出数据格式

**AI Agent节点工作原理：**

AI Agent节点在**节点内部**执行推理循环（reasoning loop）：
1. 接收输入并评估情况
2. 决定调用哪个工具（如果需要）
3. **在节点内部调用工具**并观察结果
4. 评估目标是否达成或是否需要更多操作
5. 重复直到完成或达到迭代限制

**重要理解：**
- 工具调用是在AI Agent节点**内部**完成的，不是作为工作流的下一个节点
- 步骤6的输出已经包含了工具调用的结果
- 所有工具调用都在步骤6执行完成，输出到下一个节点时已经包含所有结果

**输出格式说明：**

**所有情况都包含（需求澄清分析结果）：**
```json
{
  "output": {
    "clarification_analysis_markdown": "## 需求清晰度评估\n\n[清晰度评估说明]\n\n清晰度评分：X/10分\n\n## 需要澄清的问题\n\n### 高优先级\n1. [问题1] - [分类] - [重要性说明]\n\n### 中优先级\n1. [问题2] - [分类] - [重要性说明]\n\n### 低优先级\n1. [问题3] - [分类] - [重要性说明]\n\n## 缺失的关键信息\n\n- [缺失信息1]\n- [缺失信息2]",
    "clarity_score": 8,
    "can_generate_doc": true/false,
    "decision_reason": "决策理由"
  }
}
```

**如果调用了Tool 3（Feishu Node Tool）：**
```json
{
  "output": {
    "clarification_analysis_markdown": "## 需求清晰度评估\n\n[清晰度评估说明]\n\n清晰度评分：5/10分\n\n## 需要澄清的问题\n\n### 高优先级\n1. [问题1] - [分类] - [重要性说明]\n\n## 缺失的关键信息\n\n- [缺失信息1]",
    "clarity_score": 5,
    "can_generate_doc": false,
    "decision_reason": "..."
    // 数据已直接插入飞书，不包含requirement_doc_markdown
  }
}
```

**如果调用了Tool 1或Tool 2：**
```json
{
  "output": {
    "clarification_analysis_markdown": "## 需求清晰度评估\n\n[清晰度评估说明]\n\n清晰度评分：8/10分\n\n## 需要澄清的问题\n\n### 高优先级\n1. [问题1] - [分类] - [重要性说明]\n\n## 缺失的关键信息\n\n- [缺失信息1]",
    "clarity_score": 8,
    "can_generate_doc": true,
    "decision_reason": "...",
    "requirement_doc_markdown": "# 项目需求文档\n\n## 一、项目基本信息\n..."  // 必须从Tool 1或Tool 2返回的结果中获取此字段的值，不要自己生成
  }
}
```

**注意：**
- Tool 1和Tool 2都输出Markdown格式的需求文档和技术选型方案
- 两个工具使用相同的输出字段：`requirement_doc_markdown`（Markdown格式字符串）
- 如果调用了Tool 3，`can_generate_doc = false`，数据已直接插入飞书，不包含`requirement_doc_markdown`字段

### 添加AI Agent Tool子节点

在AI Agent节点下方，添加3个AI Agent Tool子节点。这些工具节点会被主Agent根据决策结果自动调用。

#### Tool 1 和 Tool 2: AI Agent Tool - 生成需求文档

**节点类型：** AI Agent Tool  
**节点名称：** 
- Tool 1: `Tool - 生成纯软件开发文档`
- Tool 2: `Tool - 生成工作流搭建文档`

**通用配置说明：**

Tool 1 和 Tool 2 的配置方式完全相同，只有以下区别：

| 配置项 | Tool 1（纯软件开发） | Tool 2（工作流搭建） |
|--------|-------------------|-------------------|
| **节点名称** | Tool - 生成纯软件开发文档 | Tool - 生成工作流搭建文档 |
| **Description（工具描述）** | 生成纯软件开发需求文档和技术选型方案。当需求类型为"纯软件开发"且需求清晰度足够时使用此工具。 | 生成工作流搭建需求文档和技术选型方案。当需求类型为"工作流搭建"且需求清晰度足够时使用此工具。 |
| **Prompt描述中的工具名称** | `generate_software_doc` | `generate_workflow_doc` |
| **参考文档** | `纯软件开发需求文档和技术选型.md` | `工作流搭建需求文档和技术选型提示词.md` |

**详细配置步骤（两个工具配置相同）：**

1. **Description（工具描述）：**
   - 根据上表填写对应的工具描述
   - **重要：** Description字段用于告诉主Agent何时调用此工具。确保描述清晰明确。

2. **From AI 参数（输入字段）：**
   - **只有以下两个字段需要设置为 From AI**，由主 Agent 在调用工具时提供：  
     - `System_Message`：系统消息（字符串类型），使用表达式`{{ $fromAI('System_Message', '', 'string') }}`
     - `Prompt_User_Message`：用户消息（字符串类型），使用表达式`{{ $fromAI('Prompt_User_Message', '', 'string') }}`
   
   **重要说明：**
   - `type`、`requirement`、`price`、`deadline`、`customer_name`、`contact`、`clarity_score`、`clarification_analysis_markdown`、`decision_reason`等字段**不是**作为独立的工具参数
   - 这些字段是用来**构建System_Message内容**的，它们的值需要插入到System_Message模板的占位符位置
   - 主Agent在生成System_Message时，需要使用这些字段的值来填充System_Message模板  

3. **Prompt (User Message)：**
  - 必须使用 **From AI**（界面显示 `Defined automatically by the model`）  
  - 使用表达式：`{{ $fromAI('Prompt_User_Message', '', 'string') }}`
  - **重要：** Prompt_User_Message由主Agent通过From AI模式生成，主Agent会生成一句简短的执行指令
  - **注意：** n8n界面显示为"Prompt (User Message)"（空格和括号），但在JSON工具调用中使用`Prompt_User_Message`（下划线格式）  
  - 建议在 Prompt 的 “Add a description” 里填入以下约束（让 From AI 只生成一句短指令，避免重复推理）：
    ```
    你正在作为工具 [generate_software_doc 或 generate_workflow_doc] 运行。
    请仅生成最终的需求文档Markdown，并严格遵循 System Message 中给定的输出结构与要求。
    不要重复做需求澄清/评分/决策；这些结果已通过输入字段提供，仅作为生成文档的参考。
    缺失信息请标注“待确认”。
    ```

4. **System Message：**
   - 必须使用 **From AI**（界面显示 `Defined automatically by the model`）
   - 使用表达式：`{{ $fromAI('System_Message', '', 'string') }}`
   - **重要：** System Message由主Agent通过From AI模式生成，主Agent会生成简化版的System Message（包含核心指令和需求信息）
   - **详细的输出格式要求**可以参考对应的参考文档（见上表），但主Agent生成的System Message只需要包含核心内容即可，避免JSON转义错误
   - 完整的输出格式要求（包含详细的Markdown模板）已经在主Agent的System Message中说明，工具执行时会遵循这些要求
   - **注意：** n8n界面显示为"System Message"（空格），但在JSON工具调用中使用`System_Message`（下划线格式）

5. **添加 Chat Model 组件：**
   - 选择 DeepSeek Chat Model
   - 配置凭证和模型（与主Agent相同）

**注意：** AI Agent Tool 不需要配置 Structured Output Parser。工具的输出会自动传递给主 Agent，主 Agent 会直接使用工具返回的 Markdown 内容作为 `requirement_doc_markdown` 字段的值。  


#### Tool 3: Feishu Node Tool - 插入飞书表格（需求不清晰）

**工具类型：** n8n-nodes-feishu-lite（社区节点工具）  
**工具名称：** Feishu Node Tool

**配置说明：**

本工具使用`n8n-nodes-feishu-lite`社区节点，当需求清晰度不足时，直接插入飞书表格，无需AI格式化步骤。

**第一步：安装n8n-nodes-feishu-lite**

1. **GUI安装**（推荐）：
   - 进入n8n界面 → **Settings** > **Community Nodes**
   - 点击 **Install**
   - 搜索 `n8n-nodes-feishu-lite`
   - 点击安装，等待安装完成
   - 重启n8n（如果需要）

2. **命令行安装**：
   ```bash
   npm install n8n-nodes-feishu-lite
   ```
   然后重启n8n

**第二步：在AI Agent中添加工具**

1. 在AI Agent节点中，点击 **"Tool"** 输入点的 **"+"** 按钮
2. 在Tools面板中搜索 **"fei"** 或 **"feishu"**
3. 选择 **"Feishu Node Tool"**（安装`n8n-nodes-feishu-lite`后会出现）
4. 配置工具参数

**第三步：配置工具参数**

1. **工具描述（Description）**：
   ```
   当需求清晰度不足，无法生成完整需求文档时，直接插入飞书表格。用于记录需求不清晰的情况，包含缺失的关键信息和清晰度说明。
   ```
   **重要：** 工具描述用于告诉AI Agent何时调用此工具，确保描述清晰明确。

2. **飞书凭证配置**：
   - **App ID：** 从飞书开放平台获取（详见下方凭证获取方案）
   - **App Secret：** 从飞书开放平台获取
   - **App Token：** 从飞书多维表格链接中提取（格式：`bascnXXXXXXXXXXXX`）
   - **Table ID：** 从飞书多维表格链接中提取（格式：`tblXXXXXXXXXXXX`）

3. **数据映射配置**：
   
  工具需要将以下数据映射到飞书表格字段：
   
   **原始数据字段：**
   - `requirement` → 飞书表格"需求描述"列
   - `price` → 飞书表格"报价"列
   - `deadline` → 飞书表格"开发周期"列
   - `customer_name` → 飞书表格"客户名称"列
   - `contact` → 飞书表格"联系方式"列
   - `order_id` → 飞书表格"需求ID"列
   - `timestamp` → 飞书表格"接收时间"列
   
  **AI分析结果字段：**
  - `clarification_analysis_markdown` → 飞书表格"需求澄清分析"列（Markdown格式字符串，包含清晰度评估、问题列表、缺失信息）
  - `clarity_score` → 飞书表格"需求清晰度"列
  - `decision_reason` → 飞书表格"决策理由"列
  - `requirement_status` → 飞书表格"需求状态"列，固定值为"放弃"
     - **重要：** 当Tool 3被调用时（需求不清晰），需求状态应设置为"放弃"
     - 在From AI生成的请求体JSON中，需要包含`"需求状态": "放弃"`字段
   
   **分类结果字段：**
   - `type` → 飞书表格"需求类型"列

   **注意：** 
   - 数据映射需要在工具配置界面中设置
   - 如果字段名不匹配，需要使用表达式访问：`{{ $json.output.字段名 }}` 或 `{{ $('Set - 数据预处理').item.json.字段名 }}`
   - `clarification_analysis_markdown`是Markdown格式字符串，可以直接插入飞书表格，无需转换
   - **Tool 3的"请求体JSON"参数值必须是JSON字符串（用双引号包裹的字符串）**
   - 在生成JSON字符串时，需要将"需求状态"字段包含在内，值为"放弃"

4. **请求体JSON / From AI 配置**：
   - 在 n8n 的 Feishu Node Tool 中，将「请求体JSON」参数设为 From AI 模式。
   - 表达式使用：`{{ $fromAI('request_body', '{}', 'json') }}`（若节点参数名为 `___JSON` 等，以实际参数名为准；UI 上常显示为「请求体JSON」）。
   - **不要**使用 `JSON.stringify($fromAI(...))`，直接使用 `$fromAI(...)` 即可；在表达式外包一层 stringify 会导致传给飞书的格式错误或解析失败。
   
   **⚠️ 关键要求：From AI生成的参数值格式**
   
   - **参数值必须是纯JSON字符串**，格式为：`"{\"fields\":{...}}"`（已转义的JSON字符串）
   - **绝对不要生成包含"请求体JSON"键的对象结构**，例如：`{"请求体JSON": "..."}`，这会导致`"[object Object]" is not valid JSON`错误
   - 参数名"请求体JSON"只是n8n界面的显示名称，AI Agent在调用工具时，只需要为这个参数生成值（纯JSON字符串），不要生成包含参数名的对象
   - 参数值必须可以直接被JSON.parse()解析，格式为：`{"fields": {...}}`的JSON字符串（已转义）
   
   **请求体结构、字段与转义（本工具需满足）：** 请求体为 `{"fields":{...}}`，fields 中需包含：需求ID、接收时间、客户名称、联系方式、需求类型、需求描述、报价、开发周期、需求清晰度、决策理由、需求澄清分析、需求状态（固定为"放弃"）。参数值必须是**一整段**合法 JSON 字符串：内部双引号写为 `\"`，换行写为 `\\n`，反斜杠写为 `\\`；「需求澄清分析」等长文本须按此规则逐字转义，否则易出现 "Unterminated string in JSON"。**字段来源：** 需求ID、客户名称、联系方式、需求类型、需求描述、报价、开发周期来自原始输入与分类结果；接收时间使用 Prompt 中提供的 timestamp（13 位毫秒时间戳）；需求清晰度、决策理由、需求澄清分析来自本次澄清结果；需求状态固定为「放弃」。

**凭证获取方案（飞书App Token和Table ID）**

详见"步骤11：插入飞书多维表格"章节的凭证获取方案，或参考以下快速步骤：

1. **获取App ID和App Secret**：
   - 访问：https://open.feishu.cn/
   - 创建应用（个人应用或企业应用）
   - 在"凭证与基础信息"页面获取App ID和App Secret

2. **获取App Token和Table ID**：
   - 创建或打开飞书多维表格
   - 点击表格右上角"..." → "复制链接"
   - 链接格式：`https://xxx.feishu.cn/base/AppToken?table=TableID`
   - 从链接中提取App Token和Table ID

**详细步骤：** 参考"步骤11：插入飞书多维表格"章节的"凭证获取方案"部分。

#### 输出数据

**工具执行后：**
- 数据已直接插入飞书多维表格
- 工具会返回插入结果（成功或失败）
- 后续步骤可以根据需要决定是否继续执行

**注意：** 
- 此工具直接插入数据，不需要格式化步骤
- 如果插入成功，工作流可以继续执行或直接返回响应
- 如果插入失败，需要添加错误处理

**注意：** 输出数据在 `output` 字段中，已经是对象格式（如果使用了 Structured Output Parser）。

---

---

### 步骤7：判断是否生成文档

**节点类型：** IF  
**节点名称：** IF - 判断是否生成文档

#### 配置说明

根据步骤6（AI Agent - 需求澄清）的输出数据，判断`can_generate_doc`字段，决定流程走向：
- 如果`can_generate_doc = false`（调用了Tool 3）：返回响应并结束流程
- 如果`can_generate_doc = true`（调用了Tool 1或Tool 2）：继续执行后续步骤（AI评估等）

#### 配置步骤

1. 在步骤6（AI Agent - 需求澄清）后添加 **IF** 节点
2. 节点名称：`IF - 判断是否生成文档`

3. **Condition Type：** 选择 `Boolean`

4. **Value 1：**
   - 点击右侧的 **Expression** 按钮，切换到表达式模式
   - 输入：`={{ $json.output.can_generate_doc }}`

5. **Operation：** 选择 `Equal`

6. **Value 2：**
   - 输入：`false`

**分支说明：**
- **True分支（can_generate_doc = false）**：调用了Tool 3，数据已插入飞书，需要返回响应并结束流程
- **False分支（can_generate_doc = true）**：调用了Tool 1或Tool 2，继续执行后续步骤

---

### 步骤7.1：格式化需求不清晰响应

**节点类型：** Edit Fields (Set)  
**节点名称：** Set - 格式化需求不清晰响应

#### 配置说明

当需求不清晰（调用了Tool 3）时，格式化返回给客户端的响应数据。

#### 配置步骤

1. 在IF节点的**True分支**后添加 **Set** 节点（或 **Edit Fields** 节点）
2. 节点名称：`Set - 格式化需求不清晰响应`
3. 在 **Fields to Set**（或 **Values to Set**）中添加以下字段：

| 字段名 | 表达式 |
|--------|--------|
| success | `true` |
| message | `需求分析完成，已记录到飞书表格` |
| order_id | `={{ $('Set - 数据预处理').item.json.order_id }}` |
| clarity_score | `={{ $json.output.clarity_score }}` |
| clarification_analysis_markdown | `={{ $json.output.clarification_analysis_markdown }}` |
| decision_reason | `={{ $json.output.decision_reason }}` |

**注意：**
- 使用节点引用访问原始数据：`{{ $('Set - 数据预处理').item.json.order_id }}`
- 使用`$json.output.字段名`访问步骤6的输出数据
- 确保所有字段都能正确访问

---

### 步骤7.2：返回需求不清晰响应

**节点类型：** Respond to Webhook  
**节点名称：** Respond to Webhook - 返回需求不清晰响应

#### 配置说明

当需求不清晰时，返回格式化后的响应数据给客户端，并结束工作流。

#### 配置步骤

1. 在步骤7.1（Set - 格式化需求不清晰响应）后添加 **Respond to Webhook** 节点
2. 节点名称：`Respond to Webhook - 返回需求不清晰响应`
3. 配置：
   - **Respond With：** `First Incoming Item`（使用第一个输入项作为响应）

#### 输出数据

返回给客户端的响应格式：
```json
{
  "success": true,
  "message": "需求分析完成，已记录到飞书表格",
  "order_id": "ORDER-2025-01-01-1234",
  "clarity_score": 5,
  "clarification_analysis_markdown": "## 需求清晰度评估\n\n需求描述不够完整，缺少大量关键信息。\n\n清晰度评分：5/10分\n\n## 需要澄清的问题\n\n### 高优先级\n1. 核心功能范围 - 功能需求 - 无法确定开发范围\n\n## 缺失的关键信息\n\n- 核心功能列表\n- 技术栈偏好",
  "decision_reason": "需求清晰度不足，无法生成完整需求文档"
}
```

**注意：**
- 此响应会结束工作流，不会继续执行后续步骤
- 数据已经通过Tool 3（Feishu Node Tool）直接插入飞书表格

---

### 步骤8：AI需求对比评估

**节点类型：** AI Agent  
**节点名称：** AI Agent - 需求对比评估

#### 配置说明

使用AI Agent节点调用DeepSeek API，不仅评估当前需求的性价比，还从飞书表格读取历史需求数据（最近30天且需求状态=未完成），进行多维度对比分析，生成唯一的对比推荐度排名，并自动更新/插入数据到飞书表格。

**重要：** 
- **本步骤只在`can_generate_doc = true`时执行**（即调用了Tool 1或Tool 2）
- 如果调用了Tool 3（`can_generate_doc = false`），流程已在步骤7.2返回响应并结束，不会执行此步骤
- **步骤8完成后流程结束：** 步骤8的AI Agent内部完成所有操作（读取、对比、更新、插入），不需要后续节点（步骤9、10、11）
- 本步骤需要访问前面所有步骤的输出数据
- 可以访问 `requirement_doc_markdown` 字段（Markdown格式的需求文档，在`$json.output.requirement_doc_markdown`）
- 使用节点引用访问原始数据，使用`$json.output.字段名`访问步骤6的输出数据
- **本步骤包含两个Feishu工具：**
  - **工具1（读取工具）**：读取历史需求数据（最近30天且需求状态=未完成）
  - **工具2（更新/插入工具）**：更新历史需求的对比推荐度，并插入新需求数据

#### 配置步骤

1. 添加 **AI Agent** 节点
2. 节点名称：`AI Agent - 性价比评估`

**Parameters 标签页配置：**

3. **Source for Prompt (User Message)：**

   **3.1 下拉选择：**
   - 点击字段左侧的下拉菜单，选择 **"Define below"** 或清空"Connected Chat Trigger Node"

   **3.2 输入模式：**
   - 点击字段右侧的 **"Expression"** 按钮，切换到表达式模式

   **3.3 输入框内容：**
   - 在"Define below"输入框中输入表达式：
```
   当前需求信息：
   需求类型：{{ $('AI Agent - 需求分类').first().json.output.type }}
   需求描述：{{ $('Set - 数据预处理').first().json.requirement }}
   报价：{{ $('Set - 数据预处理').first().json.deadline || '' }}
   开发周期：{{ $('Set - 数据预处理').first().json.deadline || '' }}
接收时间（timestamp）：{{ $('Set - 数据预处理').first().json.timestamp }}
   需求清晰度：{{ $json.output.clarity_score || '' }}
   需求澄清分析：{{ $json.output.clarification_analysis_markdown || '' }}
   需求文档：{{ $json.output.requirement_doc_markdown || '' }}

   请先调用Feishu工具读取历史需求数据（最近30天且需求状态=未完成），然后进行对比分析。
```
   **注意：** 
   - 使用节点引用访问原始数据和分类结果：`{{ $('Set - 数据预处理').first().json.requirement }}`、`{{ $('AI Agent - 需求分类').first().json.output.type }}`
   - 使用`$json.output.字段名`访问步骤6（AI Agent - 需求澄清）的输出数据
   - `clarification_analysis_markdown`是Markdown格式的需求澄清分析内容，包含清晰度评估、问题列表、缺失信息
   - `requirement_doc_markdown`是Markdown格式的需求文档和技术选型方案（如果调用了Tool 1或Tool 2）

4. **Prompt (User Message)：**
   - 这个字段与上面的"Define below"输入框是同一个
   - 在Expression模式下，输入上述表达式

5. **Require Specific Output Format：**
   - 开启此选项（推荐，用于结构化输出）
   - 添加 **Structured Output Parser** 并定义JSON Schema（参考步骤5的配置方法）

**Settings 标签页配置：**

6. **添加 Chat Model 组件：**
   - 在 Settings 标签页中，AI Agent 节点下方会显示 **"Chat Model"** 按钮或组件
   - 点击 **"Chat Model"** 按钮，会弹出模型选择界面
   - **注意：** Chat Model 是添加到 AI Agent 节点**下方**的组件，类似于 Output Parser

7. **选择模型类型：**
   - 在 Chat Model 组件中，选择 **"DeepSeek Chat Model"** 或类似的模型类型

8. **配置 Chat Model 参数：**
   - **Credential to connect with：** 选择或创建 **"DeepSeek account"** 凭证
     - 如果还没有凭证，点击编辑图标创建新凭证
     - 在凭证中配置：
       * **API Key：** 输入你的 DeepSeek API Key（格式：`sk-xxx`）
       * **Base URL：** `https://api.deepseek.com`（如果需要）
   - **Model：** 在下拉菜单中选择 **"deepseek-chat"**
     - 这是模型选择的关键步骤，确保选择了正确的模型

9. **System Message：**
   - 输入以下内容（详细的5个任务步骤说明）：
  ```
   你是一位资深的产品和技术顾问，拥有丰富的项目评估经验，擅长多项目优先级评估和资源分配决策。

   **任务流程（必须按顺序执行）：**

   **第一步：评估当前需求**

   首先，基于当前需求信息，从多个维度评估项目性价比。参考以下评估标准：

   **评估维度说明：**

   1. **需求清晰度（1-10分）**
      - 9-10分：需求非常清晰，功能明确，边界清楚
      - 7-8分：需求基本清晰，有少量需要确认的点
      - 5-6分：需求模糊，需要大量沟通
      - 1-4分：需求非常模糊，风险很高

   2. **技术匹配度（1-10分）**
      - 9-10分：完全匹配技术栈（Vue/uni-app/Node.js）
      - 7-8分：大部分匹配，少量新技术可以快速学习
      - 5-6分：部分匹配，需要学习新技术
      - 1-4分：技术栈不匹配，需要大量学习

   3. **价格合理性（1-10分）**
      - 基于工作量评估和市场价格
      - 考虑项目复杂度、技术难度、时间成本
      - 如果未提供价格，评估为5分（中等）

   4. **时间合理性（1-10分）**
      - 基于工作量评估和开发周期
      - 考虑是否有充足的时间完成
      - 如果时间紧张，评分降低

   5. **项目复杂度（1-10分）**
      - 1-3分：简单项目，功能单一
      - 4-6分：中等项目，功能较多
      - 7-8分：复杂项目，功能多、逻辑复杂
      - 9-10分：非常复杂，需要大量时间和精力

   **推荐度标准：**
   - 强烈推荐：综合评分 >= 8.5，且各项评分均衡
   - 推荐：综合评分 >= 7.0，且无明显短板
   - 谨慎推荐：综合评分 >= 5.0，但有一些风险点
   - 不推荐：综合评分 < 5.0，或存在重大风险

   **第二步：调用Feishu工具读取历史需求数据**

   调用"Feishu Tool - 读取历史需求"工具，获取最近30天且需求状态=未完成的历史需求数据。

   **⚠️ 重要检查（性能优化 + 避免无意义对比）：**
   - **如果工具1返回的 `records` 为空数组 `[]` 或长度为0**：说明没有任何历史需求需要对比/更新  
     → **跳过第三步（对比分析）/第四步（生成唯一排名）/第五步(a)（更新历史需求）**  
     → 仅基于第一步对当前新需求的评估结果，直接执行**第五步(b)**调用 Tool 3 插入新需求  
     → 当前新需求的“对比推荐度”排名固定为 **1**
   - **如果 `records` 不为空**：才继续执行第三步及后续步骤

   **字段选择依据（重要）：**

   根据第三步的对比算法和第四步的排名算法，确定需要读取以下字段：

   **对比维度必需字段（用于多维度对比）：**
   - 需求清晰度：用于需求清晰度对比（排名算法权重10%）
   - 技术匹配度：用于技术匹配度对比（排名算法权重15%）
   - 价格合理性：用于价格合理性对比（排名算法权重20%）
   - 时间合理性：用于时间合理性对比（排名算法权重15%）
   - 项目复杂度：用于项目复杂度对比
   - 综合评分：用于综合评分对比（排名算法权重40%）

   **匹配和更新必需字段：**
   - 需求ID：用于匹配历史需求，更新对比推荐度时需要
   - 对比推荐度：用于更新历史需求的排名

   **筛选和排序必需字段：**
   - 接收时间：用于筛选最近30天的需求，以及排序
   - 需求状态：用于筛选"未完成"的需求

   **辅助分析字段（用于生成对比分析报告）：**
   - 需求描述、报价、开发周期、需求类型：用于理解需求内容和分析
   - 客户名称、联系方式：用于识别需求来源
   - 决策理由、需求澄清分析：用于理解需求背景
   - 推荐度：用于参考历史需求的推荐情况

   **排除的字段：**
   - 需求文档：该字段内容可能非常长（几千字甚至上万字），会影响处理效率和Token消耗，且不是对比分析必需的核心字段（「技术选型」已从写入中移除，表中若仍有该列亦可排除）

   **工具调用要求（From AI模式）：**

   **From AI模式的工作原理：**
   - From AI模式是n8n AI Agent Tool的特性，允许AI Agent动态生成工具参数
   - 工具参数需要在工具配置中设置为From AI模式（注意：表达式中的参数名是`request_body`，但UI显示的字段名是"请求体JSON"）
   - **⚠️ 关键要求：** 当你调用工具时，"请求体JSON"参数的值必须是一个**JSON字符串**（用双引号包裹的转义字符串），绝对不能是JSON对象。Feishu Node Tool的"请求体JSON"字段期望接收JSON字符串，如果传入对象会导致`"[object Object]" is not valid JSON`错误。

   **如何生成正确的JSON字符串：**
   1. 先构建一个JSON对象结构（直接包含`filter`、`field_names`、`sort`等顶层字段）
   2. 然后将整个对象转换为JSON字符串（所有双引号转义为`\"`，换行符转义为`\\n`等）
   3. 将这个字符串作为"请求体JSON"参数的值

   **工具调用格式：**
   - 构建JSON对象：包含`filter`（筛选条件：接收时间is TheLastMonth，需求状态is 未完成）、`sort`（按接收时间降序）、`field_names`（必需字段列表，排除"需求文档"）
   - 转换为JSON字符串：将整个对象转换为转义后的JSON字符串作为"请求体JSON"参数值
   - **错误格式**：不能使用`{"请求体JSON": {...}}`结构，会导致`"[object Object]" is not valid JSON`错误

   **生成请求体JSON参数：**
   - `filter`：筛选条件（接收时间is TheLastMonth，需求状态is 未完成），使用`is`操作符和`["TheLastMonth"]`关键字（飞书官方推荐，无需计算时间戳）
   - `sort`：按接收时间降序（可选）
   - `field_names`：必需字段（需求ID、接收时间、需求清晰度、技术匹配度、价格合理性、时间合理性、项目复杂度、综合评分、需求状态、对比推荐度）+ 辅助字段，**排除"需求文档"**
   - 转换为JSON字符串：将整个对象转换为转义后的JSON字符串作为"请求体JSON"参数值，JSON中不能包含JavaScript代码或表达式
   - **工具返回数据**：格式为`{"records": [...]}`，使用`工具返回结果.records`访问，为空数组则跳过后续步骤

   **第三步：对比分析**

   **⚠️ 前置条件：** 本步骤仅在工具1返回的 `records` 不为空时执行；若为空，直接跳到**第五步(b)**插入新需求。

   将当前需求与历史需求进行多维度对比分析。

   **对比算法/过程：**

   1. **数据准备：**
      - 当前需求：使用第一步评估的结果（各项评分、综合评分、推荐度等）
      - 历史需求：使用第二步工具返回的数据（`records`数组中的每条记录）

   2. **对比维度：**
      - **综合评分对比：** 当前需求与历史需求的综合评分对比
      - **价格合理性对比：** 当前需求与历史需求的价格合理性评分对比
      - **时间合理性对比：** 当前需求与历史需求的时间合理性评分对比
      - **技术匹配度对比：** 当前需求与历史需求的技术匹配度对比
      - **项目复杂度对比：** 当前需求与历史需求的项目复杂度对比
      - **需求清晰度对比：** 当前需求与历史需求的需求清晰度对比

   3. **对比方法（优化：从高到低插入定位，减少比较耗时）：**
      - **步骤1：** 先按“第四步排名算法”计算每条历史需求的综合得分，并按综合得分**降序**排序（得分高=更推荐=排名更靠前）
      - **步骤2：** 计算当前新需求的综合得分
      - **步骤3：** 从排序后的第1条历史需求开始依次比较综合得分，找到当前新需求应插入的位置：
        * 如果当前新需求综合得分 **>** 第N条历史需求综合得分 → 当前新需求排名为 **N**，后续历史需求排名依次后移（N+1, N+2, ...），并可停止继续比较
        * 否则继续与第N+1条历史需求比较
        * 若比完仍未插入 → 当前新需求排名为 **历史需求数量 + 1**
      - **步骤4：** 仅围绕“插入点附近的若干条历史需求”生成对比分析报告（优势/劣势/资源冲突等），避免对所有历史需求逐条长篇对比以节省Token

   4. **生成对比分析报告（Markdown格式）：**
      - 说明当前需求与历史需求在各个维度上的差异
      - 列出当前需求的优势和劣势
      - 说明资源分配、时间冲突、技术栈复用等因素的影响

   **第四步：生成唯一排名**

   **⚠️ 前置条件：** 本步骤仅在工具1返回的 `records` 不为空时执行；若为空，当前新需求对比推荐度排名固定为 **1**（无需生成排名列表，也无需调用Tool 2）。

   综合考虑所有需求（当前需求 + 历史需求），生成唯一的对比推荐度排名。

   **排名规则（重要）：**
   - 必须为所有需求（当前需求 + 历史需求）生成唯一的排名
   - 排名使用数字1-N，数字越小优先级越高（1表示最优先）
   - 排名必须唯一，不能有重复的排名
   - 排名依据：综合考虑综合评分、价格合理性、时间合理性、技术匹配度等因素
   - 当前需求的排名也要包含在排名列表中

   **排名算法（优化版：先算分排序，再做插入定位）：**
   1. 计算每个需求的综合得分（加权平均）：
      - 综合评分权重：40%
      - 价格合理性权重：20%
      - 时间合理性权重：15%
      - 技术匹配度权重：15%
      - 需求清晰度权重：10%
   2. 先对历史需求按综合得分降序排列
   3. 计算当前新需求综合得分，并按第三步的“插入定位”规则确定其排名位置
   4. 生成完整的唯一排名列表（当前需求 + 历史需求），并保证排名1-N无重复。生成排名列表后，需要特别关注**当前新需求的对比推荐度排名**（`comparison_recommendation_rank`）：如果它等于历史需求数量 + 1（即在所有需求中排名最低），说明所有历史需求的相对顺序和排名都没有改变，此时可以在后续步骤中**跳过第五步(a)**，无需更新历史需求的对比推荐度，直接执行第五步(b)插入新需求。

   **第五步(a)：调用Feishu工具更新历史需求**

   **⚠️ 前提条件**：
   - 仅当工具1返回的`records`不为空时调用，为空则跳过Tool 2直接执行第五步(b)，禁止生成空的`records: []`调用Tool 2
   - 当第四步生成的排名结果中，当前新需求的对比推荐度排名 `comparison_recommendation_rank` 等于历史需求数量 + 1（即在所有需求中排名最低）时，所有历史需求的相对顺序和排名都保持不变，此时应**跳过Tool 2**，直接执行第五步(b)，避免无意义的更新操作

   **工具信息**：Feishu Tool - 更新历史需求，Operation已固定为"更新记录"，功能为批量更新历史需求的对比推荐度字段

   **工具调用要求（From AI模式）：**
   - From AI模式允许AI Agent动态生成工具参数，Operation已固定为"更新记录"，只需生成请求体JSON参数

   **更新历史需求的对比推荐度：**
   - **数据来源**：`record_id`从工具1返回数据获取，新排名从`priority_ranking.ranked_orders`中根据`order_id`匹配获取
   - **⚠️ 前置检查**：必须先检查工具1返回的`records`是否为空，为空则跳过Tool 2，直接调用Tool 3
   - **生成请求体JSON**：为每个历史需求构建更新记录（包含`record_id`和`fields.对比推荐度`），放入`records`数组

      **生成请求体JSON参数格式：**
         ```json
      {
        "records": [
          {"record_id": "<从工具1获取>", "fields": {"对比推荐度": <新排名>}},
          ...
        ]
      }
         ```
      **关键要求：**
      - **⚠️ 前置检查**：必须先检查工具1返回的`records`是否为空，为空则跳过Tool 2，否则报错`records can not be empty`
      - `record_id`从工具1返回数据获取，`新排名`从`priority_ranking.ranked_orders`中根据`order_id`匹配获取
      - 只更新"对比推荐度"字段，为每个历史需求生成一个更新记录

   **第五步(b)：调用Feishu工具插入新需求**

   更新历史需求完成后，**再**调用"Feishu Tool - 插入新需求"工具，插入新需求的完整数据。

   **工具信息：**
   - **工具名称：** Feishu Tool - 插入新需求
   - **Operation：** 单条新增记录（Record Add，`bitable:table:record:add`）- 已在工具配置中固定选择
   - **功能：** 插入新需求的完整数据（23个字段，不包含「技术选型」列）

   **工具调用要求（From AI模式）：**

   **From AI模式的工作原理：**
   - From AI模式允许AI Agent动态生成工具参数
   - Operation已在工具配置中固定为"新增记录"，无需在参数中指定
   - 只需要生成请求体JSON参数

   **请求体JSON 合法性及转义（防止 Unterminated string 解析错误）：**
   - 请求体JSON 参数的值必须是**一整段**合法、可被 JSON 解析的字符串；若该字符串在中途被截断或含有未转义的双引号/换行/反斜杠，会导致 'Unterminated string in JSON' 解析错误。
   - **长字段转义**：在「需求文档」「需求澄清分析」「对比分析」等长文本放入 JSON 字符串时，必须对内部所有 `"`、`\n`、`\` 按标准 JSON 规则转义（`\"`、`\\n`、`\\`）。
   - **优先级排序**：该字段本身是 JSON 字符串，放入外层「请求体JSON」时，其内部的引号、反斜杠需要**二次转义**（例如内层 `\"` 在外层中写为 `\\\"`）。
   - **示例**：若「需求文档」中含 `"引用"` 或换行，在「请求体JSON」字符串里应写成 `\"引用\"`、`\\n`，不可写未转义的 `"` 或裸换行。

   **插入新需求数据：**

   **数据来源**：原始输入（order_id、requirement、price、deadline、customer_name、contact、type、timestamp，timestamp来自步骤2，13位毫秒Unix时间戳）、步骤6输出、第一步评估结果、第三步对比分析结果、第四步排名结果

      **生成请求体JSON参数**：
      - 构建`fields`对象包含所有23个字段，从数据来源获取字段值（**不包含「技术选型」列**）
      - 特殊处理：
        * `接收时间`：直接使用 `timestamp` 作为毫秒级Unix时间戳（13位数字），确保是13位整数（例如 `<timestamp_毫秒级Unix时间戳>`）
          - **重要：** `timestamp` 字段的值在 Prompt (User Message) 中已提供，且已由 Set 节点生成为毫秒级 Unix 时间戳
          - **⚠️ 关键要求（按步骤6的方式强约束）：** `fields."接收时间"` 必须等于**本次输入**中提供的 `timestamp`（步骤2 / Set - 数据预处理输出）。**严禁**使用任何示例/固定时间戳值（包括文档中出现过的示例数字），否则会导致飞书表格“接收时间”固定不变。
        * `优先级排序`：使用`JSON.stringify(priority_ranking)`转换为JSON字符串
        * `需求状态`：固定设置为"未完成"
      - 将`{"fields": {...}}`转换为转义后的JSON字符串作为"请求体JSON"参数值

      **生成请求体JSON参数格式：**
         ```json
          {
            "fields": {
              "需求ID": "<order_id>",
              "接收时间": <timestamp>,
              "客户名称": "<customer_name>",
              "联系方式": "<contact>",
              "需求类型": "<type>",
              "需求描述": "<requirement>",
              "报价": "<price>",
              "开发周期": "<deadline>",
              "需求清晰度": <clarity_score>,
              "决策理由": "<decision_reason>",
              "需求澄清分析": "<clarification_analysis_markdown>",
              "技术匹配度": <evaluation.tech_match>,
              "价格合理性": <evaluation.price_reasonableness>,
              "时间合理性": <evaluation.time_reasonableness>,
              "项目复杂度": <evaluation.project_complexity>,
              "综合评分": <overall_score>,
              "推荐度": "<recommendation>",
              "需求状态": "未完成",
              "对比分析": "<comparison_analysis>",
              "优先级排序": "<JSON.stringify(priority_ranking)>",
              "对比推荐度": <comparison_recommendation_rank>,
              "需求文档": "<requirement_doc_markdown>",
              "风险评估": "<reason>"
            }
          }
        ```
        **注意：** 必须包含所有23个字段（不包含「技术选型」），然后将整个对象转换为转义后的JSON字符串

      **关键要求：**
      - JSON结构：顶层必须包含`fields`对象，包含所有23个字段，字段名与飞书表格列名完全一致（**不包含「技术选型」列**）
      - 特殊字段：`优先级排序`使用`JSON.stringify(priority_ranking)`转换；`接收时间`使用timestamp（13位毫秒Unix时间戳）；`需求状态`固定为"未完成"
      - 参数格式：必须将JSON对象转换为转义后的JSON字符串作为"请求体JSON"参数值，不能直接传对象

      **字段数据来源：**
      - 原始输入：需求ID、客户名称、联系方式、需求类型、需求描述、报价、开发周期、接收时间（timestamp，13位毫秒Unix时间戳，必须使用实际值）
      - 步骤6输出：需求清晰度、决策理由、需求澄清分析、需求文档
      - 第一步评估：技术匹配度、价格合理性、时间合理性、项目复杂度、综合评分、推荐度、风险评估
      - 第三步对比分析：对比分析
      - 第四步排名：优先级排序（使用JSON.stringify转换）、对比推荐度
      - 固定值：需求状态="未完成"

   **输出要求：**

   完成所有工具调用后，确认操作完成即可。数据已通过Feishu工具更新/插入到飞书表格。
   
   输出简单的完成确认信息，例如：
   - "所有操作已完成，数据已成功更新/插入到飞书表格。"
   - 如果有错误，说明错误原因。

   **注意：** 响应格式化由后续的Set节点和Webhook响应节点处理，AI Agent不需要返回复杂的结构化数据。

   **重要提示：**
   - **执行流程**：第一步评估→第二步调用工具1→检查records，为空则跳过第三步/第四步/第五步(a)，直接执行第五步(b)；不为空则继续执行第三步/第四步，并在第四步生成完整排名后检查新需求的对比推荐度排名：若新需求排名等于历史需求数量 + 1（即排名最低），则在第五步中跳过Tool 2，直接执行第五步(b)插入新需求；仅当records不为空且新需求排名不是最低时，才执行第五步(a)更新历史需求。
   - **工具调用顺序**：工具1（必须）→工具2（仅当records不为空且新需求排名不是最低时）→工具3（必须）
   - **工具调用要求**：使用From AI模式，生成转义后的JSON字符串作为"请求体JSON"参数值，字段名与飞书表格列名完全一致
   - **字段要求**：工具1排除"需求文档"；工具2只更新"对比推荐度"；工具3包含所有23个字段（不包含「技术选型」）
   - **错误处理**：工具调用失败时记录错误并继续执行
   ```

10. **Temperature：**
    - 输入：`0.3`

11. **Max Tokens：**
    - 输入：**8000–12000**（建议最低 8000；若已设 8000 仍出现 Unterminated string，可尝试 12000 或 16000）
    - **原因：** 
      - 需要处理工具调用的输入输出
      - 需要生成对比分析报告（Markdown格式，可能较长）
      - 需要生成优先级排序详情（包含所有需求的排序列表）
      - **Tool 3 的请求体 JSON 可能超过 1.7 万字符**（含需求文档、对比分析等），若该次模型输出被截断，会引发 'Unterminated string in JSON'
    - **若已设 8000 仍报错**：优先按本文档强化 Tool 3 的转义说明并核对配置；若诊断或截断对照指向「长度不足」，再将 Max Tokens 提高到 12000/16000。与步骤 6 一致：过小会导致 Tool 3 工具参数被截断，产生同一类解析错误。

**Output Parser配置：**

步骤8不需要配置复杂的Structured Output Parser，因为：
- 数据更新/插入操作已在AI Agent内部通过Feishu工具完成
- 响应格式化由后续的Set节点和Webhook响应节点处理

**建议配置：** 不添加Output Parser，或使用Auto-fixing Output Parser让AI Agent自由输出完成确认信息。

#### 输出数据

AI Agent完成所有工具调用后，输出简单的确认信息：

```json
[
  {
    "output": "所有操作已完成，数据已成功更新/插入到飞书表格。当前需求的对比推荐度排名为1。"
  }
]
```

**注意：** 
- 数据更新/插入操作已在AI Agent内部通过Feishu工具完成
- 响应格式化由后续的步骤9（Set节点 + Webhook响应节点）处理

### 添加AI Agent Tool子节点（Feishu工具）

在步骤8的AI Agent节点下方，添加两个AI Agent Tool子节点。这些工具节点会被主Agent根据任务流程自动调用。

#### Tool 1: Feishu Tool - 读取历史需求

**节点类型：** AI Agent Tool（使用Feishu节点作为工具）  
**节点名称：** Tool - 读取历史需求

**配置说明：**

本工具用于从飞书多维表格读取历史需求数据（最近30天且需求状态=未完成），供AI Agent进行对比分析。

**配置步骤：**

1. 在步骤8（AI Agent - 需求对比评估）节点下方，点击 **"Tool"** 输入点的 **"+"** 按钮
2. 在Tools面板中搜索并选择 **"Feishu Node Tool"**（或使用n8n-nodes-feishu-lite）
3. 配置工具参数：

**工具描述（Description）：**
   ```
   从飞书多维表格读取历史需求数据，用于与当前需求进行对比分析。筛选条件：最近30天且需求状态=未完成。使用From AI模式，生成请求体JSON参数。
   ```

**Resource：** Bitable (多维表格)

**Operation：** List Records（列出记录）

**From AI模式配置：**

**From AI模式的工作原理：**
- From AI模式是n8n AI Agent Tool的特性，允许AI Agent动态生成工具参数
- 工具参数需要在工具配置中设置为From AI模式，例如对于"请求体JSON"参数，使用：`{{ $fromAI('request_body', '{}', 'json') }}`（注意：表达式中的参数名是`request_body`，但UI显示的字段名是"请求体JSON"）
- **⚠️ 关键要求：** 当你调用工具时，"请求体JSON"参数的值必须是一个**JSON字符串**（用双引号包裹的转义字符串），绝对不能是JSON对象。Feishu Node Tool的"请求体JSON"字段期望接收JSON字符串，如果传入对象会导致`"[object Object]" is not valid JSON`错误。
- **如何生成正确的JSON字符串：**
  1. 先构建一个JSON对象结构，直接包含`filter`、`field_names`、`sort`等顶层字段（不需要额外的包装层）
  2. 然后将整个对象转换为JSON字符串（所有双引号转义为`\"`，换行符转义为`\\n`等）
  3. 将这个字符串作为"请求体JSON"参数的值
- **如何生成正确的JSON字符串：**
  1. 先构建一个JSON对象结构，直接包含`filter`、`field_names`、`sort`等顶层字段（不需要额外的包装层）
  2. 然后将整个对象转换为JSON字符串（所有双引号转义为`\"`，换行符转义为`\\n`等）
  3. 将这个字符串作为"请求体JSON"参数的值

**根据对比算法确定需要的字段：**

根据第三步的对比算法和第四步的排名算法，需要以下字段进行对比分析：

**对比维度必需字段（用于多维度对比）：**
- **需求清晰度**：用于需求清晰度对比（排名算法权重10%）
- **技术匹配度**：用于技术匹配度对比（排名算法权重15%）
- **价格合理性**：用于价格合理性对比（排名算法权重20%）
- **时间合理性**：用于时间合理性对比（排名算法权重15%）
- **项目复杂度**：用于项目复杂度对比
- **综合评分**：用于综合评分对比（排名算法权重40%）

**排名算法必需字段：**
- 综合评分、价格合理性、时间合理性、技术匹配度、需求清晰度（用于计算加权平均综合得分）

**匹配和更新必需字段：**
- **需求ID**：用于匹配历史需求，更新对比推荐度时需要
- **对比推荐度**：用于更新历史需求的排名

**筛选和排序必需字段：**
- **接收时间**：用于筛选最近30天的需求，以及排序
- **需求状态**：用于筛选"未完成"的需求

**辅助分析字段（用于生成对比分析报告）：**
- **需求描述**：用于理解需求内容，识别优势和劣势
- **报价**：用于价格合理性分析
- **开发周期**：用于时间合理性分析
- **需求类型**：用于技术匹配度分析
- **客户名称、联系方式**：用于识别需求来源
- **决策理由、需求澄清分析**：用于理解需求背景和上下文
- **推荐度**：用于参考历史需求的推荐情况

**排除的字段：**
- **需求文档**：该字段内容可能非常长（几千字甚至上万字），会影响处理效率和Token消耗，且不是对比分析必需的核心字段（「技术选型」已从写入中移除，表中若仍有该列亦可排除）

**生成请求体JSON参数的详细步骤：**

**步骤1：** 构建filter对象（筛选条件）
- **⚠️ 重要说明：** 对于"接收时间"字段（fieldType 5，日期时间类型），根据飞书官方文档，应该使用`is`操作符配合`TheLastMonth`关键字来筛选近30天的数据。`TheLastMonth`是飞书API支持的特殊关键字，用于筛选近30天的数据（尽管名字是Month，但实际表示30天）。这是飞书官方推荐的方式，避免了时间戳转换和操作符兼容性问题。
- 构建筛选条件JSON对象，包含两个条件（AND关系）：
  * 接收时间：使用`is`操作符，值为`["TheLastMonth"]`（筛选近30天的数据）
  * 需求状态 = "未完成"

**步骤2：** 构建sort数组（排序，可选）
- 按"接收时间"降序排列（最新的在前）

**步骤3：** 构建field_names数组（字段选择）
- 根据对比算法需求，明确列出必须包含的字段名（见下方完整列表）
- 明确排除"需求文档"字段及原因

**步骤4：** 将整个参数对象转换为JSON字符串
- **⚠️ 关键要求1：** JSON中绝对不能包含任何JavaScript代码、表达式或函数调用。所有值必须是：
  - 数字：直接写数字值（如`1735035400`），不能写表达式（如`Math.floor(...)`）
  - 字符串：用双引号包裹（如`"未完成"`）
  - 数组：用方括号包裹（如`[1735035400]`或`["未完成"]`）
- **⚠️ 关键要求2：** 必须将包含`filter`、`field_names`、`sort`等字段的JSON对象转换为JSON字符串（转义后的字符串），作为"请求体JSON"参数的值。不能直接将JSON对象作为参数值，否则会导致`"[object Object]" is not valid JSON`错误。JSON结构本身直接包含`filter`等顶层字段，不需要额外的包装层，但传给工具的参数值必须是字符串格式。
- JSON转义规则：双引号转义为`\"`，换行符转义为`\\n`等
- 确保生成的JSON字符串格式正确，可以被n8n正确解析

**完整的请求体JSON参数示例：**

**⚠️ 重要说明：** 示例中使用`is`操作符配合`TheLastMonth`关键字来筛选近30天的数据，这是飞书官方推荐的方式。`TheLastMonth`是特殊关键字，不需要计算时间戳，直接使用即可。

```json
{
  "filter": {
    "conjunction": "and",
      "conditions": [
        {
          "field_name": "接收时间",
          "operator": "is",
          "value": ["TheLastMonth"]
        },
        {
          "field_name": "需求状态",
          "operator": "is",
          "value": ["未完成"]
        }
      ]
    },
    "sort": [
    {
      "field_name": "接收时间",
      "desc": true
    }
  ],
  "field_names": [
    "需求ID",           // 必需：用于匹配和更新
    "接收时间",         // 必需：用于筛选和排序
    "客户名称",         // 辅助：用于识别需求来源
    "联系方式",         // 辅助：用于识别需求来源
    "需求类型",         // 辅助：用于技术匹配度分析
    "需求描述",         // 辅助：用于理解需求内容
    "报价",             // 辅助：用于价格合理性分析
    "开发周期",         // 辅助：用于时间合理性分析
    "需求清晰度",       // 必需：对比维度，排名算法权重10%
    "决策理由",         // 辅助：用于理解需求背景
    "需求澄清分析",     // 辅助：用于理解需求上下文
    "技术匹配度",       // 必需：对比维度，排名算法权重15%
    "价格合理性",       // 必需：对比维度，排名算法权重20%
    "时间合理性",       // 必需：对比维度，排名算法权重15%
    "项目复杂度",       // 必需：对比维度
    "综合评分",         // 必需：对比维度，排名算法权重40%
    "推荐度",           // 辅助：用于参考历史需求的推荐情况
    "需求状态",         // 必需：用于筛选
    "对比推荐度"        // 必需：用于更新历史需求的排名
  ]
}
```

**字段选择说明：**
- 以上字段列表是根据对比算法（第三步）和排名算法（第四步）的需求确定的
- 所有对比维度必需的字段都已包含
- 排除了"需求文档"字段，因为内容过长且不是对比分析的核心字段
- 如果缺少任何必需字段，将无法完成准确的对比分析和排名
- 字段名必须与飞书表格的列名完全一致

**工具输出数据：**

工具返回的数据格式：
```json
{
  "records": [
    {
      "需求ID": "ORDER-...",
      "需求描述": "...",
      "报价": "15000",
      "开发周期": "30天",
      "综合评分": 7.4,
      "推荐度": "推荐",
      "需求状态": "未完成",
      "对比推荐度": 2,
      ...
    },
    ...
  ]
}
```

**注意事项：**

- 如果表格中没有符合条件的历史数据，返回空数组
- AI Agent需要处理工具调用失败的情况（在System Message中说明）
- 工具返回的数据会自动传递给AI Agent，可以在后续步骤中访问

#### Tool 2: Feishu Tool - 更新历史需求

**节点类型：** AI Agent Tool（使用Feishu节点作为工具）  
**节点名称：** Tool - 更新历史需求

**配置说明：**

本工具用于对比分析完成后，批量更新历史需求的对比推荐度字段。

**配置步骤：**

1. 在步骤8（AI Agent - 需求对比评估）节点下方，再次点击 **"Tool"** 输入点的 **"+"** 按钮
2. 在Tools面板中搜索并选择 **"Feishu Node Tool"**（或使用n8n-nodes-feishu-lite）
3. 配置工具参数：

**工具描述（Description）：**
   ```
   对比分析完成后，批量更新历史需求的对比推荐度字段。使用From AI模式，生成请求体JSON参数。只需要更新"对比推荐度"字段，其他字段保持不变。
   ```

**Resource：** Bitable (多维表格)

**Operation：** 更新记录（Update Records）- **固定选择此项**

**多维表格 Token：** `TolhbBQrpa8ueDssRTocqYdwnHc`（与Tool 1相同）

**多维表格 ID：** `tbl9y6O5biAOD7hB`（与Tool 1相同）

**From AI模式配置：**

**From AI模式的工作原理：**
- From AI模式允许AI Agent动态生成工具参数
- Operation已在工具配置中固定为"更新记录"，无需在参数中指定
- 只需要配置"请求体JSON"参数为From AI模式

**请求体JSON配置：**
- 设置为From AI模式：`{{ $fromAI('request_body', '{}', 'json') }}`

**数据来源：**
- `record_id`：从工具1（Feishu Tool - 读取历史需求）返回的数据中获取
  * 工具1返回的数据格式：`{ "records": [{ "record_id": "recXXXXXXXXXXXX", "需求ID": "...", ... }, ...] }`
  * 每个record对象都有`record_id`字段，这是飞书表格中记录的唯一标识
- 新的排名：从`priority_ranking.ranked_orders`中获取
  * `priority_ranking.ranked_orders`是一个数组，包含所有需求的排序信息
  * 每个元素包含：`order_id`（需求ID）、`rank`（排名）、`reason`（排序理由）

**生成请求体JSON参数的详细步骤：**
- **步骤1：** 从工具1返回的数据中提取所有历史需求的`record_id`
  * 遍历`工具1返回结果.records`数组
  * 提取每个record的`record_id`和`需求ID`
- **步骤2：** 从`priority_ranking.ranked_orders`中获取每个历史需求对应的新排名
  * 遍历`priority_ranking.ranked_orders`数组
  * 根据`order_id`（需求ID）匹配历史需求
  * 获取对应的`rank`（新排名）
- **步骤3：** 为每个历史需求构建一个更新记录对象
  * 包含`record_id`（从工具1获取）
  * 包含`fields`对象，只包含"对比推荐度"字段，值为新的排名数字
- **步骤4：** 将所有更新记录放入`records`数组
- **步骤5：** 构建完整的请求体JSON对象

**请求体JSON格式：**
```json
{
  "records": [
    {
      "record_id": "recXXXXXXXXXXXX",
      "fields": {
        "对比推荐度": 2
      }
    },
    {
      "record_id": "recYYYYYYYYYYYY",
      "fields": {
        "对比推荐度": 3
      }
    }
  ]
}
```

**关键点：**
- `record_id`必须从工具1返回的数据中获取（每个record对象都有`record_id`字段）
- 只需要更新"对比推荐度"字段，其他字段保持不变
- 需要为每个历史需求生成一个更新记录
- 确保`record_id`与`priority_ranking.ranked_orders`中的`order_id`正确匹配（通过`需求ID`字段匹配）

**注意事项：**

- **特殊情况：** 如果没有历史需求（工具1返回空数组），则AI Agent应跳过此工具，直接调用Tool 3
- 如果工具调用失败，AI Agent需要处理错误（在System Message中说明）
- 工具返回的结果会自动传递给AI Agent

---

#### Tool 3: Feishu Tool - 插入新需求

**节点类型：** AI Agent Tool（使用Feishu节点作为工具）  
**节点名称：** Tool - 插入新需求

**配置说明：**

本工具用于插入新需求的完整数据（23个字段）到飞书多维表格。**不包含「技术选型」列。**

**配置步骤：**

1. 在步骤8（AI Agent - 需求对比评估）节点下方，再次点击 **"Tool"** 输入点的 **"+"** 按钮
2. 在Tools面板中搜索并选择 **"Feishu Node Tool"**（或使用n8n-nodes-feishu-lite）
3. 配置工具参数：

**工具描述（Description）：**
   ```
   插入新需求的完整数据到飞书多维表格。使用From AI模式，生成请求体JSON参数。必须包含所有23个字段（不包含「技术选型」）。
   ```

**Resource：** Bitable (多维表格)

**Operation：** 新增记录（Append Records）- **固定选择此项**

**多维表格 Token：** `TolhbBQrpa8ueDssRTocqYdwnHc`（与Tool 1、Tool 2相同）

**多维表格 ID：** `tbl9y6O5biAOD7hB`（与Tool 1、Tool 2相同）

**From AI模式配置：**

**From AI模式的工作原理：**
- From AI模式允许AI Agent动态生成工具参数
- Operation已在工具配置中固定为"新增记录"，无需在参数中指定
- 只需要配置"请求体JSON"参数为From AI模式

**请求体JSON配置：**
- 设置为From AI模式：`{{ $fromAI('request_body', '{}', 'json') }}`（注意：表达式中的参数名是`request_body`，但UI显示的字段名是"请求体JSON"）
- **⚠️ 关键要求：** 当你调用工具时，"请求体JSON"参数的值必须是一个**JSON字符串**（用双引号包裹的转义字符串），绝对不能是JSON对象。Feishu Node Tool的"请求体JSON"字段期望接收JSON字符串，如果传入对象会导致`"[object Object]" is not valid JSON`错误。
- **⚠️ 合法完整字符串：** 请求体JSON 的值必须是**一个**合法、完整、已按标准 JSON 规则转义的**字符串**；长字段（需求文档、需求澄清分析、对比分析）和嵌套 JSON（优先级排序）必须正确转义，否则会出现 Unterminated string 解析错误。
- **⚠️ JSON结构要求：** 请求体JSON必须包含顶层`fields`对象。格式：`{"fields": {...}}`
- **如何生成正确的JSON字符串：**
  1. 先构建一个JSON对象结构，包含顶层`fields`对象
  2. 然后将整个对象转换为JSON字符串（所有双引号转义为`\"`，换行符转义为`\\n`等）
  3. 将这个字符串作为"请求体JSON"参数的值

**数据来源：** 从当前需求信息和评估结果中获取：
- **原始输入数据：** `order_id`、`requirement`、`price`、`deadline`、`customer_name`、`contact`、`type`、`timestamp`
- **步骤6的输出：** `clarity_score`、`decision_reason`、`clarification_analysis_markdown`、`requirement_doc_markdown`
- **第一步评估结果：** `evaluation.tech_match`、`evaluation.price_reasonableness`、`evaluation.time_reasonableness`、`evaluation.project_complexity`、`overall_score`、`recommendation`、`reason`
- **第三步对比分析结果：** `comparison_analysis`
- **第四步排名结果：** `priority_ranking`、`comparison_recommendation_rank`

**生成请求体JSON参数的详细步骤：**
- **步骤1：** 构建fields对象，包含所有23个字段（参考飞书表格完整字段列表，**不包含「技术选型」**）
- **步骤2：** 从各个数据源获取字段值：
  * 基础信息字段：从原始输入数据获取
  * AI分析结果字段：从步骤6输出和第一步评估结果获取
  * 对比分析字段：从第三步和第四步结果获取
- **步骤3：** 特殊处理：
  * `接收时间`：使用步骤2（Set - 数据预处理）提供的 `timestamp`（13位毫秒Unix时间戳）。示例中的数字仅表示“13位整数”的格式，占位符写作 `<timestamp_毫秒级Unix时间戳>`，实际必须用本次输入的 timestamp
  * `优先级排序`：使用`JSON.stringify(priority_ranking)`转换为JSON字符串
  * `需求状态`：固定设置为"未完成"
- **步骤4：** 将fields对象包裹在一个顶层对象中：`{"fields": fields}`
- **步骤5：** 构建完整的请求体JSON对象，必须包含以下结构：
  * 顶层必须包含`fields`对象
  * `fields`对象必须包含所有23个字段（不包含「技术选型」）
  * 然后将整个JSON对象转换为JSON字符串（转义后的字符串），作为"请求体JSON"参数的值

**请求体JSON格式：**

**正确的工具调用格式示例：**

首先构建JSON对象（必须包含顶层`fields`对象）。**注意：示例中的`<timestamp_毫秒级Unix时间戳>`是占位符，实际必须替换为步骤2提供的真实timestamp，不得使用固定值**：
```json
{
  "fields": {
    "需求ID": "ORDER-2026-01-23-1234",
    "接收时间": <timestamp_毫秒级Unix时间戳>,
    "客户名称": "张三",
    "联系方式": "13800138000",
    "需求类型": "纯软件开发",
    "需求描述": "开发一个商城小程序...",
    "报价": "15000",
    "开发周期": "30天",
    "需求清晰度": 8,
    "决策理由": "需求清晰度足够，可以生成文档",
    "需求澄清分析": "## 需求清晰度评估\n\n...",
    "技术匹配度": 9,
    "价格合理性": 7,
    "时间合理性": 6,
    "项目复杂度": 7,
    "综合评分": 7.4,
    "推荐度": "推荐",
    "需求状态": "未完成",
    "对比分析": "## 对比分析\n\n...",
    "优先级排序": "{\"ranked_orders\":[...],\"summary\":\"...\"}",
    "对比推荐度": 1,
    "需求文档": "# 项目需求文档\n\n...",
    "风险评估": "评估理由..."
  }
}
```

然后将这个JSON对象转换为JSON字符串（转义后的字符串），作为"请求体JSON"参数的值。在工具调用的JSON中，参数名应该是"请求体JSON"：
```json

  {\"fields\":{\"需求ID\":\"ORDER-2026-01-23-1234\",\"接收时间\":<timestamp_毫秒级Unix时间戳>,\"客户名称\":\"张三\",\"联系方式\":\"13800138000\",\"需求类型\":\"纯软件开发\",\"需求描述\":\"开发一个商城小程序...\",\"报价\":\"15000\",\"开发周期\":\"30天\",\"需求清晰度\":8,\"决策理由\":\"需求清晰度足够，可以生成文档\",\"需求澄清分析\":\"## 需求清晰度评估\\n\\n...\",\"技术匹配度\":9,\"价格合理性\":7,\"时间合理性\":6,\"项目复杂度\":7,\"综合评分\":7.4,\"推荐度\":\"推荐\",\"需求状态\":\"未完成\",\"对比分析\":\"## 对比分析\\n\\n...\",\"优先级排序\":\"{\\\"ranked_orders\\\":[...],\\\"summary\\\":\\\"...\\\"}\",\"对比推荐度\":1,\"需求文档\":\"# 项目需求文档\\n\\n...\",\"风险评估\":\"评估理由...\"}}

```

**错误的格式（不要这样做）：**
```json
{
  "请求体JSON": {
    "fields": {
      "需求ID": "ORDER-2026-01-23-1234",
      ...
    }
  }
}
```
这样会导致`"[object Object]" is not valid JSON`错误。

另外需要注意，如果你错误地构造了顶层`records`数组（例如`{"records":[{"fields":{...}}]}`），这其实对应的是飞书多维表格的**批量新增记录接口**（例如`bitable:table:record:batchAdd`）。当前Tool 3绑定的是**单条新增接口**，因此**不能**使用`records`数组结构，必须使用顶层`fields`对象结构。

**字段值映射表：**
| 飞书表格字段名 | 数据来源 | 说明 |
|---------------|---------|------|
| 需求ID | `order_id` | 原始输入数据 |
| 接收时间 | `timestamp` | 转换为毫秒级Unix时间戳（13位） |
| 客户名称 | `customer_name` | 原始输入数据 |
| 联系方式 | `contact` | 原始输入数据 |
| 需求类型 | `type` | 原始输入数据或步骤5分类结果 |
| 需求描述 | `requirement` | 原始输入数据 |
| 报价 | `price` | 原始输入数据 |
| 开发周期 | `deadline` | 原始输入数据 |
| 需求清晰度 | `clarity_score` | 步骤6输出 |
| 决策理由 | `decision_reason` | 步骤6输出 |
| 需求澄清分析 | `clarification_analysis_markdown` | 步骤6输出 |
| 技术匹配度 | `evaluation.tech_match` | 第一步评估结果 |
| 价格合理性 | `evaluation.price_reasonableness` | 第一步评估结果 |
| 时间合理性 | `evaluation.time_reasonableness` | 第一步评估结果 |
| 项目复杂度 | `evaluation.project_complexity` | 第一步评估结果 |
| 综合评分 | `overall_score` | 第一步评估结果 |
| 推荐度 | `recommendation` | 第一步评估结果 |
| 需求状态 | "未完成" | 固定值 |
| 对比分析 | `comparison_analysis` | 第三步对比分析结果 |
| 优先级排序 | `JSON.stringify(priority_ranking)` | 第四步排名结果（转换为JSON字符串） |
| 对比推荐度 | `comparison_recommendation_rank` | 第四步排名结果 |
| 需求文档 | `requirement_doc_markdown` | 步骤6输出 |
| 风险评估 | `reason` | 第一步评估结果 |

**关键点：**
- 必须包含所有23个字段（参考飞书表格完整字段列表，**不包含「技术选型」**）
- 字段名必须与飞书表格的列名完全一致
- `优先级排序`字段需要使用`JSON.stringify(priority_ranking)`转换为JSON字符串
- `接收时间`必须是毫秒级Unix时间戳（13位数字，例如 `<timestamp_毫秒级Unix时间戳>`；实际值必须使用步骤2 / Set - 数据预处理输出的 `timestamp`，严禁使用任何固定示例值）
- `需求状态`固定设置为"未完成"
- **重要：** 在生成 JSON 字符串时，**长文本**（需求文档、需求澄清分析、对比分析）与**优先级排序**内的特殊字符均需正确转义（双引号→`\"`，换行符→`\\n`，反斜杠→`\\`；优先级排序为嵌套 JSON 需二次转义），否则易引发 Unterminated string

**n8n 配置检查清单（Step 8 / Tool 3，防 Unterminated string）：**
- Step 8 的 **Chat Model → Max Tokens** 已设为至少 8000；若已为 8000 仍报错，可尝试 12000 或 16000（文档建议范围 8000–12000，长文档场景推荐 12000）。
- Feishu「插入新需求」工具中，「请求体JSON」参数为 **From AI**，且工具描述中写清「参数值为**一个**合法、完整、已转义的 JSON 字符串」。
- 若 Feishu 节点该参数有类型选项（string / json），选用与「从模型得到一段字符串」一致的类型（一般为 string），并在配置时注意：`$fromAI('request_body', '{}', 'json')` 表示由模型生成一段 **JSON 字符串** 作为参数值，不是传对象。

**注意事项：**

- 此工具必须在Tool 2（更新历史需求）之后调用
- 如果工具调用失败，AI Agent需要处理错误（在System Message中说明）
- 工具返回的结果会自动传递给AI Agent

**备注：** 当前Tool 3绑定的Operation是`bitable:table:record:add`（单条新增记录接口），因此请求体JSON的顶层必须是`fields`对象。如果未来将Tool 3改为批量新增（如`bitable:table:record:batchAdd`），才需要将结构改为顶层`records`数组（`{"records":[{"fields":{...}}]}`）。

#### 若仍未解决：可选结构优化

若在提高 Max Tokens、加强转义说明并核对配置后，仍反复出现「Unterminated string in JSON」等解析错误，可考虑以下结构层面的备选方案（仅作说明，是否采用需与业务和飞书表设计一致）：

- **长字段截断或摘要后再写入**  
  在进入 Step 8 之前（例如在 Set 节点或步骤 6 之后），对 `requirement_doc_markdown`、`clarification_analysis_markdown` 做长度上限或摘要，再把缩短后的值传入 Step 8 的 Prompt，这样 Tool 3 的「请求体JSON」总长下降，截断与转义难度都减轻。需在文档中注明：飞书表中「需求文档」将存截断/摘要版，如需完整版可再通过其它方式补全。

- **拆成两次写入**  
  第一次调用只写短字段（需求ID、接收时间、客户、联系、类型、报价、周期、评分、推荐度、对比推荐度等），不含「需求文档」「需求澄清分析」「对比分析」；第二次再根据 record_id 更新这些长字段。这样单次「请求体JSON」更短，出错概率降低。实施时需与飞书表设计和接口约定一致，并在文档中写清两阶段的字段划分与调用顺序。

---

### 步骤9：格式化响应并返回

步骤8完成后，所有数据操作（读取、对比、更新、插入）已在AI Agent内部通过Feishu工具完成。步骤9负责格式化响应并返回给客户端。

#### 步骤9a：Set - 格式化响应

**节点类型：** Edit Fields (Set)  
**节点名称：** Set - 格式化响应

##### 配置说明

使用Set节点组装最终响应格式，通过节点引用获取各个步骤的数据。

##### 配置步骤

1. 在步骤8（AI Agent - 需求对比评估）后添加 **Set** 节点（或 **Edit Fields** 节点）
2. 节点名称：`Set - 格式化响应`
3. 在 **Fields to Set**（或 **Values to Set**）中添加以下字段：

| 字段名 | 表达式 | 说明 |
|--------|--------|------|
| success | `true` | 固定值，表示操作成功 |
| message | `需求对比评估完成，数据已更新/插入到飞书表格` | 固定值，成功消息 |
| order_id | `={{ $('Set - 数据预处理').item.json.order_id }}` | 从步骤2获取需求ID |
| customer_name | `={{ $('Set - 数据预处理').item.json.customer_name }}` | 从步骤2获取客户名称 |
| requirement | `={{ $('Set - 数据预处理').item.json.requirement }}` | 从步骤2获取需求描述 |
| type | `={{ $('AI Agent - 需求分类').item.json.output.type }}` | 从步骤5获取需求分类 |
| clarity_score | `={{ $('AI Agent - 需求澄清').item.json.output.clarity_score }}` | 从步骤6获取需求清晰度 |
| can_generate_doc | `={{ $('AI Agent - 需求澄清').item.json.output.can_generate_doc }}` | 从步骤6获取是否可生成文档 |
| requirement_doc_markdown | `={{ $('AI Agent - 需求澄清').item.json.output.requirement_doc_markdown }}` | 从步骤6获取需求文档 |

##### 输出数据

Set节点输出的格式化数据：
```json
{
  "success": true,
  "message": "需求对比评估完成，数据已更新/插入到飞书表格",
  "order_id": "ORDER-2026-01-25-1234",
  "customer_name": "张三",
  "requirement": "开发一个商城小程序...",
  "type": "纯软件开发",
  "clarity_score": 8,
  "can_generate_doc": true,
  "requirement_doc_markdown": "# 项目需求文档\n\n..."
}
```

---

#### 步骤9b：Respond to Webhook - 返回响应

**节点类型：** Respond to Webhook  
**节点名称：** Respond to Webhook - 返回成功

##### 配置说明

将步骤9a格式化后的数据返回给客户端。

##### 配置步骤

1. 在步骤9a（Set - 格式化响应）后添加 **Respond to Webhook** 节点
2. 节点名称：`Respond to Webhook - 返回成功`
3. 配置：
   - **Respond With：** `First Incoming Item`（使用第一个输入项作为响应）
   - 或选择 `JSON` 并配置响应体

##### 输出数据

返回给客户端的成功响应：
```json
{
  "success": true,
  "message": "需求对比评估完成，数据已更新/插入到飞书表格",
  "order_id": "ORDER-2026-01-25-1234",
  "customer_name": "张三",
  "requirement": "开发一个商城小程序...",
  "type": "纯软件开发",
  "clarity_score": 8,
  "can_generate_doc": true,
  "requirement_doc_markdown": "# 项目需求文档\n\n..."
}
```

**注意：**
- 步骤9是必需的，用于返回响应给客户端
- 数据已在步骤8中全部更新/插入到飞书表格
- 如需返回更多字段，可在步骤9a的Set节点中添加

---

## 四、技术细节

### 4.1 需要的API

- **DeepSeek API** - 通过AI Agent节点用于AI分析和生成
- **飞书多维表格API (Bitable API)** - 用于数据存储

### 4.2 需要的凭据

#### DeepSeek API凭证
- **用途：** 用于所有AI Agent节点调用DeepSeek API（需求分类、需求澄清、生成文档、性价比评估）
- **获取方式：** 详见步骤5的凭证获取方案
- **推荐方案：** 个人账号在 https://platform.deepseek.com/api_keys 直接创建
- **预计时间：** 5-10分钟
- **成本：** 按使用量计费，提供免费额度

#### 飞书App Token和Table ID
- **用途：** 用于Feishu节点插入数据到多维表格
- **获取方式：** 详见步骤14的凭证获取方案
- **推荐方案：** 在飞书开放平台（https://open.feishu.cn/）创建个人应用
- **预计时间：** 15-30分钟
- **成本：** 完全免费
- **所需权限：** 个人飞书账号即可（推荐），或企业管理员权限

### 4.3 数据结构

#### 输入数据结构

```json
{
            "requirement": "开发一个商城小程序，包含商品展示、购物车、订单管理、支付功能",
            "price": "15000",
            "deadline": "30天",
            "customer_name": "张三",
            "contact": "13800138000"
}
```

**必需字段：** `requirement`  
**可选字段：** `price`, `deadline`, `customer_name`, `contact`

#### 输出数据结构

插入飞书多维表格的数据包含以下字段：
- 需求ID、接收时间、客户名称、联系方式
- 需求类型、需求描述、报价、开发周期
- 需求清晰度、技术匹配度、价格合理性、时间合理性、项目复杂度
- 综合评分、推荐度
- 需要澄清的问题、需求文档、风险评估

### 4.4 数据转换流程

1. **Webhook数据** → 标准化格式（添加时间戳和ID）
2. **AI返回的JSON** → 提取AI结果（通常在`output`字段中）
3. **最终数据** → 格式化为飞书表格列名格式

### 4.5 原始数据管理策略

#### 官方推荐做法

根据n8n官方文档，有两种方式可以访问原始数据：

**方案1：使用节点引用（官方推荐，简单直接）**

在需要访问原始数据的地方，直接使用节点引用：

```
需求描述：{{ $('Set - 数据预处理').item.json.requirement }}
报价：{{ $('Set - 数据预处理').item.json.price }}
分类结果：{{ $('AI Agent - 需求分类').item.json.output.type }}
```

**优点：**
- 官方支持的标准功能
- 不需要额外的Set节点
- 可以直接访问任何之前节点的数据
- 灵活，可以选择访问哪个节点的数据

**缺点：**
- 需要记住节点名称
- 如果节点名称改变，需要更新所有引用
- 表达式较长

**方案2：使用Set节点合并（适合复杂工作流）**

在每个AI Agent节点后添加Set节点，合并AI输出和原始数据。

**重要限制：**
- Set节点的"Include Other Input Fields"只能保留**当前输入项**的数据
- 不能自动获取更早节点的数据
- 如果需要合并更早的数据，必须在Set节点中手动使用节点引用

**配置示例：**
```
Fields to Set:
- clarification_analysis_markdown: {{ $json.output.clarification_analysis_markdown }}
- requirement: {{ $('Set - 数据预处理').item.json.requirement }}
- type: {{ $('AI Agent - 需求分类').item.json.output.type }}
```

然后开启"Include Other Input Fields"来保留当前输入项的其他字段。

**优点：**
- 数据流清晰，所有数据在`$json`中
- 后续节点访问简单：`{{ $json.字段名 }}`
- 易于理解和维护

**缺点：**
- 需要额外的Set节点
- 需要在每个Set节点中手动引用更早的数据
- 如果节点名称改变，需要更新Set节点中的引用

#### 选择建议

- **简单工作流（3-5个节点）**：推荐使用节点引用，直接访问原始数据
- **复杂工作流（多个AI节点）**：可以考虑使用Set节点合并，但需要在每个Set节点中手动引用原始数据
- **混合方案**：在关键节点使用Set节点合并，其他节点使用节点引用

#### 本工作流推荐方案

本工作流采用**节点引用方案**：
- 步骤6（AI Agent - 需求澄清）：使用节点引用访问原始数据和分类结果
- 步骤7（IF - 判断是否生成文档）：直接使用`$json.output.can_generate_doc`访问步骤6的输出
- 步骤8（AI Agent - 评估）：使用节点引用访问原始数据，使用`$json.output.字段名`访问步骤6的输出
- 步骤10（Code - 格式化）：使用节点引用访问所有需要的数据

这样可以减少节点数量，保持工作流简洁，不需要额外的Set节点合并数据。

---

## 五、错误处理

### 5.1 错误处理策略

每个关键步骤添加错误处理节点，记录错误但不中断流程。

### 5.2 错误处理节点

- **参数校验错误：** 使用IF节点 + Set节点 + Respond to Webhook节点返回400错误
- **DeepSeek API错误：** 在AI Agent节点后添加错误处理
- **飞书插入错误：** 在飞书插入节点后添加错误通知

### 5.3 参数校验错误处理

当必需字段 `requirement` 缺失时：
1. IF节点检测到字段为空
2. Set节点设置错误信息（error, message, code）
3. Respond to Webhook节点返回400错误响应
4. 客户端收到明确的错误信息，不会继续执行后续节点

### 5.3 日志记录

使用n8n的执行历史记录所有错误。

---

## 六、测试要点

1. ✅ 测试Webhook接收不同格式的数据
2. ✅ **测试参数校验：** 测试缺少必需字段requirement时的错误响应
3. ✅ 测试AI Agent调用DeepSeek API是否正常
4. ✅ 测试数据格式化是否正确
5. ✅ 测试飞书表格插入是否成功
6. ✅ 测试错误处理机制
7. ✅ 测试成功响应是否正确返回

### 6.1 参数校验测试

**测试1：缺少必需字段**
```bash
curl -X POST http://localhost:5678/webhook/order-analysis \
  -H "Content-Type: application/json" \
  -d '{
    "price": "15000"
  }'
```

**预期响应：**
```json
{
  "error": true,
  "message": "必需字段 requirement 缺失",
  "code": 400
}
```

**测试2：有必需字段（正常流程）**
```bash
curl -X POST http://localhost:5678/webhook/order-analysis \
  -H "Content-Type: application/json" \
  -d '{
    "requirement": "开发一个商城小程序",
    "price": "15000"
  }'
```

**预期响应：** 成功响应或处理结果

---

## 七、优化建议

1. ✅ **已实现：** 添加数据验证节点，提前过滤无效数据（参数校验）
2. 可以考虑将部分AI调用并行执行（如需求分类和需求澄清可以并行）
3. 添加缓存机制，避免重复分析相同需求
4. 考虑添加通知功能，当有高评分订单时发送提醒
5. 可以扩展参数校验，校验更多字段（如price格式、deadline格式等）

---

## 八、替代方案

1. 如果DeepSeek API费用过高，可以考虑使用本地LLM（如Ollama）
2. 如果飞书不可用，可以替换为Airtable、Notion等
3. 可以添加条件分支，根据需求类型选择不同的处理流程

---

## 九、部署清单

在部署前，请确保完成以下检查：

**凭证配置：**
- [ ] 获取DeepSeek API Key（详见步骤5的凭证获取方案）
- [ ] 在AI Agent节点的Settings中配置DeepSeek API（Base URL、API Key、Model）
- [ ] 在AI Agent节点中添加Structured Output Parser并定义JSON Schema（推荐）
- [ ] 安装n8n-nodes-feishu-lite社区节点（Settings > Community Nodes > Install > 搜索`n8n-nodes-feishu-lite`）
- [ ] 在步骤6的AI Agent节点中添加3个工具：
  - Tool 1: AI Agent Tool - 生成纯软件开发文档（配置Description、Prompt、System Message、Chat Model，工具输出会自动传递给主Agent作为`requirement_doc_markdown`字段的值）
  - Tool 2: AI Agent Tool - 生成工作流搭建文档（配置Description、Prompt、System Message、Chat Model，工具输出会自动传递给主Agent作为`requirement_doc_markdown`字段的值）
  - Tool 3: Feishu Node Tool（n8n-nodes-feishu-lite，在Tools面板中搜索"feishu"添加，配置工具描述和飞书凭证）
- [ ] 在步骤6后添加IF节点（步骤7），判断`can_generate_doc`字段（使用`$json.output.can_generate_doc`）
- [ ] 在IF节点的True分支添加Set节点（步骤7.1）和Respond to Webhook节点（步骤7.2），用于返回需求不清晰响应
- [ ] 在飞书开放平台创建应用并获取App ID和App Secret（详见步骤11的凭证获取方案）
- [ ] 创建飞书多维表格并获取App Token和Table ID
- [ ] 在n8n中配置飞书凭证
- [ ] 确保飞书应用有"多维表格读写权限"
- [ ] 确保飞书应用已授权访问目标表格
- [ ] **Webhook节点Respond设置为"Using Respond to Webhook Node"**
- [ ] **配置参数校验（IF节点 + Set节点 + Respond to Webhook节点）**
- [ ] **测试参数校验：验证缺少requirement字段时返回400错误**
- [ ] 测试Webhook URL是否可访问
- [ ] 测试每个节点的数据流转
- [ ] 验证飞书表格字段映射
- [ ] 设置错误处理机制
- [ ] **在工作流末尾添加Respond to Webhook节点返回成功响应**
- [ ] 激活工作流

---

## 十、提示词完整版本

详细的AI提示词请参考：`接单需求分析工作流Agent设计.md` 文档中的"三、AI提示词设计"部分。

---

## 十一、快速参考

### 节点连接顺序

```
1. Webhook → 2. Set(预处理) → 3. IF(校验requirement)
                                    ↓ True
                                4. Set(错误信息) → Respond to Webhook(返回400错误)
                                    ↓ False
                                5. AI Agent(分类) 
→ 6. AI Agent(澄清 + Tools)
    ├─ Tool 1: 生成纯软件开发文档
    ├─ Tool 2: 生成工作流搭建文档
    └─ Tool 3: Feishu Node Tool（n8n-nodes-feishu-lite，需求不清晰）
→ 7. IF(判断can_generate_doc)
    ├─ False: 7.1. Set(格式化响应) → 7.2. Respond to Webhook(返回响应，结束)
    └─ True: 8. AI Agent(需求对比评估 + Feishu工具)
        ├─ Feishu Tool 1: 读取历史需求（最近30天且需求状态=未完成）
        ├─ AI Agent: 评估当前需求 → 对比分析 → 生成对比推荐度排名
        └─ Feishu Tool 2: 更新历史需求的对比推荐度 + 插入新需求数据
    → (可选) 8.1. Respond to Webhook(返回成功响应)
```

**注意：** 
- 步骤6（AI Agent - 需求澄清）是主Agent节点，工具调用在节点内部完成，输出已包含工具结果
- 步骤6使用节点引用访问原始数据：`{{ $('Set - 数据预处理').item.json.requirement }}`
- 步骤7（IF - 判断是否生成文档）根据`can_generate_doc`字段决定流程走向，直接使用`$json.output.can_generate_doc`访问步骤6的输出
- 如果Agent调用了"Feishu Node Tool"工具（can_generate_doc = false），数据已直接插入飞书，流程在步骤7.2返回响应并结束
- **如果Agent调用了文档生成工具（can_generate_doc = true），工作流会继续执行步骤8（AI需求对比评估）**
- **步骤8完成数据操作：** 步骤8的AI Agent内部完成所有数据操作（读取、对比、更新、插入）
- **步骤8包含三个Feishu工具：**
  - **工具1（读取）：** 在评估前调用，获取历史需求数据
  - **工具2（更新）：** 在对比分析后调用，更新历史需求的对比推荐度
  - **工具3（插入）：** 在更新历史需求后调用，插入新需求完整数据
- **步骤9负责响应格式化：** 使用Set节点格式化响应数据，然后通过Webhook响应节点返回给客户端
- Tool 1和Tool 2都输出`requirement_doc_markdown`字段（Markdown格式字符串），在`$json.output.requirement_doc_markdown`中
- 所有数据访问都使用节点引用或`$json.output.字段名`
- 如果需要原始数据，使用节点引用：`{{ $('Set - 数据预处理').item.json.字段名 }}`

### 关键表达式

- 获取Webhook数据：`={{ $json.body.requirement }}`
- **获取AI Agent输出数据：** `={{ $json.output.字段名 }}`
  - 例如：`={{ $json.output.type }}`、`={{ $json.output.clarification_analysis_markdown }}`
  - AI Agent节点通常只输出AI结果（在`output`字段中）
- **使用节点引用访问原始数据（官方推荐）：** `={{ $('节点名称').item.json.字段名 }}`
  - 例如：`={{ $('Set - 数据预处理').item.json.requirement }}`
  - 可以访问任何之前节点的数据，是n8n官方支持的标准功能
  - 如果节点名称包含特殊字符，需要用引号包裹：`$('节点名称')`
- **注意：** 本工作流不使用Set节点合并数据，所有数据访问都使用节点引用或`$json.output.字段名`
- 当前时间：`={{ $now }}`
- 生成ID：`=ORDER-{{ $now.toISO().replace(/[:.]/g, '-') }}-{{ Math.floor(Math.random() * 10000) }}`
- 校验字段是否为空：`{{ !$json.requirement || $json.requirement.trim() === '' }}`

### 参数校验快速配置

**IF节点配置：**
- Condition Type: `String`
- Value 1: `={{ $json.requirement }}`
- Operation: `Is Empty`

**Set节点（错误信息）配置：**
- `error`: `true`
- `message`: `必需字段 requirement 缺失`
- `code`: `400`

**Respond to Webhook节点配置：**
- Respond With: `First Incoming Item`

---

**祝您搭建顺利！** 🎉
