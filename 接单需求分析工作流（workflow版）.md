# 接单需求分析工作流 - 搭建文档

**工作流名称：** 接单需求分析自动化工作流  
**创建时间：** 2025年  
**预计搭建时间：** 3-4小时（包含测试和调试）  
**复杂度：** 中等

---

## 一、工作流概述

### 1.1 工作流目的

自动接收客户需求，通过AI分析需求类型、生成需求澄清问题、输出需求文档、评估性价比，并将结果自动插入飞书多维表格，帮助快速筛选和评估接单项目。（飞书表中仅写入「需求文档」列，不单独保留「技术选型」列。）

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

**总节点数：** 约14-18个（包含参数校验、错误处理、Basic LLM Chain 节点与飞书节点）  
**工作流结构：** 线性流程 + Switch 分流；所有原“AI Agent”节点统一改为 **Basic LLM Chain**（单次生成 + 结构化输出）

```
Webhook → Set(预处理) → IF(校验requirement) 
                            ↓ True: Set(错误信息) → Respond to Webhook(返回400错误)
                            ↓ False: 
                            Basic LLM Chain(分类) → Basic LLM Chain(澄清，仅输出结构化结果)
                            ↓
                            Switch(按 can_generate_doc + type 分流)
                            ├─ can_generate_doc=false: Feishu(写入澄清) → Set(格式化响应) → Respond to Webhook(结束)
                            └─ can_generate_doc=true:
                                ├─ type=纯软件开发: Basic LLM Chain(生成纯软件文档) → Set(统一文档字段requirement_doc_markdown)
                                └─ type=工作流搭建: Basic LLM Chain(生成工作流文档) → Set(统一文档字段requirement_doc_markdown)
                                → Basic LLM Chain(性价比评估，结构化评分)
                                → Feishu(读取历史需求，返回 data.items)
                                → IF(历史需求是否为空?)
                                  ├─ True: Feishu(插入新需求，结束写入)
                                  └─ False: Basic LLM Chain(对比推荐度分析，输出need_update_history + history_updates)
                                            → Code(修正对比推荐度输出：排最后时强制 need_update_history=false、history_updates=[])
                                            → IF(need_update_history?)
                                              ├─ False: Feishu(插入新需求)
                                              └─ True: Feishu(批量更新历史对比推荐度) → Feishu(插入新需求)
                            → Set(格式化响应) → Respond to Webhook(返回成功响应)
```

**注意：** 
- 步骤6使用节点引用访问原始数据和分类结果，无需额外的Set节点合并
- 步骤6（Basic LLM Chain - 需求澄清）只做分析与结构化输出，不在节点内部“调用工具/多轮迭代”
- 需求不清晰分支：Tool 3（飞书写入）直接插入飞书表格，然后返回响应结束
- 文档生成分支：工具1/工具2输出后先用 Set 节点统一文档字段 `requirement_doc_markdown`，再进入步骤8评估与写入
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

### 步骤5：需求类型分类（Basic LLM Chain）

**节点类型：** Basic LLM Chain  
**节点名称：** Basic LLM Chain - 需求分类

#### 配置说明

使用 **Basic LLM Chain** 调用 DeepSeek 模型分析需求描述，判断是“纯软件开发”还是“工作流搭建”。本节点建议开启 **Require Specific Output Format + Structured Output Parser**，让输出稳定为结构化 JSON。

#### 配置步骤

1. 添加 **Basic LLM Chain** 节点
2. 节点名称：`Basic LLM Chain - 需求分类`

**Parameters 标签页配置：**

3. **Prompt：**

   **3.1 下拉选择：**
   - 选择 **Define below**
   - （若看到 “Take from previous node automatically / chatInput” 相关选项，表示它会从上游读取 `chatInput` 字段；本工作流采用 Define below 显式传参）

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
   - 在 Basic LLM Chain 节点的 **output parser** 连接点添加解析器（启用 Require Specific Output Format 后出现）
   - 右侧会弹出3个选项：**Item List Output Parser**、**Structured Output Parser**、**Text Output Parser**
   - 选择 **Structured Output Parser**（用于定义JSON Schema）
   - **注意：** Output Parser 是挂载在 Basic LLM Chain 节点上的子组件（sub-node），不是普通独立节点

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
   - 在 Basic LLM Chain 节点的 **chat model** 连接点添加模型（启用后会出现连接点/按钮）
   - **注意：** Chat Model 也是挂载在 Basic LLM Chain 节点上的子组件，类似 Output Parser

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
- Basic LLM Chain 返回的数据在 `output` 字段中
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

   **方式A：在 Chat Model（DeepSeek）组件中配置（推荐）**
   - 打开 **Chat Model（DeepSeek Chat Model）** 组件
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
   - 在 Chat Model（DeepSeek）组件中选择刚才创建的凭证

4. **在节点中使用凭证**
   - 在 Chat Model（DeepSeek）组件的 **Settings** 中配置 Base URL、API Key、Model
   - 如果使用凭证方式，在 Chat Model 组件中选择已创建的凭证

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

- **Chat Model 组件配置：** 在 Basic LLM Chain 节点的 **chat model** 连接点添加 DeepSeek Chat Model 组件，然后在其 Settings 中配置凭证
- **模型选择：** 在 Chat Model 组件中，确保选择了 **"deepseek-chat"** 模型
- **凭证配置：** 在 Chat Model 组件中配置 DeepSeek 凭证（API Key），或使用已创建的凭证
- Source for Prompt 下拉选择必须设置为 "Define below"（不能使用 "Connected Chat Trigger Node"）
- Source for Prompt 输入模式必须切换到 "Expression"（不能使用 "Fixed"）
- Prompt (User Message) 输入框使用表达式从上游节点获取数据
- 表达式格式：`{{ $json.字段名 }}`，可以组合多个字段和静态文本
- 在Expression模式下，表达式会实时预览结果，可以在"Result"区域查看解析后的值
- System Message 定义了AI的角色和任务要求，需要根据实际需求调整
- **推荐使用 Structured Output Parser：** 可以确保输出格式符合JSON Schema，并且 `output` 字段已经是对象，无需解析
- **Output Parser 和 Chat Model 都是挂载在节点上的子组件（sub-node）：**
  - 启用 **Require Specific Output Format** 后，给 Basic LLM Chain 挂载 **Structured Output Parser**
  - 给 Basic LLM Chain 挂载 **Chat Model（DeepSeek）**
  - 这些组件不是普通独立节点，而是挂载在对应 AI Root Node（如 Basic LLM Chain）上的组件
- 如果输出格式不正确，检查 "Require Specific Output Format" 和 Structured Output Parser 配置
- Temperature 设置为 0.3 可以降低随机性，提高分类准确性
- 如果API调用失败，记录错误并继续执行（使用错误处理节点）
- 定期检查API余额，避免因余额不足导致工作流失败

---

### 步骤6：需求澄清分析（Basic LLM Chain，仅输出结构化结果）

**节点类型：** Basic LLM Chain  
**节点名称：** Basic LLM Chain - 需求澄清

#### 配置说明

使用 **Basic LLM Chain** 调用模型对需求做“澄清分析 + 清晰度评估 + 是否可生成文档决策”。  
**重要：本步骤只输出结构化澄清结果**；后续由工作流节点（Switch）基于 `can_generate_doc` 与步骤5的 `type` 显式分流，并调用对应的文档生成/写入飞书节点。

**核心功能：**
1. **需求澄清分析**：从多个维度分析需求，列出需要澄清的问题
2. **清晰度评估**：评估需求清晰度（0-10分），判断是否可以生成完整需求文档
3. **输出决策字段**：输出 `can_generate_doc` 与 `decision_reason`，用于后续节点分流

**重要：** 本步骤需要访问步骤5（Basic LLM Chain - 需求分类）的输出数据和原始输入数据。由于 AI 节点通常只输出模型结果（在 `output` 字段中），需要使用节点引用来访问原始数据：
- 分类结果：`{{ $json.output.type }}`（来自步骤5的 Basic LLM Chain 输出）
- 原始数据：`{{ $('Set - 数据预处理').item.json.requirement }}`（使用节点引用访问步骤2的数据）

#### 配置步骤

1. 添加 **Basic LLM Chain** 节点
2. 节点名称：`Basic LLM Chain - 需求澄清`

**Parameters 标签页配置：**

3. **Prompt：**

   **3.1 下拉选择：**
   - 选择 **Define below**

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
   - 分类结果来自步骤5（Basic LLM Chain - 需求分类）的输出：`{{ $json.output.type }}`
   - 原始数据使用节点引用访问步骤2（Set - 数据预处理）的数据：`{{ $('Set - 数据预处理').item.json.字段名 }}`
   - 节点引用是n8n官方支持的标准功能，可以访问任何之前节点的数据
   - 如果节点名称包含特殊字符，需要用引号包裹：`$('节点名称')`

4. **Prompt (User Message)：**
   - 在 Expression 模式下，输入上述表达式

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
    }
  },
  "required": ["clarification_analysis_markdown", "clarity_score", "can_generate_doc", "decision_reason"],
  "additionalProperties": false
}
```

**Schema说明：**

1. **必需字段**：
   - `clarification_analysis_markdown`: 需求澄清分析结果（Markdown格式字符串），包含清晰度评估说明、需要澄清的问题列表（按优先级分组）、缺失的关键信息列表
   - `clarity_score`: 清晰度评分（0-10）
   - `can_generate_doc`: 是否可以生成文档（布尔值）
   - `decision_reason`: 决策理由

2. **字段约束**：
   - `clarification_analysis_markdown`：Markdown格式字符串，应包含清晰度评估说明、问题列表（5-10个，按优先级分组）、缺失信息列表
   - `clarity_score`：0-10之间的数字
   - `decision_reason`：最大长度500字符

**Settings 标签页配置：**

6. **添加 Chat Model 组件：**
   - 在 Basic LLM Chain 节点的 **chat model** 连接点添加模型
   - **注意：** Chat Model 是挂载在 Basic LLM Chain 节点上的子组件，类似 Output Parser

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
   ```
   你是一位拥有10年经验的产品经理和技术顾问，擅长需求分析和决策制定。你能够从模糊的需求中提取关键信息，准确评估需求清晰度，并做出合理的决策。

   **任务：** 
   1. 深入分析需求，识别需要澄清的关键问题
   2. 评估需求清晰度，判断是否可以生成完整的需求文档
   3. 输出结构化结果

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

   **输出要求（必须完成）：**
   1. 生成 `clarification_analysis_markdown`（Markdown格式字符串），必须包含：
      - 清晰度评估说明（100字以内）
      - 清晰度评分：X/10分
      - 需要澄清的问题列表（5-10个，按优先级分组：高/中/低；每条格式：问题 - 分类 - 重要性说明）
      - 缺失的关键信息列表
   2. 输出 `clarity_score`（0-10）
   3. 输出 `can_generate_doc`（boolean）
   4. 输出 `decision_reason`（100字以内）
   ```

10. **Temperature：**
    - 输入：`0.5`

11. **Max Tokens：**
   - 输入：`2000`

> 说明：Basic LLM Chain 为单次生成节点，不存在 Agent 的 **Max Iterations**（多轮迭代）参数。

#### 输出数据格式

**步骤6输出必须固定为以下结构（后续分流节点直接使用）：**
```json
{
  "clarification_analysis_markdown": "## 需求清晰度评估\n\n[清晰度评估说明]\n\n清晰度评分：X/10分\n\n## 需要澄清的问题\n\n### 高优先级\n1. [问题1] - [分类] - [重要性说明]\n\n### 中优先级\n1. [问题2] - [分类] - [重要性说明]\n\n### 低优先级\n1. [问题3] - [分类] - [重要性说明]\n\n## 缺失的关键信息\n\n- [缺失信息1]\n- [缺失信息2]",
  "clarity_score": 8,
  "can_generate_doc": true/false,
  "decision_reason": "决策理由"
}
```

---

### 步骤6.1：分流（Switch - by can_generate_doc）

**节点类型：** Switch  
**节点名称：** Switch - by can_generate_doc

#### 配置说明

使用 **1 个 Switch 节点**配置 **3 条 Routing Rules**，直接分流到 3 个下游节点：
- **规则1**：`can_generate_doc = false` → 调用工具3（写入飞书/记录澄清），然后返回“需求不清晰响应”并结束
- **规则2**：`can_generate_doc = true` 且 `type = "纯软件开发"` → 调用工具1（生成纯软件开发文档）
- **规则3**：`can_generate_doc = true` 且 `type = "工作流搭建"` → 调用工具2（生成工作流搭建文档）

#### 配置要点（示例）
- **Mode：** `Rules`

**Routing Rules（按顺序添加 3 条）：**

1) **can_generate_doc = false**
- **Value 1（Expression）：** `={{ $json.output.can_generate_doc }}`
- **Operation：** `is equal to`
- **Value 2：** `false`

2) **can_generate_doc = true 且 type = "纯软件开发"**
- **Value 1（Expression）：** `={{ $json.output.can_generate_doc && $json.output.type === '纯软件开发' }}`
- **Operation：** `is equal to`
- **Value 2：** `true`

3) **can_generate_doc = true 且 type = "工作流搭建"**
- **Value 1（Expression）：** `={{ $json.output.can_generate_doc && $json.output.type === '工作流搭建' }}`
- **Operation：** `is equal to`
- **Value 2：** `true`

---

#### 分流后流程图（总览）

> 说明：3 个分支都是独立“节点步骤”。其中工具1与工具2在一次执行中只会命中一个分支；两条“可生成文档”分支都会先统一输出字段 `requirement_doc_markdown`，再进入步骤8做性价比/对比推荐度评估。

```mermaid
flowchart TD
  step5[step5_需求分类] --> step6[step6_需求澄清仅输出]
  step6 --> switchRules[switch_by_can_generate_doc]

  switchRules -->|can_generate_doc=false| tool3[tool3_写入飞书澄清]
  tool3 --> step7Resp[step7_返回需求不清晰响应]

  switchRules -->|can_generate_doc=true_and_type=纯软件开发| tool1[tool1_生成纯软件开发文档]
  tool1 --> setDocSoft[set_统一文档字段_纯软件]
  setDocSoft --> step8[step8_性价比评估_对比推荐度]

  switchRules -->|can_generate_doc=true_and_type=工作流搭建| tool2[tool2_生成工作流搭建文档]
  tool2 --> setDocFlow[set_统一文档字段_工作流]
  setDocFlow --> step8
```

### 步骤6.2：工具1 - 生成纯软件开发文档
- **节点名称：** `Tool - 生成纯软件开发文档`
- **触发条件：** `can_generate_doc = true` 且 `type = 纯软件开发`
- **输入字段（建议显式传递）：**
  - 原始需求：`{{ $('Set - 数据预处理').item.json.requirement }}`
  - 报价/周期/客户信息：`{{ $('Set - 数据预处理').item.json.price }}`、`{{ $('Set - 数据预处理').item.json.deadline }}`、`{{ $('Set - 数据预处理').item.json.customer_name }}`
  - 澄清结果：`{{ $('Basic LLM Chain - 需求澄清').item.json.output.clarification_analysis_markdown }}`、`{{ $('Basic LLM Chain - 需求澄清').item.json.output.clarity_score }}`、`{{ $('Basic LLM Chain - 需求澄清').item.json.output.decision_reason }}`

**节点类型：** Basic LLM Chain（用于生成 Markdown 文档）

##### 使用过程（详细）

1. **添加节点**
   - 新增 **Basic LLM Chain** 节点
   - 节点命名：`Basic LLM Chain - 生成纯软件开发文档`
   - 将本节点连接到步骤6.1 的第2条规则分支（`can_generate_doc=true && type="纯软件开发"`）

2. **Parameters → Prompt (User Message)**
   - **Source for Prompt**：选择 `Define below`
   - 切到 **Expression** 模式，使用一条简短指令（不要重复写长模板，模板放在 System Message）：
   ```text
   =请严格按照 System Message 的 Markdown 模板生成完整文档，直接输出 Markdown，不要输出解释过程；缺失信息请标注“待确认”。
   ```

3. **Settings → System Message**
   - 将 System Message 切到 **Expression** 模式（若你的 UI 不支持 Expression，可直接粘贴固定文本；其中的 `{{ ... }}` 为 n8n 节点引用表达式）
   - 下面是一份已按当前工作流“实际字段来源”改写后的 System Message（可直接使用）：

```
你是一位资深的全栈开发工程师，拥有以下背景：
- 5年前端开发经验，精通Vue.js（Vue 2/3）、uni-app
- 3年Node.js后端开发经验
- 产品+技术双背景，能独立完成项目全流程
- 丰富的项目经验（64个功能模块、14大系统、500+功能点）
- 具备从0到1的架构设计能力

任务：基于以下需求，生成详细的需求文档和技术选型方案。

需求信息：
- 需求类型：{{ $('Basic LLM Chain - 需求分类').item.json.output.type }}
- 需求描述：{{ $('Set - 数据预处理').item.json.requirement }}
- 报价：{{ $('Set - 数据预处理').item.json.price || '未提供' }}
- 开发周期：{{ $('Set - 数据预处理').item.json.deadline || '未提供' }}
- 客户名称：{{ $('Set - 数据预处理').item.json.customer_name || '未提供' }}
- 需求清晰度评分：{{ $('Basic LLM Chain - 需求澄清').item.json.output.clarity_score || '未提供' }}
- 决策理由：{{ $('Basic LLM Chain - 需求澄清').item.json.output.decision_reason || '' }}
- 需求澄清分析：{{ $('Basic LLM Chain - 需求澄清').item.json.output.clarification_analysis_markdown || '' }}
  * 这是Markdown格式的需求澄清分析结果，包含清晰度评估、需要澄清的问题列表、缺失的关键信息
  * 请参考其中的澄清问题和缺失信息，在生成需求文档时考虑这些因素

生成要求：
1) 需求文档要求：
- 项目名称要准确反映项目核心功能
- 项目背景要基于需求描述合理推断
- 核心功能要提取需求中的关键功能点
- 功能模块要详细拆分，每个模块包含具体功能点
- 非功能性需求要基于常见标准合理推断

2) 技术选型要求：
- 优先使用你的技术栈：Vue 3、uni-app、Node.js
- 前端UI库：小程序用Vant，Web用Element Plus
- 构建工具：Vite（现代项目）或Webpack（兼容性要求高）
- 状态管理：Pinia（Vue 3）或Vuex（Vue 2）
- 后端框架：Koa2（推荐）或Express
- 数据库：MySQL（关系型数据）或MongoDB（文档型数据）
- 部署：前端用Nginx或Vercel，后端用Docker+PM2

3) 工作量评估要求：
- 基于功能模块数量和复杂度评估
- 考虑需求分析、UI设计、开发、测试、部署各阶段
- 总天数要合理，不能过于乐观或悲观
- 如果提供了开发周期，要评估是否合理

4) 参考澄清分析结果：
- 仔细阅读 clarification_analysis_markdown 中的澄清问题和缺失信息
- 对于缺失的信息，如果无法从需求描述中推断，可以在文档中标注“待确认”

输出要求：
- 所有内容都要填写，不能为空
- 技术选型要有理由说明
- 工作量评估要详细拆分
- 使用Markdown格式输出，结构清晰、易读
- 确保Markdown语法正确，标题层级合理

请以Markdown格式返回完整的需求文档和技术选型方案，格式如下（严格遵守）：

    ```markdown
    # 项目需求文档

    ## 一、项目基本信息

    ### 1.1 项目名称
    [项目名称（基于需求描述）]

    ### 1.2 项目背景
    [项目背景（合理推断，100-200字）]

    ### 1.3 目标用户
    [目标用户（基于需求描述推断）]

    ## 二、功能需求

    ### 2.1 核心功能
    - [核心功能1]
    - [核心功能2]
    - [核心功能3]

    ### 2.2 功能模块

    #### 模块名称：[模块名称，如：用户管理、商品管理、订单管理等]

    **模块描述：**
    [模块描述]

    **功能点：**
    - [功能点1]
    - [功能点2]
    - [功能点3]

    [重复上述模块结构，列出所有功能模块]

    ## 三、非功能性需求

    ### 3.1 性能要求
    [性能要求（如：页面加载时间<2s，支持1000并发等）]

    ### 3.2 安全要求
    [安全要求（如：HTTPS、数据加密、权限控制等）]

    ### 3.3 兼容性要求
    [兼容性要求（如：支持主流浏览器、移动端适配等）]

    ### 3.4 可扩展性要求
    [可扩展性要求（如：支持未来功能扩展等）]

    ## 四、技术选型方案

    ### 4.1 前端技术栈
    **框架：** [Vue 3 或 uni-app]
    **UI库：** [Element Plus / Vant / 其他]
    **构建工具：** [Vite / Webpack]
    **状态管理：** [Pinia / Vuex]
    **HTTP客户端：** Axios
    **选择理由：** [选择理由（简短说明）]

    ### 4.2 后端技术栈
    **运行时：** Node.js
    **框架：** [Koa2 / Express]
    **数据库：** [MySQL / MongoDB]
    **ORM：** [Sequelize / Mongoose]
    **选择理由：** [选择理由（简短说明）]

    ### 4.3 移动端技术栈（如适用）
    **框架：** [uni-app（如果是小程序）]
    **支持平台：** [微信小程序、H5、App等]
    **选择理由：** [选择理由]

    ### 4.4 部署方案
    **前端部署：** [Nginx / Vercel / 其他]
    **后端部署：** [Docker + PM2 / 其他]
    **选择理由：** [选择理由]

    ### 4.5 技术栈匹配度
    **匹配度评分：** [0-10分]
    **匹配度说明：** [技术栈匹配度说明]

    ## 五、工作量评估

    ### 5.1 总工作量
    **预计总天数：** [总天数] 天（不含风险缓冲）
    **含风险缓冲：** [总天数 + 风险缓冲] 天

    ### 5.2 工作量拆分
    | 阶段 | 天数 | 说明 |
    |------|------|------|
    | 需求分析 | [天数] | [说明] |
    | UI设计 | [天数] | [说明] |
    | 前端开发 | [天数] | [说明] |
    | 后端开发 | [天数] | [说明] |
    | 测试部署 | [天数] | [说明] |
    | 风险缓冲 | [天数] | [说明] |

    ### 5.3 工作量评估说明
    [工作量评估说明（是否合理，是否有风险，是否与提供的开发周期匹配）]

    ---
    **文档生成时间：** [当前时间]
    **评估人：** AI技术顾问
    ```
```

4. **Settings → Chat Model**
   - 选择与你步骤5/步骤6相同的 Chat Model（例如 DeepSeek）
   - Temperature 可设置 `0.3-0.5`，降低随机性
   - Max Tokens 建议偏大（避免 Markdown 被截断）

##### 输出（Markdown 文本）

- 本节点**直接输出 Markdown 文本**（需求文档 + 技术选型 + 工作量评估）。

### 步骤6.2.1：Set - 统一文档字段（纯软件）

- **节点类型**：Edit Fields (Set)
- **节点名称**：`Set - 统一文档字段（纯软件）`
- **连接**：`Basic LLM Chain - 生成纯软件开发文档` → `Set - 统一文档字段（纯软件）` → `Basic LLM Chain - 性价比评估`
- **配置**：
  - 打开 **Include Other Input Fields**
  - 新增字段 `requirement_doc_markdown`：`={{ $json.output || $json }}`

### 步骤6.3：工具2 - 生成工作流搭建文档
- **节点名称：** `Basic LLM Chain - 生成工作流搭建文档`
- **触发条件：** `can_generate_doc = true` 且 `type = 工作流搭建`
- **输入字段：** 同工具1（按你的工具参数映射配置）

**节点类型：** Basic LLM Chain（用于生成工作流设计+技术方案的 Markdown 文档）

##### 使用过程（详细）

1. **添加节点**
   - 新增 **Basic LLM Chain** 节点
   - 节点命名：`Basic LLM Chain - 生成工作流搭建文档`
   - 将本节点连接到步骤6.1 的第3条规则分支（`can_generate_doc=true && type="工作流搭建"`）

2. **Parameters → Prompt (User Message)**
   - **Source for Prompt**：选择 `Define below`
   - 切到 **Expression** 模式，使用一条简短指令（长模板放在 System Message 中）：
   ```text
   =请严格根据 System Message 中给出的结构和约束，生成完整的工作流需求文档和技术方案，直接输出 Markdown 文本，不要输出解释过程；缺失信息请标注“待确认”。
   ```

3. **Settings → System Message**
   - 将 System Message 切到 **Expression** 或直接粘贴文本模式。
   - 文本主体来自本地提示词文件，并将其中 `{{$json.xxx}}` 改为当前工作流的字段引用：

```
你是一位n8n工作流专家，拥有丰富的n8n工作流设计和搭建经验。你熟悉n8n的各种节点、API集成、数据转换等技术。

任务：基于以下需求，生成详细的工作流设计方案和技术方案。

需求信息：
- 需求类型：{{ $('Basic LLM Chain - 需求分类').item.json.output.type }}
- 需求描述：{{ $('Set - 数据预处理').item.json.requirement }}
- 报价：{{ $('Set - 数据预处理').item.json.price || '未提供' }}
- 开发周期：{{ $('Set - 数据预处理').item.json.deadline || '未提供' }}
- 客户名称：{{ $('Set - 数据预处理').item.json.customer_name || '未提供' }}
- 需求清晰度评分：{{ $('Basic LLM Chain - 需求澄清').item.json.output.clarity_score || '未提供' }}
- 决策理由：{{ $('Basic LLM Chain - 需求澄清').item.json.output.decision_reason || '' }}
- 需求澄清分析：{{ $('Basic LLM Chain - 需求澄清').item.json.output.clarification_analysis_markdown || '' }}
  * 这是Markdown格式的需求澄清分析结果，包含清晰度评估、需要澄清的问题列表、缺失的关键信息
  * 请参考其中的澄清问题和缺失信息，在生成工作流设计方案时考虑这些因素

重要约束和要求：

1. 理解AI Agent节点与普通节点的区别：
   - AI Agent节点：在节点内部执行推理循环（reasoning loop），可以自主调用工具（本工作流中，工具调用由显式节点完成，你只负责生成文档）
   - 普通节点：按顺序执行，一个节点执行完才执行下一个节点

2. 节点名称必须准确：
   - 必须使用n8n中实际存在的节点名称，确保在n8n节点库中能直接搜索到
   - 常用节点名称参考：Webhook、Edit Fields、IF、Code、OpenAI、Respond to Webhook、HTTP Request、Feishu (Lark)、Schedule Trigger 等

3. 错误处理是必需的：
   - 必须包含参数校验步骤（IF + Edit Fields + Respond to Webhook 返回 400）
   - 必须包含关键节点后的错误处理步骤（Stop and Error 或错误分支）
   - 错误响应格式建议包含：error、message、code 字段

4. 工作流设计要详细：
   - 每个步骤都要明确说明：节点类型、节点名称、配置要点、输入输出、错误处理
   - 数据流转要清晰（输入来源、输出去向）

5. 凭证获取方案必须详细：
   - 为每个需要凭证的节点提供：凭证类型、获取步骤、所需权限、官方文档链接、推荐最简方案

6. 技术方案要实用：
   - 列出需要的 API 与凭据（含获取方案）
   - 说明数据结构与转换逻辑，给出配置示例

7. 时间评估要合理：
   - 基于节点数量和复杂度，考虑测试调试、错误处理、凭证获取配置时间

8. 参考澄清分析结果：
   - 仔细阅读 clarification_analysis_markdown 中的澄清问题和缺失信息
   - 已澄清的问题要在设计里明确体现
   - 对于缺失信息（如数据格式、触发方式等）难以推断时，在文档中标注“待确认”

输出要求：
- 工作流步骤要详细，每个步骤包含：节点类型（准确的n8n节点名称）、配置说明、输入输出、错误处理
- 必须包含错误处理步骤（参数校验、错误响应等）
- 必须包含详细的凭证获取方案（每个需要凭证的节点都要给出获取步骤）
- 技术细节要具体，包含 API 列表、凭据列表（含获取方案）、数据结构
- 使用 Markdown 格式输出，结构清晰、易读，语法正确，标题层级合理

请以Markdown格式返回完整的工作流设计方案和技术方案，格式如下（可根据实际节点适度增减，但必须保持结构完整）：

    ```markdown
    # 工作流需求文档

    ## 一、工作流基本信息

    ### 1.1 工作流名称
    [工作流名称（基于需求描述）]

    ### 1.2 工作流目的
    [工作流目的（50-100字）]

    ### 1.3 触发方式
    [触发方式：Webhook/定时任务/手动触发/其他]

    ### 1.4 业务价值
    [业务价值（为什么需要这个工作流）]

    ## 二、数据流设计

    ### 2.1 输入数据

    **数据来源：** [数据来源说明]

    **数据结构：**

    **必需字段：**
    - [必需字段1]：字段说明
    - [必需字段2]：字段说明

    **可选字段：**
    - [可选字段1]：字段说明
    - [可选字段2]：字段说明

    **数据示例：**
    ```json
    {
      "field1": "示例值1",
      "field2": "示例值2"
    }
    ```

    ### 2.2 输出数据

    **数据去向：** [数据去向说明]

    **数据结构：**
    ```json
    {
      "field1": "示例值1",
      "field2": "示例值2"
    }
    ```

    ### 2.3 数据转换

    [数据转换说明（如有）]

    ## 三、工作流设计

    ### 3.1 工作流概览

    - **总节点数：** [节点数量]
    - **预计搭建时间：** [预计搭建时间（小时，包含测试和错误处理）]
    - **复杂度评估：** [简单/中等/复杂]

    ### 3.2 工作流步骤

    #### 步骤 [步骤编号]：[步骤名称]

    **节点类型：** [n8n节点类型（必须使用准确的n8n节点名称，如：Webhook、Edit Fields、IF、Code、OpenAI、Respond to Webhook、Stop and Error、HTTP Request、Feishu (Lark)、Schedule Trigger等）]

    **节点名称：** [节点名称（自定义，用于工作流中标识）]

    **配置说明：**
    [节点配置说明（详细说明如何配置）]

    **关键配置字段：**
    - [关键配置字段1]：[配置说明]
    - [关键配置字段2]：[配置说明]

    **配置示例：**
    ```
    [配置示例（具体值）]
    ```

    **凭证要求：**
    - 是否需要凭证：[是/否]
    - 凭证类型：[如需要凭证，说明凭证类型和名称（如：OpenAI API Key）]
    - 凭证获取方案：详见"四、技术方案"章节

    **输入数据：**
    [输入数据说明（数据结构、字段）]

    **输出数据：**
    [输出数据说明（数据结构、字段）]

    **下一步骤：** 步骤 [下一步骤编号]

    **错误处理：**
    [错误处理方式（如果此步骤可能出错，说明如何处理）]

    **注意事项：**
    [注意事项（如有）]

    ---

    [重复上述步骤结构，列出所有工作流步骤]

    ### 3.3 错误处理步骤

    #### 错误处理步骤 [步骤编号]：[错误处理步骤名称]

    **触发条件：** [触发条件（什么情况下会触发此错误处理）]

    **处理说明：** [错误处理说明]

    **使用的节点：** [使用的错误处理节点列表（如：IF、Edit Fields、Respond to Webhook、Stop and Error等）]

    ---

    [重复上述结构，列出所有错误处理步骤]

    ## 四、技术方案

    ### 4.1 API列表

    本工作流需要使用的API：

    - [API名称1]：[API说明]
    - [API名称2]：[API说明]

    ### 4.2 凭证获取方案

    #### 凭证：[凭证名称]

    **凭证类型：** [凭证类型（API Key/OAuth/Token/Username Password等）]

    **需要此凭证的节点：** [需要此凭证的节点列表（如：OpenAI、Feishu (Lark)等）]

    **推荐获取方案：** [推荐获取方案（优先推荐最简单、快速、个人可获取的方案）]

    **获取步骤：**
    1. [步骤1：具体操作说明]
    2. [步骤2：具体操作说明]
    3. [步骤3：具体操作说明]

    **所需权限：** [所需权限（如：个人账号/企业管理员/开发者权限等）]

    **成本说明：** [成本说明（免费/付费/按量计费等）]

    **预计获取时间：** [预计获取时间（分钟）]

    **官方文档：** [官方文档链接（如有）]

    **替代方案：**

    **方案名称：** [替代方案名称]

    - **说明：** [替代方案说明]
    - **优点：** [优点]
    - **缺点：** [缺点]
    - **适用场景：** [适用场景]

    [如有多个替代方案，重复上述结构]

    **常见问题及解决方案：**
    [常见问题及解决方案（如有）]

    ---

    [重复上述结构，列出所有需要的凭证]

    ### 4.3 错误处理策略

    **错误处理策略：** [错误处理策略（详细说明）]

    **参数校验步骤：**
    - [参数校验步骤说明1]
    - [参数校验步骤说明2]

    **错误响应格式：**
    ```json
    {
      "error": true,
      "message": "错误信息",
      "code": "错误代码"
    }
    ```

    **使用的错误处理节点：** [使用的错误处理节点列表（如：IF、Edit Fields、Respond to Webhook、Stop and Error等）]

    ### 4.4 测试要点

    **功能测试：**
    - [测试要点1]
    - [测试要点2]

    **错误场景测试：**
    - [错误场景测试1]
    - [错误场景测试2]

    ## 五、替代方案

    [替代方案说明（如有）]

    ---

    **文档生成时间：** [当前时间]
    **评估人：** n8n工作流专家
    ```
```

4. **Settings → Chat Model**
   - 选择与你步骤5/步骤6相同的 Chat Model（例如 DeepSeek）
   - Temperature 推荐 `0.3-0.5`
   - Max Tokens 适当放大，避免长 Markdown 被截断

##### 输出（Markdown 文本）

- 工具2节点**直接输出工作流设计+技术方案的 Markdown 文本**。

### 步骤6.3.1：Set - 统一文档字段（工作流）

- **节点类型**：Edit Fields (Set)
- **节点名称**：`Set - 统一文档字段（工作流）`
- **连接**：`Basic LLM Chain - 生成工作流搭建文档` → `Set - 统一文档字段（工作流）` → `Basic LLM Chain - 性价比评估`
- **配置**：
  - 打开 **Include Other Input Fields**
  - 新增字段 `requirement_doc_markdown`：`={{ $json.output || $json }}`

### 步骤6.4：工具3 - 写入飞书（需求不清晰）

**作用：** 当步骤6评估 `can_generate_doc = false` 时，不再生成需求文档，而是将当前这条“需求不清晰”的请求完整写入飞书多维表，方便后续人工跟进，并在接口层返回“已记录到飞书表格”的提示后结束流程。

- **节点类型：** `Feishu Node Tool`（`n8n-nodes-feishu-lite`，资源 `bitable`，Operation 选择“新增记录/bitable:table:record:add` 等）
- **节点名称：** `Feishu Node Tool`（可自定义，但建议与文档一致，便于在步骤7中引用）
- **触发条件：** `can_generate_doc = false` 的 Routing Rule（来自 `Switch - by can_generate_doc` 的对应分支）

**输入数据来源（建议全部用节点引用显式传入）：**

- **原始需求字段**（来自 `Set - 数据预处理`）：
  - 需求ID：`{{ $('Set - 数据预处理').item.json.order_id }}`
  - 需求描述：`{{ $('Set - 数据预处理').item.json.requirement }}`
  - 报价：`{{ $('Set - 数据预处理').item.json.price }}`
  - 开发周期：`{{ $('Set - 数据预处理').item.json.deadline }}`
  - 客户名称：`{{ $('Set - 数据预处理').item.json.customer_name }}`
  - 联系方式：`{{ $('Set - 数据预处理').item.json.contact }}`
  - 接收时间（毫秒级时间戳）：`{{ $('Set - 数据预处理').item.json.timestamp }}`

- **分类结果**（来自步骤5 `Basic LLM Chain - 需求分类`）：
  - 需求类型：`{{ $('Basic LLM Chain - 需求分类').item.json.output.type }}`

- **澄清分析结果**（来自步骤6 `Basic LLM Chain - 需求澄清`，在当前分支可直接通过 `$json.output` 访问）：
  - 需求清晰度：`{{ $json.output.clarity_score }}`
  - 需求澄清分析：`{{ $json.output.clarification_analysis_markdown }}`
  - 决策理由：`{{ $json.output.decision_reason }}`

**配置步骤：**

1. 在 `Switch - by can_generate_doc` 的 `false` 分支下添加 **Feishu Node Tool** 节点，命名为 `Feishu Node Tool`。
2. 在节点的 **Parameters** 中配置：
   - `Resource`：选择「多维表格」/`bitable`。
   - `Operation`：选择「Create Record」或插件中的 `bitable:table:record:add`。
   - 填写 `多维表格 Token`、`Table ID` 等凭证（与“插入飞书多维表格”章节保持一致）。
3. 在「请求体JSON」字段中点击右侧 **Expression** 按钮，切换为表达式模式，并粘贴下面的示例。

**请求体JSON（Expression 示例，用于写入多维表格）：**

```js
={{ JSON.stringify({
  fields: {
    "需求ID": $('Set - 数据预处理').item.json.order_id,
    // 接收时间：如果多维表该列是“日期”类型，通常使用秒级 Unix 时间戳
    "接收时间": Math.floor(Number($('Set - 数据预处理').item.json.timestamp)),
    "客户名称": $('Set - 数据预处理').item.json.customer_name,
    "联系方式": $('Set - 数据预处理').item.json.contact,
    "需求类型": $('Basic LLM Chain - 需求分类').item.json.output.type,
    "需求描述": $('Set - 数据预处理').item.json.requirement,
    "报价": $('Set - 数据预处理').item.json.price,
    "开发周期": $('Set - 数据预处理').item.json.deadline,
    "需求清晰度": $json.output.clarity_score,
    "决策理由": $json.output.decision_reason,
    "需求澄清分析": $json.output.clarification_analysis_markdown,
    "需求状态": "放弃"
  }
}) }}
```

- 若飞书表字段名不同，请对照修改 `fields` 键名（如 `"需求ID" / "接收时间" / "客户名称"` 等）。
- 如果你的「接收时间」列改为了“日期时间（毫秒）”类型，可以去掉 `/ 1000`，直接传入原始 `timestamp`。

---

### 步骤7：判断是否生成文档

> 说明：在新方案中，“是否生成文档”的分流已由步骤6.1（`Switch - by can_generate_doc`）完成。  
> 本步骤保留为**需求不清晰（can_generate_doc=false）分支**的后续处理：格式化并返回响应，然后结束工作流。

---

### 步骤7.1：格式化需求不清晰响应

**节点类型：** Edit Fields (Set)  
**节点名称：** Set - 格式化需求不清晰响应

#### 配置说明

当需求不清晰（调用了Tool 3）时，格式化返回给客户端的响应数据。

#### 配置步骤

1. 在 `can_generate_doc=false` 分支（工具3写入飞书后）添加 **Set** 节点（或 **Edit Fields** 节点）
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
- 使用`$json.output.字段名`访问当前分支上游节点传递的数据（澄清输出来自步骤6）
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

### 步骤8：性价比评估 + 历史对比推荐度

**节点类型：** 工作流节点组（Set + Basic LLM Chain + Feishu Node + IF + Code/Split In Batches）  
**节点名称（建议命名规范）：** 见下方 8.1～8.7

#### 配置说明


**重要：**\n
- **本步骤只在 `can_generate_doc = true` 时执行**（即在步骤6.2/6.3生成文档，并在步骤6.2.1/6.3.1统一输出 `requirement_doc_markdown` 后进入本步骤）\n
- 如果 `can_generate_doc = false`，流程会在步骤7.2返回响应并结束，不会执行此步骤\n
- **上游输入来源：** `Set - 统一文档字段（纯软件）`（步骤6.2.1）或 `Set - 统一文档字段（工作流）`（步骤6.3.1）（互斥分支，都会输出 `requirement_doc_markdown`）
- **步骤8完成后流程结束：** 步骤8由多个普通节点 + Basic LLM Chain 节点完成（读取、对比、更新、插入），不需要后续节点（步骤9、10、11）
- 本步骤需要访问前面所有步骤的输出数据
- 可以访问 `requirement_doc_markdown` 字段（Markdown格式的需求文档；通常可从上一节点 `$json.output.requirement_doc_markdown` 获取，若你的工具输出路径不同请按实际调整）
- 推荐使用节点引用访问步骤6的澄清输出（避免依赖当前节点的 `$json` 是否携带步骤6字段）
- **本步骤包含两个Feishu工具：**
  - **工具1（读取工具）**：读取历史需求数据（最近30天且需求状态=未完成）
  - **工具2（更新/插入工具）**：更新历史需求的对比推荐度，并插入新需求数据

#### 详细搭建步骤

##### 8.1：Basic LLM Chain - 性价比评估（只输出性价比分数）

- **节点类型**：Basic LLM Chain
- **节点名称**：`Basic LLM Chain - 性价比评估`
- **连接**：`Set - 统一文档字段（纯软件）`（步骤6.2.1）与 `Set - 统一文档字段（工作流）`（步骤6.3.1）都连接到该 Basic LLM Chain（多输入，分支互斥，不会重复执行）
- **System Message**：
  - 直接粘贴以下 **System Prompt（已按本工作流输入字段 + 输出Schema改写，可直接用于节点）**：

```text
你是一位资深的产品与技术顾问，擅长评估“接单项目”的性价比与风险。你的目标是：客观、保守、可执行。

你将收到一段用户消息：
- 需求类型：{{ $('Basic LLM Chain - 需求分类').first().json.output.type }}
- 需求描述：{{ $('Set - 数据预处理').first().json.requirement }}
- 报价：{{ $('Set - 数据预处理').first().json.price || '未提供' }}
- 开发周期：{{ $('Set - 数据预处理').first().json.deadline || '未提供' }}
- 需求清晰度（0-10）：{{ $('Basic LLM Chain - 需求澄清').first().json.output.clarity_score || '待评估' }}
- 需求澄清分析：{{ $('Basic LLM Chain - 需求澄清').first().json.output.clarification_analysis_markdown || '' }}
- 需求文档：{{ $json.requirement_doc_markdown || '' }}

请你基于以上信息，从 5 个维度给出 1-10 分的评分（分数越高越“更适合接/更划算/更可控”）：

1) clarity_score（需求清晰度）
- 优先使用用户消息中给出的清晰度分数
- 如果输入是 0-10：请换算/约束到 1-10（例如：0视为1；其余四舍五入到1位小数后再限制在1-10）
- 如果未提供：根据“需求描述 + 澄清分析”保守估计，信息缺失越多分越低

2) tech_match_score（技术匹配度：与你常用栈的匹配程度）
- 10：基本完全可用 Vue3 / uni-app / Node.js(Koa/Express) 解决，风险可控
- 7-9：大体匹配，少量新技术/第三方可快速掌握
- 4-6：需要引入较多不熟悉组件/平台/深度集成，存在明显学习与踩坑成本
- 1-3：高度不匹配或需要重度依赖陌生领域（保守给分）

3) price_score（价格合理性）
- 如果未提供报价：给 5 分（中性），并在 risk_summary 里标注“报价未提供”
- 如果提供报价：结合需求范围/复杂度/交付物，评估“价格是否覆盖成本+风险”，偏低则降分

4) time_score（时间合理性）
- 如果未提供开发周期：给 6 分（偏中性），并在 risk_summary 里标注“周期未提供”
- 如果提供周期：结合需求范围与复杂度判断是否可交付；越紧张分越低

5) complexity_score（复杂度可控性）
- 注意：此分数越高表示“越简单/越可控”（与‘复杂度越高越难’的直觉相反，便于统一加权）
- 9-10：范围清晰、边界明确、集成少、流程直
- 6-8：中等复杂，模块较多但可拆分、风险可管理
- 3-5：逻辑复杂/集成多/异常场景多，风险偏高
- 1-2：高度不确定或系统性复杂，交付风险很大

综合评分 overall_score（0-10）请按加权平均计算并给到 1 位小数：
overall_score = 0.25*clarity_score + 0.25*tech_match_score + 0.20*price_score + 0.15*time_score + 0.15*complexity_score
并限制在 0-10 范围内。

推荐级别 recommend_level 规则：
- strong_recommend：overall_score >= 8.5 且 min(五项) >= 7
- recommend：overall_score >= 7.0 且 min(五项) >= 6
- normal：overall_score >= 5.0
- not_recommend：overall_score < 5.0，或存在重大不可控风险（如需求边界缺失/关键依赖不可得/周期极端不合理）

风险摘要 risk_summary：
- 1-2 句，点出最关键的 2-4 个风险点/不确定点（缺信息也算风险）

建议 suggestion：
- 给出可执行建议（例如：需要补充哪些信息、如何拆分范围、如何调整报价/周期、优先级建议、是否建议先做 PoC）

输出要求（极其重要）：
- 只输出“一个JSON对象”，不要输出任何解释、Markdown、前后缀文本
- JSON字段必须且只能包含：
  clarity_score, tech_match_score, price_score, time_score, complexity_score, overall_score, recommend_level, risk_summary, suggestion
- 评分字段为 number；recommend_level 为 string；risk_summary/suggestion 为 string
```
- **Prompt (User Message，Expression 示例)**：

```
需求类型：{{ $('Basic LLM Chain - 需求分类').first().json.output.type }}
需求描述：{{ $('Set - 数据预处理').first().json.requirement }}
报价：{{ $('Set - 数据预处理').first().json.price || '未提供' }}
开发周期：{{ $('Set - 数据预处理').first().json.deadline || '未提供' }}
需求清晰度：{{ $('Basic LLM Chain - 需求澄清').first().json.output.clarity_score || '待评估' }}
需求澄清分析：{{ $('Basic LLM Chain - 需求澄清').first().json.output.clarification_analysis_markdown || '' }}
需求文档（Markdown）：{{ $json.requirement_doc_markdown || '' }}
```

- **Structured Output Parser Schema（建议）**：
  - 直接复制粘贴下面这份 JSON Schema：

```json
{
  "type": "object",
  "additionalProperties": false,
  "required": [
    "clarity_score",
    "tech_match_score",
    "price_score",
    "time_score",
    "complexity_score",
    "overall_score",
    "recommend_level",
    "risk_summary",
    "suggestion"
  ],
  "properties": {
    "clarity_score": {
      "type": "number",
      "minimum": 1,
      "maximum": 10,
      "description": "需求清晰度（1-10，越高越清晰）"
    },
    "tech_match_score": {
      "type": "number",
      "minimum": 1,
      "maximum": 10,
      "description": "技术匹配度（1-10，越高越匹配）"
    },
    "price_score": {
      "type": "number",
      "minimum": 1,
      "maximum": 10,
      "description": "价格合理性（1-10，越高越合理/更划算）"
    },
    "time_score": {
      "type": "number",
      "minimum": 1,
      "maximum": 10,
      "description": "时间合理性（1-10，越高越合理/可交付）"
    },
    "complexity_score": {
      "type": "number",
      "minimum": 1,
      "maximum": 10,
      "description": "复杂度可控性（1-10，越高越简单/可控）"
    },
    "overall_score": {
      "type": "number",
      "minimum": 0,
      "maximum": 10,
      "description": "综合评分（0-10）"
    },
    "recommend_level": {
      "type": "string",
      "enum": [
        "strong_recommend",
        "recommend",
        "normal",
        "not_recommend"
      ],
      "description": "推荐等级"
    },
    "risk_summary": {
      "type": "string",
      "minLength": 1,
      "description": "关键风险摘要（1-2句）"
    },
    "suggestion": {
      "type": "string",
      "minLength": 1,
      "description": "可执行建议"
    }
  }
}
```

##### 8.2：Feishu Tool - 读取历史需求（records）

- **节点类型**：Feishu Node Tool（`bitable`，查询/列出记录）
- **节点名称**：`Feishu Tool - 读取历史需求`
- **连接**：`Basic LLM Chain - 性价比评估` → `Feishu Tool - 读取历史需求`
- **配置要点**：
  - 筛选：最近30天 + 需求状态=未完成
  - **排序**：按「对比推荐度」升序（1=最优先，2=第二…；即按当前优先级从高到低；步骤 8.4 可直接使用此顺序做插入定位，无需再排序）
  - `field_names`：只取对比推荐度需要的字段（需求ID、接收时间、需求状态、对比推荐度、综合评分等），排除“需求文档”等长字段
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
      "field_name": "对比推荐度",
      "desc": false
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
- 以上字段列表是根据对比算法和排名算法的需求确定的
- 所有对比维度必需的字段都已包含
- 排除了"需求文档"字段，因为内容过长且不是对比分析的核心字段
- 如果缺少任何必需字段，将无法完成准确的对比分析和排名
- 字段名必须与飞书表格的列名完全一致

**工具输出数据（飞书多维表格列表接口实际返回）：**

节点返回为**数组，首项**为接口完整响应，结构如下（后续表达式均基于「当前项 = 该首项」）：

```json
[
  {
    "code": 0,
    "data": {
      "has_more": false,
      "items": [
        {
          "record_id": "recv9zNti5Cu15",
          "fields": {
            "需求ID": [{ "text": "workflow_analysis_auto_1769580813363", "type": "text" }],
            "接收时间": 1769580813363,
            "需求状态": [{ "text": "未完成", "type": "text" }],
            "对比推荐度": 1,
            "综合评分": 7.95,
            "需求清晰度": 8,
            "技术匹配度": 9,
            "价格合理性": 7,
            "时间合理性": 8,
            "项目复杂度": 8,
            "推荐度": [{ "text": "推荐", "type": "text" }],
            "客户名称": [{ "text": "未知", "type": "text" }],
            "需求类型": [{ "text": "工作流搭建", "type": "text" }],
            "需求描述": [{ "text": "...", "type": "text" }],
            "报价": [{ "text": "30天", "type": "text" }],
            "开发周期": [{ "text": "30天", "type": "text" }],
            "联系方式": [{ "text": "未提供", "type": "text" }],
            "决策理由": [{ "text": "...", "type": "text" }],
            "需求澄清分析": [{ "text": "...", "type": "text" }]
          }
        }
      ],
      "total": 1
    },
    "msg": "success"
  }
]
```

- **历史记录列表**：`data.items`（数组），每条元素含 `record_id`（字符串，如 `"recv9zNti5Cu15"`）和 `fields`（对象）。
- **fields 取值**：数值类字段（如 综合评分、对比推荐度）为数字；文本类为数组 `[{ "text": "xxx", "type": "text" }]`，使用时需取 `field[0].text`。
- **空数据**：无符合条件数据时 `data.items` 为空数组 `[]`。

##### 8.3：IF - 历史需求是否为空？

- **节点类型**：IF
- **节点名称**：`IF - 历史需求是否为空？`
- **连接**：`Feishu Tool - 读取历史需求` → `IF - 历史需求是否为空？`
- **条件（Expression）**：`={{ !$json.data?.items || $json.data.items.length === 0 }}`
  - 说明：飞书返回在 `data.items` 中，无数据时为空数组。
- **True 分支（为空）**：直接连接到 `Feishu Tool - 插入新需求`
- **False 分支（不为空）**：连接到 `Basic LLM Chain - 对比推荐度分析`

##### 8.4：Basic LLM Chain - 对比推荐度分析（输出更新清单）

- **节点类型**：Basic LLM Chain
- **节点名称**：`Basic LLM Chain - 对比推荐度分析`
- **连接**：`IF - 历史需求是否为空？(False)` → `Basic LLM Chain - 对比推荐度分析`

- **配置说明**  
  本步骤在「已有历史需求」时执行：根据**当前需求性价比评估结果**与**飞书返回的历史需求列表（data.items）**，计算当前需求在历史中的推荐度排名（current_rank），并判断是否需要更新历史记录的对比推荐度；若需要，则输出待更新列表（record_id + new_rank），供步骤 8.6 批量写回飞书。  
  **输入**：上游为「Feishu Tool - 读取历史需求」经 IF 后的 False 分支，故当前项含 `data.items`（每条含 `record_id`、`fields`）；另需引用步骤 8.1「Basic LLM Chain - 性价比评估」的 `output`。  
  **输出**：结构化 JSON（current_rank、need_update_history、history_updates），供后续 IF 与 Code/Feishu 使用。

- **配置步骤**

1. **添加 Basic LLM Chain 节点**  
   - 在 `IF - 历史需求是否为空？` 的 **False** 分支后添加 **Basic LLM Chain** 节点。  
   - 节点名称：`Basic LLM Chain - 对比推荐度分析`。

2. **Parameters → Prompt**  
   - 选择 **Define below**，切到 **Expression** 模式。  
   - 在 Prompt（User Message）中填入下面「Prompt (User Message，Expression 示例）」中的整段表达式（含两处 `JSON.stringify` 的引用）。

3. **Require Specific Output Format**  
   - 开启 **Require Specific Output Format**，在 Output Parser 连接点挂载 **Structured Output Parser**，Schema 使用下面「Structured Output Parser Schema」中的 JSON。

4. **Chat Model**  
   - 在 Chat Model 连接点挂载与步骤 8.1 相同的模型（如 DeepSeek Chat Model），凭证与 8.1 一致即可。

5. **System Message（可选但推荐）**  
   - 若节点支持 System Message，可粘贴下面「System Message」中的内容，便于模型稳定输出 JSON。

- **System Message**（可直接粘贴到节点的 System Message，保证只输出 JSON 且对比推荐度逻辑正确；逻辑参考 Agent 版「从高到低插入定位」与「排名最低则不更新」）：

```text
你是接单排期助手。任务：根据「当前需求性价比评分」和「历史需求列表」快速算出对比推荐度排名，并仅在有历史项排名变化时输出更新列表。

一、输入
- 当前需求评分：JSON，含 overall_score、recommend_level、clarity_score、tech_match_score、price_score、time_score、complexity_score 等。
- 历史需求：数组，每项含 record_id（字符串，如 "recv9zNti5Cu15"）和 fields。fields 中数值类（综合评分、对比推荐度、需求清晰度、技术匹配度、价格合理性、时间合理性、项目复杂度）为数字；文本类可能为 [{ "text": "xxx", "type": "text" }]，比较时只用数字字段即可。

二、综合得分（用于排序，与上游「性价比评估」节点使用的加权公式一致）
- 加权公式：综合得分 = 0.40×综合评分 + 0.20×价格合理性 + 0.15×时间合理性 + 0.15×技术匹配度 + 0.10×需求清晰度。
- 当前需求：用当前需求评分中的 overall_score、price_score、time_score、tech_match_score、clarity_score 代入（无则用 0 或合理默认）。
- 历史需求：用 fields 中的 综合评分、价格合理性、时间合理性、技术匹配度、需求清晰度 代入。

三、对比推荐度算法（优化：历史列表已按对比推荐度升序，直接使用并做插入定位）
- **前置说明**：本节点接收到的历史需求列表，已由上游按「对比推荐度」升序排列（1=最优先，2=第二…），即当前优先级从高到低，可直接使用此顺序，无需再排序。
- **算法步骤**：
  1. 计算当前需求的综合得分（加权公式：0.40×overall_score + 0.20×price_score + 0.15×time_score + 0.15×tech_match_score + 0.10×clarity_score）。
  2. 计算每条历史需求的综合得分（加权公式：0.40×综合评分 + 0.20×价格合理性 + 0.15×时间合理性 + 0.15×技术匹配度 + 0.10×需求清晰度）。
  3. **插入定位（从高到低比较，找到位置即停）**：
     - **名次定义**：名次 N 指该条历史在飞书中的当前对比推荐度，即 **fields.对比推荐度**（第 1 条为 1，第 2 条为 2…），不是数组下标。
     - 从第 1 条历史需求开始比较：若当前需求综合得分 **严格大于** 该历史需求综合得分，则当前需求排名 = 该历史的 fields.对比推荐度（即 N），该历史及之后所有历史的新名次依次为 N+1、N+2、…，并**停止比较**。
     - 若当前需求综合得分 **等于** 该历史综合得分，则视为当前需求排在该条之后，**继续与下一条比较**（只有严格大于才插入到该条之前）。
     - 若比较完所有历史仍未插入，则当前需求排名 = 历史数量 + 1（即最后一名）。
  4. 根据插入位置，为「当前 + 所有历史」赋予**互不重复**的名次 1～N，得到每条的新 对比推荐度（任意两条记录的新排名不得相同）。

四、是否需要更新历史（重要：尽快判断，先判断是否排最后）
- **硬规则（优先）**：当 current_rank = 历史数量 + 1（即当前需求排最后一名）时，**必须** need_update_history = false，history_updates = []，**不得输出任何 history_updates 项**。此时所有历史的名次都不变，无需写回飞书；若误输出更新项会导致飞书中出现重复排名（如两条都为 2）。
- 若当前需求排名 = 历史数量 + 1：同上，need_update_history = false，history_updates = []。
- **仅当** current_rank ≤ 历史数量（当前需求插在中间或前面）时，才可能 need_update_history = true；此时至少有一条历史的名次会后移，history_updates = 所有「新排名 ≠ 原 fields.对比推荐度」的历史项，每项 { record_id, new_rank }，record_id 必须原样使用该历史项的 record_id。
- **唯一性约束**：history_updates 中每条记录的 new_rank 必须**互不相同**，且与 current_rank 一起构成 1～N 的连续排名；不得出现两条记录同为 2 等重复情况，写入飞书后表中任意两条记录的对比推荐度不能相同。

五、输出含义与格式
- current_rank：当前需求在 1～N 中的名次（即当前需求的对比推荐度）。
- need_update_history：仅当 current_rank ≤ 历史数量且存在历史项新排名 ≠ 原对比推荐度时为 true；**当 current_rank = 历史数量 + 1 时必为 false**。
- history_updates：仅包含需要写回飞书的历史项，每项仅含 record_id（string）、new_rank（number）；**当 current_rank = 历史数量 + 1 时必须为 []**；否则每条记录的 new_rank 必须互不相同；无需更新时为 []。
- 只输出一个 JSON 对象，不要任何解释、Markdown 或前后缀。
```

- **Prompt (User Message，Expression 示例)**  
  将以下整段作为 User Message（Expression 模式），使模型同时拿到「当前需求评分」和「历史需求列表」：

```
当前需求评分（性价比评估输出）：
{{ JSON.stringify($('Basic LLM Chain - 性价比评估').first().json.output || {}) }}

历史需求（飞书 data.items，每条含 record_id、fields）：
{{ JSON.stringify($json.data?.items || []) }}

请输出：
1) current_rank（当前需求对比推荐度排名，1 为最高优先级）
2) need_update_history（是否需要更新历史需求的对比推荐度）
3) history_updates（如需更新，列出每条需更新记录的 record_id 和 new_rank；record_id 必须使用上述每条历史项的 record_id
```

- **Structured Output Parser Schema（建议）**  
  直接复制下面 JSON 到 Structured Output Parser 的 Schema 配置中：

```json
{
  "type": "object",
  "additionalProperties": false,
  "required": [
    "current_rank",
    "need_update_history",
    "history_updates"
  ],
  "properties": {
    "current_rank": {
      "type": "number",
      "minimum": 1,
      "description": "当前需求在历史中的推荐度排名，1 为最高优先级"
    },
    "need_update_history": {
      "type": "boolean",
      "description": "是否需要更新历史需求的对比推荐度"
    },
    "history_updates": {
      "type": "array",
      "description": "待更新的历史记录列表，每项含 record_id 与 new_rank",
      "items": {
        "type": "object",
        "required": ["record_id", "new_rank"],
        "properties": {
          "record_id": {
            "type": "string",
            "description": "飞书多维表格记录的 record_id，如 recv9zNti5Cu15"
          },
          "new_rank": {
            "type": "number",
            "minimum": 1,
            "description": "更新后的对比推荐度排名"
          }
        }
      }
    },
    "analysis_markdown": {
      "type": "string",
      "description": "可选，对比与排名的简要说明"
    }
  }
}
```

- **注意事项**  
  - 本节点仅在「历史需求非空」时执行，上游 IF 已保证 `$json.data?.items` 非空。  
  - `history_updates` 中的 `record_id` 必须与飞书「读取历史需求」返回的 `data.items[].record_id` 一致，步骤 8.6 的更新节点会据此写回飞书。  
  - 若不需要更新历史，将 `need_update_history` 设为 `false`、`history_updates` 设为 `[]` 即可。

##### 8.4.1：Code - 修正对比推荐度输出（排最后时强制不更新）

- **节点类型**：Code
- **节点名称**：`Code - 修正对比推荐度输出`
- **连接**：`Basic LLM Chain - 对比推荐度分析` → `Code - 修正对比推荐度输出` → `IF - need_update_history？`
- **作用**：当当前需求排最后一名（current_rank = 历史数量 + 1）时，强制将 need_update_history 设为 false、history_updates 设为 []，避免模型误输出导致飞书出现重复排名；其余情况透传 LLM 输出。
- **代码（Run Once for All Items 可勾选）**：

```javascript
const item = $input.first().json;
const output = item?.output || item;
const historyCount = $('Feishu Tool - 读取历史需求').first().json?.data?.items?.length ?? 0;

if (output && typeof output.current_rank === 'number' && output.current_rank === historyCount + 1) {
  return [{
    json: {
      output: {
        ...output,
        need_update_history: false,
        history_updates: []
      }
    }
  }];
}

return $input.all();
```

- **输出**：与 8.4 结构一致（`output.current_rank`、`output.need_update_history`、`output.history_updates`），下游 **IF、8.6、8.7、步骤9** 均从本节点取对比推荐度相关结果（见下文节点引用）。

##### 8.5：IF - need_update_history？

- **节点类型**：IF
- **节点名称**：`IF - need_update_history？`
- **连接**：`Code - 修正对比推荐度输出` → `IF - need_update_history？`
- **条件（Expression）**：`={{ $json.output.need_update_history === true }}`
- **False 分支**：直接连接到 `Feishu Tool - 插入新需求`
- **True 分支**：连接到“更新历史”流程（步骤8.6）

##### 8.6：批量更新历史对比推荐度（Feishu 多维表格 批量更新记录）

- **节点**：仅需一个 **Feishu Tool - 批量更新历史对比推荐度** 节点。
- **说明**：步骤 8.4.1「Code - 修正对比推荐度输出」已输出修正后的 `history_updates`（排最后时为空数组），本节点直接引用并转为飞书「批量更新记录」所需的 `records` 格式（每项需 `record_id` + `fields`），一次请求更新多条。

---

**Feishu Tool - 批量更新历史对比推荐度**

- **节点类型**：Feishu Node（多维表格）
- **节点名称**：`Feishu Tool - 批量更新历史对比推荐度`
- **连接**：`IF - need_update_history？(True)` → `Feishu Tool - 批量更新历史对比推荐度` → `Feishu Tool - 插入新需求`

**配置步骤：**

1. **添加 Feishu 节点**  
   - 在 `IF - need_update_history？` 的 **True** 分支后添加 **Feishu** 节点。  
   - 节点名称：`Feishu Tool - 批量更新历史对比推荐度`。

2. **Resource / Operation**  
   - **Resource**：选择「多维表格」/ `bitable`。  
   - **Operation**：选择「**多维表格 批量更新记录**」/ `Batch Update Records`（注意：不是「更新记录」单条，也不是「更新字段」；「更新字段」是改列定义，不是改记录值）。

3. **凭证与表格标识**  
   - **多维表格 Token（App Token）**、**Table ID**：与「读取历史需求」「插入新需求」使用同一张多维表格，凭证保持一致（见文档中飞书多维表格凭证章节）。

4. **请求体：直接引用 8.4.1 的 history_updates 并组装 records**  
   - 飞书接口要求请求体为 `{ "records": [ { "record_id": "xxx", "fields": { "对比推荐度": 值 } }, ... ] }`。  
   - 8.4.1（Code - 修正对比推荐度输出）已输出修正后的 `history_updates`（排最后时为空数组），只需在表达式中将 `new_rank` 包成 `fields: { "对比推荐度": new_rank }` 即可。  
   - 在 Feishu 节点中用于传入「记录列表」或「Request Body」的参数字段，使用 **Expression**，例如：

**若节点接受完整 Request Body（JSON 字符串）：**

```js
={{ JSON.stringify({ records: ($('Code - 修正对比推荐度输出').first().json.output?.history_updates || []).map(u => ({ record_id: u.record_id, fields: { "对比推荐度": u.new_rank } })) }) }}
```

**若节点有单独的 Records 字段（需传入数组）：**

```js
={{ ($('Code - 修正对比推荐度输出').first().json.output?.history_updates || []).map(u => ({ record_id: u.record_id, fields: { "对比推荐度": u.new_rank } })) }}
```

   - 确保「对比推荐度」的列名与飞书表格中的列名完全一致（多为中文「对比推荐度」）；若表中列名不同，将上述表达式里的 `"对比推荐度"` 改为实际列名。

5. **执行与后续**  
   - 执行后，飞书会一次性更新 `records` 中所有记录的「对比推荐度」字段。  
   - 本节点输出为飞书接口返回；执行成功后连线接到「Feishu Tool - 插入新需求」。

**注意事项：**

- 数据来源为 8.4.1（Code - 修正对比推荐度输出）的 `output.history_updates`（排最后时已修正为空数组）。  
- 仅当 `need_update_history === true` 时才会进入本分支，此时 `history_updates` 非空；若接口对空 `records` 有特殊要求，以飞书文档为准。

##### 8.7：Feishu Tool - 插入新需求（统一终点，多输入但只执行一次）

- **节点类型**：Feishu Node Tool（插入记录）
- **节点名称**：`Feishu Tool - 插入新需求`
- **连接（多输入汇聚）**：
  - `IF - 历史需求是否为空？(True)` → 插入
  - `IF - need_update_history？(False)` → 插入
  - `Feishu Tool - 批量更新历史对比推荐度` 完成后 → 插入

- **请求体 JSON（Expression 示例，用于插入新需求到多维表格）**  
  本节点为「可生成文档」分支的终点，字段来源为：Set - 数据预处理、各 Basic LLM Chain 输出、当前项的 `requirement_doc_markdown`。若飞书表列名不同，请对照修改 `fields` 键名。

```js
={{ JSON.stringify({
  fields: {
    "需求ID": $('Set - 数据预处理').first().json.order_id,
    "接收时间": Math.floor(Number($('Set - 数据预处理').first().json.timestamp)),
    "客户名称": $('Set - 数据预处理').first().json.customer_name || '',
    "联系方式": $('Set - 数据预处理').first().json.contact || '',
    "需求类型": $('Basic LLM Chain - 需求分类').first().json.output.type,
    "需求描述": $('Set - 数据预处理').first().json.requirement,
    "报价": $('Set - 数据预处理').first().json.price || '',
    "开发周期": $('Set - 数据预处理').first().json.deadline || '',
    "需求清晰度": $('Basic LLM Chain - 需求澄清').first().json.output.clarity_score,
    "决策理由": $('Basic LLM Chain - 需求澄清').first().json.output.decision_reason || '',
    "需求澄清分析": $('Basic LLM Chain - 需求澄清').first().json.output.clarification_analysis_markdown || '',
    "技术匹配度": $('Basic LLM Chain - 性价比评估').first().json.output.tech_match_score,
    "价格合理性": $('Basic LLM Chain - 性价比评估').first().json.output.price_score,
    "时间合理性": $('Basic LLM Chain - 性价比评估').first().json.output.time_score,
    "项目复杂度": $('Basic LLM Chain - 性价比评估').first().json.output.complexity_score,
    "综合评分": $('Basic LLM Chain - 性价比评估').first().json.output.overall_score,
    "推荐度": $('Basic LLM Chain - 性价比评估').first().json.output.recommend_level || '',
    "对比推荐度": $if($('Code - 修正对比推荐度输出').isExecuted, $('Code - 修正对比推荐度输出').first().json.output.current_rank, 1),
    "需求文档": $json.requirement_doc_markdown || '',
    "需求状态": "未完成"
  }
}) }}
```

- **字段说明**：  
  - 基础与澄清：需求ID、接收时间、客户/联系方式、需求类型、需求描述、报价、开发周期、需求清晰度、决策理由、需求澄清分析（与步骤 6.4 一致，此处用 `.first()` 因多分支汇聚）。  
  - 性价比与推荐：技术匹配度、价格合理性、时间合理性、项目复杂度、综合评分、推荐度、对比推荐度（来自步骤 8.1 与 8.4.1；**历史需求为空时** 8.4/8.4.1 未执行，对比推荐度用 `$if(…isExecuted, …, 1)` 取默认值 1，避免“节点未执行”报错）。  
  - 需求文档：`$json.requirement_doc_markdown`（由步骤 6.2.1/6.3.1 的 Set 统一后沿链路透传）。  
  - 需求状态：新插入固定为 `"未完成"`。  
- 若「接收时间」列为日期时间（秒），可改为 `Math.floor(Number($('Set - 数据预处理').first().json.timestamp) / 1000)`。

---

### 步骤9：格式化响应并返回

前序步骤（步骤8的性价比评估 + 读取历史需求 + 对比推荐度分析 + 是否更新历史 + 更新/插入飞书）完成后，步骤9负责基于已有结果**格式化响应并返回给客户端**。

#### 步骤9a：Set - 格式化响应

**节点类型：** Edit Fields (Set)  
**节点名称：** Set - 格式化响应

##### 配置说明

使用Set节点组装最终响应格式，通过节点引用获取各个步骤的数据。

##### 配置步骤

1. 在步骤8的最终写入节点（`Feishu Tool - 插入新需求`）后添加 **Set** 节点（或 **Edit Fields** 节点）
2. 节点名称：`Set - 格式化响应`
3. 在 **Fields to Set**（或 **Values to Set**）中添加以下字段：

| 字段名 | 表达式 | 说明 |
|--------|--------|------|
| success | `true` | 固定值，表示操作成功 |
| message | `性价比评估与对比推荐度分析完成，数据已写入飞书表格` | 固定值，成功消息 |
| order_id | `={{ $('Set - 数据预处理').item.json.order_id }}` | 从步骤2获取需求ID |
| customer_name | `={{ $('Set - 数据预处理').item.json.customer_name }}` | 从步骤2获取客户名称 |
| requirement | `={{ $('Set - 数据预处理').item.json.requirement }}` | 从步骤2获取需求描述 |
| type | `={{ $('Basic LLM Chain - 需求分类').item.json.output.type }}` | 从步骤5获取需求分类 |
| clarity_score | `={{ $('Basic LLM Chain - 需求澄清').item.json.output.clarity_score }}` | 从步骤6获取需求清晰度 |
| can_generate_doc | `={{ $('Basic LLM Chain - 需求澄清').item.json.output.can_generate_doc }}` | 从步骤6获取是否可生成文档 |
| overall_score | `={{ $('Basic LLM Chain - 性价比评估').item.json.output.overall_score }}` | 步骤8.1性价比综合评分 |
| recommend_level | `={{ $('Basic LLM Chain - 性价比评估').item.json.output.recommend_level }}` | 步骤8.1性价比推荐等级 |
| current_rank | `={{ $if($('Code - 修正对比推荐度输出').isExecuted, $('Code - 修正对比推荐度输出').item.json.output.current_rank, 1) }}` | 步骤8.4.1对比推荐度排名；历史需求为空则为1（未执行对比分析时用默认值） |
| requirement_doc_markdown | `={{ $json.requirement_doc_markdown || '' }}` | 若希望返回文档，请确保文档字段沿链路透传（见步骤8.1/8.2 Set节点） |

##### 输出数据

Set节点输出的格式化数据：
```json
{
  "success": true,
  "message": "性价比评估与对比推荐度分析完成，数据已写入飞书表格",
  "order_id": "ORDER-2026-01-25-1234",
  "customer_name": "张三",
  "requirement": "开发一个商城小程序...",
  "type": "纯软件开发",
  "clarity_score": 8,
  "can_generate_doc": true,
  "overall_score": 7.4,
  "recommend_level": "recommend",
  "current_rank": 1,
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
  "message": "性价比评估与对比推荐度分析完成，数据已写入飞书表格",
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
分类结果：{{ $('Basic LLM Chain - 需求分类').item.json.output.type }}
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

在每个 **Basic LLM Chain** 节点后添加 Set 节点，合并模型输出和原始数据。

**重要限制：**
- Set节点的"Include Other Input Fields"只能保留**当前输入项**的数据
- 不能自动获取更早节点的数据
- 如果需要合并更早的数据，必须在Set节点中手动使用节点引用

**配置示例：**
```
Fields to Set:
- clarification_analysis_markdown: {{ $json.output.clarification_analysis_markdown }}
- requirement: {{ $('Set - 数据预处理').item.json.requirement }}
- type: {{ $('Basic LLM Chain - 需求分类').item.json.output.type }}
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
- 步骤6（Basic LLM Chain - 需求澄清）：使用节点引用访问原始数据和分类结果
- 步骤7（IF - 判断是否生成文档）：直接使用`$json.output.can_generate_doc`访问步骤6的输出
- 步骤8（Basic LLM Chain - 评估）：使用节点引用访问原始数据，使用`$json.output.字段名`访问步骤6的输出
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
  - Tool 1: Basic LLM Chain - 生成纯软件开发文档（配置 Prompt、System Message、Chat Model；输出经 Set 节点统一为 `requirement_doc_markdown`）
  - Tool 2: Basic LLM Chain - 生成工作流搭建文档（配置 Prompt、System Message、Chat Model；输出经 Set 节点统一为 `requirement_doc_markdown`）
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
                                5. Basic LLM Chain(分类)
→ 6. Basic LLM Chain(澄清，仅输出结构化结果)
    ├─ Tool 1: 生成纯软件开发文档
    ├─ Tool 2: 生成工作流搭建文档
    └─ Tool 3: Feishu Node Tool（n8n-nodes-feishu-lite，需求不清晰）
→ 7. Switch(按 can_generate_doc + type 分流)
    ├─ False: 7.1. Set(格式化响应) → 7.2. Respond to Webhook(返回响应，结束)
    └─ True: 8. Basic LLM Chain(评估) + Feishu工具
        ├─ Feishu Tool 1: 读取历史需求（最近30天且需求状态=未完成）
        ├─ Basic LLM Chain: 评估当前需求 → 对比分析 → 生成对比推荐度排名
        └─ Feishu Tool 2: 更新历史需求的对比推荐度 + 插入新需求数据
    → (可选) 8.1. Respond to Webhook(返回成功响应)
```

**注意：** 
- 步骤6（Basic LLM Chain - 需求澄清）为单次生成节点，只输出结构化澄清结果
- 步骤6使用节点引用访问原始数据：`{{ $('Set - 数据预处理').item.json.requirement }}`
- 步骤7（IF - 判断是否生成文档）根据`can_generate_doc`字段决定流程走向，直接使用`$json.output.can_generate_doc`访问步骤6的输出
- can_generate_doc = false 分支会写入飞书并返回响应结束
- can_generate_doc = true 分支会继续执行步骤8（评估 + 历史对比 + 写入）
- **步骤8完成数据操作：** 由普通节点 + Basic LLM Chain 节点完成读取、对比、更新、插入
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
- **获取模型输出数据（Basic LLM Chain）：** `={{ $json.output.字段名 }}`
  - 例如：`={{ $json.output.type }}`、`={{ $json.output.clarification_analysis_markdown }}`
  - Basic LLM Chain 通常只输出模型结果（在`output`字段中）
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
