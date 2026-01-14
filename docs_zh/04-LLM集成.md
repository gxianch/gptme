# gptme LLM 集成与对话管理

## LLM 集成概览

gptme 的 LLM 集成层是其智能对话能力的核心，通过统一的抽象接口支持多种 LLM 提供商，同时实现了智能的对话管理、上下文优化和提示工程策略。这一层将复杂的 LLM 调用细节封装起来，为上层应用提供简洁、统一的接口。

### 核心特性

- **多提供商支持**：OpenAI、Anthropic、自定义提供商
- **统一接口抽象**：隐藏提供商差异，提供一致的调用方式
- **智能对话管理**：消息结构化、历史管理、上下文压缩
- **提示工程优化**：系统提示、教训注入、自适应压缩
- **成本感知优化**：缓存策略、Token 计算、价格集成
- **流式响应支持**：实时生成和中断处理

## 提供商适配架构

### 1. 整体架构设计

```
┌─────────────────────────────────────────────────────────┐
│                    LLM 统一接口层                         │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────┐ │
│  │   reply()       │  │   stream()      │  │   消息处理  │ │
│  │   (统一接口)     │  │   (流式响应)     │  │   (消息格式) │ │
│  └─────────────────┘  └─────────────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────┐
│                    提供商适配层                           │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────┐ │
│  │   OpenAI 适配器 │  │  Anthropic 适配器│  │  自定义适配器│ │
│  │ (llm_openai.py) │  │(llm_anthropic.py)│  │ (自定义实现) │ │
│  └─────────────────┘  └─────────────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────┐
│                    模型管理层                             │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────┐ │
│  │   模型定义      │  │   提供商配置    │  │   模型验证  │ │
│  │  (models.py)    │  │   (配置管理)     │  │ (validate)  │ │
│  └─────────────────┘  └─────────────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────┐
│                    基础设施层                             │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────┐ │
│  │   API 客户端    │  │   错误处理      │  │   重试机制  │ │
│  │   (HTTP 客户端)  │  │   (异常管理)     │  │ (指数退避)   │ │
│  └─────────────────┘  └─────────────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────────┘
```

### 2. 核心接口定义

#### 2.1 统一接口 (llm/__init__.py:65-120)

```python
@trace_function(name="llm.reply", attributes={"component": "llm"})
def reply(
    messages: list[Message],
    model: str,
    stream: bool = False,
    tools: list[ToolSpec] | None = None,
    workspace: Path | None = None,
    output_schema: type | None = None,
) -> Message:
    """统一的 LLM 回复接口"""

    # 触发生成前钩子
    from ..hooks import HookType, trigger_hook

    context_msgs = list(
        trigger_hook(
            HookType.GENERATION_PRE, messages, workspace=workspace, manager=None
        )
    )

    # 构建最终消息列表
    final_messages = context_msgs + messages

    # 解析模型和提供商
    provider = parse_provider_from_model(model)
    model_name = parse_model_name_from_model(model)

    # 根据提供商路由到不同的适配器
    if provider in PROVIDERS_OPENAI:
        return chat_openai(
            final_messages,
            model_name,
            stream=stream,
            tools=tools,
            output_schema=output_schema,
        )
    elif provider == "anthropic":
        return chat_anthropic(
            final_messages,
            model_name,
            stream=stream,
            tools=tools,
            output_schema=output_schema,
        )
    else:
        raise ValueError(f"Unsupported provider: {provider}")
```

**设计优势**：
- **统一入口**：所有 LLM 调用都通过 `reply()` 函数
- **自动路由**：根据模型名称自动选择提供商
- **钩子集成**：支持生成前后的钩子处理
- **工具传递**：将工具规范传递给底层适配器

#### 2.2 流式接口 (llm/__init__.py:150-200)

```python
def stream(
    messages: list[Message],
    model: str,
    tools: list[ToolSpec] | None = None,
    workspace: Path | None = None,
) -> Generator[Message, None, None]:
    """统一的流式 LLM 接口"""

    provider = parse_provider_from_model(model)
    model_name = parse_model_name_from_model(model)

    if provider in PROVIDERS_OPENAI:
        yield from stream_openai(
            messages, model_name, tools=tools, workspace=workspace
        )
    elif provider == "anthropic":
        yield from stream_anthropic(
            messages, model_name, tools=tools, workspace=workspace
        )
    else:
        raise ValueError(f"Unsupported provider: {provider}")
```

### 3. 提供商适配器实现

#### 3.1 OpenAI 适配器 (llm_openai.py)

**核心架构**：

```python
class OpenAIClient:
    def __init__(self, api_key: str, base_url: str | None = None):
        self.client = OpenAI(
            api_key=api_key,
            base_url=base_url or "https://api.openai.com/v1",
        )
        self.models_cache = {}

    async def chat(
        self,
        messages: list[dict],
        model: str,
        stream: bool = False,
        **kwargs
    ) -> ChatCompletion:
        """发送聊天请求"""
        try:
            if stream:
                return await self.client.chat.completions.create(
                    model=model,
                    messages=messages,
                    stream=True,
                    **kwargs
                )
            else:
                return await self.client.chat.completions.create(
                    model=model,
                    messages=messages,
                    **kwargs
                )
        except OpenAIError as e:
            logger.error(f"OpenAI API error: {e}")
            raise
```

**关键特性**：

1. **自动重试机制**：
   ```python
   async def chat_with_retry(
       self,
       messages: list[dict],
       model: str,
       max_retries: int = 3,
       **kwargs
   ) -> ChatCompletion:
       """带重试机制的聊天请求"""
       for attempt in range(max_retries):
           try:
               return await self.chat(messages, model, **kwargs)

           except (OpenAIError, TimeoutError) as e:
               if attempt == max_retries - 1:
                   raise

               # 指数退避
               delay = 2 ** attempt
               logger.warning(f"OpenAI request failed, retrying in {delay}s: {e}")
               await asyncio.sleep(delay)
   ```

2. **错误处理策略**：
   ```python
   def handle_api_error(self, error: OpenAIError) -> None:
       """处理 API 错误"""
       if isinstance(error, AuthenticationError):
           logger.error("OpenAI API key is invalid")
           raise ToolError("Invalid OpenAI API key")

       elif isinstance(error, RateLimitError):
           logger.warning("OpenAI API rate limit exceeded")
           raise ToolError("Rate limit exceeded, please try again later")

       elif isinstance(error, InsufficientQuotaError):
           logger.error("OpenAI API quota exceeded")
           raise ToolError("API quota exceeded, please check your billing")

       else:
           logger.error(f"OpenAI API error: {error}")
           raise ToolError(f"OpenAI API error: {error}")
   ```

#### 3.2 Anthropic 适配器 (llm_anthropic.py)

**核心架构**：

```python
class AnthropicClient:
    def __init__(self, api_key: str):
        self.client = anthropic.Anthropic(api_key=api_key)
        self.max_tokens = 4096  # Claude 默认限制

    async def chat(
        self,
        messages: list[dict],
        model: str = "claude-3-sonnet-20240229",
        stream: bool = False,
        **kwargs
    ) -> Message:
        """发送聊天请求到 Anthropic"""
        try:
            # 转换消息格式
            system_message, converted_messages = self._convert_messages(messages)

            response = await self.client.messages.create(
                model=model,
                messages=converted_messages,
                system=system_message,
                stream=stream,
                max_tokens=self.max_tokens,
                **kwargs
            )

            return self._process_response(response)

        except anthropic.APIError as e:
            logger.error(f"Anthropic API error: {e}")
            raise

    def _convert_messages(self, messages: list[dict]) -> tuple[str, list[dict]]:
        """转换消息格式以符合 Anthropic API"""
        system_parts = []
        converted_messages = []

        for message in messages:
            if message["role"] == "system":
                system_parts.append(message["content"])
            else:
                converted_messages.append({
                    "role": message["role"],
                    "content": message["content"]
                })

        system_message = "\n".join(system_parts) if system_parts else ""
        return system_message, converted_messages
```

**Anthropic 特有功能**：

1. **系统消息处理**：
   ```python
   def _handle_system_message(self, messages: list[dict]) -> tuple[str, list[dict]]:
       """处理系统消息，Anthropic 特有"""
       system_content = ""
       chat_messages = []

       for message in messages:
           if message["role"] == "system":
               system_content += message["content"] + "\n\n"
           else:
               chat_messages.append(message)

       return system_content.strip(), chat_messages
   ```

2. **思考模式支持**：
   ```python
   def extract_thinking_content(self, response_text: str) -> tuple[str, str]:
       """提取 Anthropic 的思考内容"""
       # Anthropic 在 <thinking> 标签中包含思考过程
       thinking_pattern = r'<thinking>(.*?)</thinking>'
       thinking_match = re.search(thinking_pattern, response_text, re.DOTALL)

       if thinking_match:
           thinking = thinking_match.group(1).strip()
           # 移除思考内容，保留最终回答
           final_content = re.sub(thinking_pattern, '', response_text, flags=re.DOTALL).strip()
           return thinking, final_content
       else:
           return "", response_text
   ```

#### 3.3 自定义提供商支持

**自定义提供商配置**：

```python
class CustomProvider:
    def __init__(self, config: ProviderConfig):
        self.name = config.name
        self.base_url = config.base_url
        self.api_key = self._load_api_key(config.api_key_env)
        self.default_model = config.default_model
        self.client = self._create_client()

    def _create_client(self):
        """创建自定义提供商客户端"""
        return OpenAI(
            api_key=self.api_key,
            base_url=self.base_url,
        )

    async def chat(
        self,
        messages: list[dict],
        model: str,
        stream: bool = False,
        **kwargs
    ):
        """自定义提供商的聊天接口"""
        try:
            return await self.client.chat.completions.create(
                model=model or self.default_model,
                messages=messages,
                stream=stream,
                **kwargs
            )
        except Exception as e:
            logger.error(f"Custom provider {self.name} error: {e}")
            raise
```

**配置示例**：

```toml
[[providers]]
name = "local-llama"
base_url = "http://localhost:8000/v1"
api_key_env = "LOCAL_LLAMA_API_KEY"
default_model = "llama-2-7b-chat"

[[providers]]
name = "openrouter"
base_url = "https://openrouter.ai/api/v1"
api_key_env = "OPENROUTER_API_KEY"
default_model = "anthropic/claude-3-sonnet"
```

### 4. 模型管理层

#### 4.1 模型定义 (models.py)

**模型元数据**：

```python
@dataclass
class ModelMeta:
    name: str                          # 模型名称
    provider: Provider                  # 提供商
    context_length: int                 # 上下文长度
    input_token_cost: float             # 输入 token 成本
    output_token_cost: float            # 输出 token 成本
    supports_vision: bool = False       # 是否支持视觉
    supports_streaming: bool = True     # 是否支持流式
    supports_functions: bool = True     # 是否支持函数调用
    description: str = ""               # 描述
    aliases: list[str] = field(default_factory=list)  # 别名

# 预定义模型
MODELS = {
    # OpenAI 模型
    "openai/gpt-4o": ModelMeta(
        name="gpt-4o",
        provider="openai",
        context_length=128000,
        input_token_cost=0.005,  # per 1K tokens
        output_token_cost=0.015,
        supports_vision=True,
        description="GPT-4 Omni - 多模态模型"
    ),
    "openai/gpt-4": ModelMeta(
        name="gpt-4",
        provider="openai",
        context_length=8192,
        input_token_cost=0.03,
        output_token_cost=0.06,
        supports_vision=False,
        description="GPT-4 - 高性能模型"
    ),

    # Anthropic 模型
    "anthropic/claude-3-sonnet": ModelMeta(
        name="claude-3-sonnet-20240229",
        provider="anthropic",
        context_length=200000,
        input_token_cost=0.003,
        output_token_cost=0.015,
        supports_vision=True,
        description="Claude 3 Sonnet - 平衡性能与速度"
    ),
}
```

#### 4.2 模型选择和验证

**智能模型推荐**：

```python
def get_recommended_model(provider: str) -> str:
    """根据提供商获取推荐模型"""
    recommendations = {
        "openai": "gpt-4o",
        "anthropic": "claude-3-sonnet-20240229",
        "openrouter": "anthropic/claude-3-sonnet",
        "local": "llama-2-7b-chat"
    }

    return recommendations.get(provider, "gpt-4o")

def validate_model(model: str) -> bool:
    """验证模型是否可用"""
    if model in MODELS:
        return True

    # 检查是否为自定义模型
    for model_meta in MODELS.values():
        if model in model_meta.aliases:
            return True

    return False
```

## 对话管理系统

### 1. 消息结构设计

#### 1.1 核心消息类 (message.py:20-80)

```python
@dataclass(frozen=True, eq=False)
class Message:
    role: Literal["system", "user", "assistant"]
    content: str
    timestamp: datetime
    files: list[Path] = field(default_factory=list)
    file_hashes: dict[str, str] = field(default_factory=dict)
    pinned: bool = False
    hide: bool = False
    quiet: bool = False
    metadata: MessageMetadata | None = None

@dataclass
class MessageMetadata:
    model: str = ""                    # 使用的模型
    input_tokens: int = 0              # 输入 token 数
    output_tokens: int = 0             # 输出 token 数
    cost: float = 0.0                  # 成本
    duration: float = 0.0              # 生成耗时
    provider: str = ""                 # 提供商
    tool_calls: list[dict] = field(default_factory=list)  # 工具调用
    cache_hit: bool = False            # 是否缓存命中
```

**设计特点**：
- **不可变性**：使用 `frozen=True` 确保消息不可修改
- **丰富元数据**：包含 token、成本、时间等详细信息
- **文件支持**：支持文件附件和哈希验证
- **隐藏机制**：支持隐藏消息不影响上下文

#### 1.2 消息格式化 (message.py:200-300)

```python
def format_msgs(messages: list[Message]) -> list[dict]:
    """将 Message 对象转换为 API 格式"""
    formatted = []

    for msg in messages:
        # 跳过隐藏消息
        if msg.hide:
            continue

        formatted.append({
            "role": msg.role,
            "content": msg.content
        })

    return formatted

def format_msg_with_metadata(message: Message) -> str:
    """格式化消息为显示格式"""
    content = message.content

    # 添加元数据信息
    if message.metadata:
        meta_parts = []
        if message.metadata.input_tokens > 0:
            meta_parts.append(f"📝 {message.metadata.input_tokens} tokens")

        if message.metadata.cost > 0:
            meta_parts.append(f"💰 ${message.metadata.cost:.4f}")

        if message.metadata.duration > 0:
            meta_parts.append(f"⏱️ {message.metadata.duration:.1f}s")

        if meta_parts:
            content += f"\n\n_{' | '.join(meta_parts)}_"

    return content
```

### 2. 会话持久化

#### 2.1 文件格式设计 (logmanager.py:100-200)

**JSONL 格式**：

```python
def save_message_to_log(message: Message, log_file: Path) -> None:
    """保存消息到日志文件"""
    # 准备序列化数据
    message_dict = {
        "role": message.role,
        "content": message.content,
        "timestamp": message.timestamp.isoformat(),
        "files": [str(f) for f in message.files],
        "file_hashes": message.file_hashes,
        "pinned": message.pinned,
        "hide": message.hide,
        "quiet": message.quiet,
    }

    if message.metadata:
        message_dict["metadata"] = {
            "model": message.metadata.model,
            "input_tokens": message.metadata.input_tokens,
            "output_tokens": message.metadata.output_tokens,
            "cost": message.metadata.cost,
            "duration": message.metadata.duration,
            "provider": message.metadata.provider,
            "tool_calls": message.metadata.tool_calls,
            "cache_hit": message.metadata.cache_hit,
        }

    # 原子性写入
    with open(log_file, 'a', encoding='utf-8') as f:
        f.write(json.dumps(message_dict, ensure_ascii=False) + '\n')
        f.flush()
        os.fsync(f.fileno())  # 强制写入磁盘
```

#### 2.2 会话恢复机制

```python
def load_conversation(log_file: Path) -> list[Message]:
    """从日志文件加载对话"""
    messages = []

    try:
        with open(log_file, 'r', encoding='utf-8') as f:
            for line in f:
                if line.strip():
                    data = json.loads(line)
                    message = Message(
                        role=data["role"],
                        content=data["content"],
                        timestamp=datetime.fromisoformat(data["timestamp"]),
                        files=[Path(f) for f in data.get("files", [])],
                        file_hashes=data.get("file_hashes", {}),
                        pinned=data.get("pinned", False),
                        hide=data.get("hide", False),
                        quiet=data.get("quiet", False),
                        metadata=_parse_metadata(data.get("metadata"))
                    )
                    messages.append(message)

    except (json.JSONDecodeError, KeyError) as e:
        logger.error(f"Failed to parse message from log: {e}")

    return messages
```

### 3. 上下文压缩机制

#### 3.1 自适应压缩器 (context/adaptive_compressor.py)

**压缩策略**：

```python
class AdaptiveCompressor:
    def __init__(self, max_tokens: int = 32000):
        self.max_tokens = max_tokens
        self.compression_ratios = {
            "system": 0.1,     # 系统消息压缩 90%
            "user": 0.7,       # 用户消息压缩 30%
            "assistant": 0.5,  # 助手消息压缩 50%
        }

    def compress_messages(
        self,
        messages: list[Message],
        target_tokens: int
    ) -> list[Message]:
        """自适应压缩消息列表"""
        if self._count_tokens(messages) <= target_tokens:
            return messages

        # 计算每个角色的重要性权重
        role_weights = self._calculate_role_weights(messages)

        # 按重要性排序
        sorted_messages = self._sort_by_importance(messages, role_weights)

        # 执行压缩
        compressed = self._compress_recursive(sorted_messages, target_tokens)

        return compressed

    def _calculate_role_weights(self, messages: list[Message]) -> list[float]:
        """计算每个消息的重要性权重"""
        weights = []

        for i, msg in enumerate(messages):
            weight = 1.0

            # 时间衰减：越旧的消息权重越低
            age_hours = (datetime.now() - msg.timestamp).total_seconds() / 3600
            time_decay = math.exp(-age_hours / 24)  # 24小时半衰期
            weight *= time_decay

            # 角色权重
            role_weight = self.compression_ratios.get(msg.role, 1.0)
            weight *= role_weight

            # 特殊消息加权
            if msg.pinned:
                weight *= 10  # 置顶消息权重翻倍
            if msg.hide:
                weight *= 0.1  # 隐藏消息权重降低
            if msg.quiet:
                weight *= 0.5  # 静默消息权重降低

            # 工具调用消息加权
            if msg.metadata and msg.metadata.tool_calls:
                weight *= 2  # 工具调用消息更重要

            weights.append(weight)

        return weights
```

#### 3.2 智能摘要生成

```python
class MessageSummarizer:
    def __init__(self, llm_client):
        self.llm_client = llm_client

    async def summarize_messages(
        self,
        messages: list[Message],
        summary_length: int = 500
    ) -> str:
        """使用 LLM 生成消息摘要"""
        # 提取关键信息
        key_info = self._extract_key_information(messages)

        # 构建摘要提示
        summary_prompt = f"""
        请将以下对话内容压缩为 {summary_length} 字的摘要：

        {key_info}

        摘要应包含：
        1. 主要话题和目标
        2. 重要决策和结论
        3. 未完成的任务
        4. 关键的技术细节

        请保持客观和准确。
        """

        # 生成摘要
        response = await self.llm_client.chat(
            messages=[{"role": "user", "content": summary_prompt}],
            model="gpt-4o-mini"  # 使用较小的模型节省成本
        )

        return response.content

    def _extract_key_information(self, messages: list[Message]) -> str:
        """提取关键信息用于摘要"""
        key_parts = []

        for msg in messages:
            if msg.hide:
                continue

            # 提取重要内容
            if msg.role == "user":
                key_parts.append(f"用户: {msg.content[:200]}")
            elif msg.role == "assistant" and msg.metadata and msg.metadata.tool_calls:
                tools = [call.get("name", "unknown") for call in msg.metadata.tool_calls]
                key_parts.append(f"助手使用工具: {', '.join(tools)}")
            elif msg.role == "assistant" and len(msg.content) > 100:
                key_parts.append(f"助手: {msg.content[:200]}...")

        return "\n".join(key_parts)
```

## 提示工程策略

### 1. 系统提示设计

#### 1.1 提示模板系统 (prompts.py:50-150)

```python
class PromptTemplate:
    def __init__(self, template: str, variables: dict | None = None):
        self.template = template
        self.variables = variables or {}

    def render(self, **kwargs) -> str:
        """渲染模板"""
        # 合并变量
        context = {**self.variables, **kwargs}

        try:
            return self.template.format(**context)
        except KeyError as e:
            logger.warning(f"Missing template variable: {e}")
            return self.template

# 预定义提示模板
PROMPT_TEMPLATES = {
    "full": PromptTemplate(
        """你是一个有用的AI编程助手，专门帮助用户完成编程任务和日常工作。

{user_context}

{lesson_context}

{tool_context}

请始终遵循以下原则：
1. 提供准确、实用的建议和解决方案
2. 在执行任何可能有害的操作前，务必获得用户确认
3. 如果需要执行系统命令，请使用提供的工具
4. 保持回答简洁明了，避免不必要的解释

当前时间: {current_time}
工作目录: {workspace}
""",
        {
            "user_context": "",
            "lesson_context": "",
            "tool_context": ""
        }
    ),

    "short": PromptTemplate(
        """你是一个有用的AI助手。请保持回答简洁明了。

{lesson_context}

当前时间: {current_time}
工作目录: {workspace}
"""
    )
}
```

#### 1.2 动态提示构建

```python
def build_system_prompt(
    prompt_type: str = "full",
    user_context: str = "",
    lesson_context: str = "",
    tool_context: str = "",
    workspace: Path | None = None
) -> str:
    """构建系统提示"""
    template = PROMPT_TEMPLATES.get(prompt_type, PROMPT_TEMPLATES["full"])

    return template.render(
        user_context=user_context,
        lesson_context=lesson_context,
        tool_context=tool_context,
        current_time=datetime.now().isoformat(),
        workspace=str(workspace) if workspace else "未指定"
    )
```

### 2. 教训系统集成

#### 2.1 自动教训匹配 (lessons/auto_include.py)

```python
def auto_include_lessons(
    messages: list[Message],
    max_lessons: int = 5,
    enabled: bool = True
) -> list[Message]:
    """自动包含相关教训"""
    if not enabled or not messages:
        return messages

    # 获取最新用户消息
    latest_user_msg = None
    for msg in reversed(messages):
        if msg.role == "user":
            latest_user_msg = msg
            break

    if not latest_user_msg:
        return messages

    # 分析消息内容
    context = analyze_message_context(latest_user_msg)

    # 匹配相关教训
    matched_lessons = find_relevant_lessons(context, max_lessons)

    # 构建教训上下文
    lesson_context = build_lesson_context(matched_lessons)

    # 创建教训消息
    lesson_message = Message(
        role="system",
        content=lesson_context,
        timestamp=datetime.now(),
        hide=True  # 隐藏消息，不显示给用户
    )

    # 插入教训消息
    insert_position = 0
    for i, msg in enumerate(messages):
        if msg.role == "system" and not msg.hide:
            insert_position = i + 1
            break

    return messages[:insert_position] + [lesson_message] + messages[insert_position:]
```

#### 2.2 教训内容格式

```yaml
---
match:
  keywords: [python, testing, pytest]
  tools: [python_repl]
status: active
---

# Python 测试最佳实践

## 单元测试原则
- 使用 pytest 框架编写测试
- 每个测试函数应该独立
- 使用有意义的测试名称
- 遵循 AAA 模式：Arrange, Act, Assert

## 测试组织
- 将测试放在单独的测试文件中
- 使用 `test_` 前缀命名测试函数
- 按功能模块组织测试

## 常用技巧
- 使用 `pytest.fixture` 共享测试数据
- 使用 `parametrize` 进行参数化测试
- 使用 `mock` 模拟外部依赖
- 使用 `pytest.raises` 测试异常情况
```

### 3. 工具上下文注入

#### 3.1 工具描述生成

```python
def generate_tool_context(tools: list[ToolSpec]) -> str:
    """生成工具上下文描述"""
    if not tools:
        return ""

    context_parts = [
        "## 可用工具\n",
        "以下是您可以使用的工具：\n"
    ]

    for tool in tools:
        # 跳过不可用的工具
        if callable(tool.available) and not tool.available():
            continue

        context_parts.append(f"### {tool.name}\n")
        context_parts.append(f"{tool.desc}\n\n")

        # 添加参数说明
        if tool.parameters:
            context_parts.append("**参数：**\n")
            for param in tool.parameters:
                required = "必需" if param.required else "可选"
                default = f" (默认: {param.default})" if param.default is not None else ""
                context_parts.append(f"- `{param.name}` ({param.type}): {param.description} - {required}{default}\n")
            context_parts.append("\n")

        # 添加使用示例
        if tool.examples:
            context_parts.append("**示例：**\n")
            if callable(tool.examples):
                examples = tool.examples()
            else:
                examples = tool.examples
            context_parts.append(f"```\n{examples}\n```\n\n")

    return "".join(context_parts)
```

## 成本优化和缓存

### 1. Token 计算和管理

#### 1.1 Token 计数器 (util/token_counter.py)

```python
import tiktoken

class TokenCounter:
    def __init__(self, model: str = "gpt-4"):
        self.encoding = tiktoken.encoding_for_model(model)

    def count_tokens(self, text: str) -> int:
        """计算文本的 token 数"""
        return len(self.encoding.encode(text))

    def count_messages(self, messages: list[Message]) -> int:
        """计算消息列表的总 token 数"""
        total_tokens = 0

        for msg in messages:
            if msg.hide:  # 跳过隐藏消息
                continue

            # 计算消息本身的 token
            message_tokens = self.count_tokens(f"{msg.role}: {msg.content}")

            # 添加格式开销（近似）
            message_tokens += 4  # 角色和格式标记

            # 添加文件内容 token
            for file_path in msg.files:
                if file_path.exists():
                    try:
                        with open(file_path, 'r', encoding='utf-8') as f:
                            file_content = f.read()
                            message_tokens += self.count_tokens(file_content)
                    except Exception:
                        pass  # 跳过无法读取的文件

            total_tokens += message_tokens

        return total_tokens
```

#### 1.2 成本估算

```python
def estimate_cost(
    input_tokens: int,
    output_tokens: int,
    model: str
) -> float:
    """估算 API 调用成本"""
    if model not in MODELS:
        logger.warning(f"Unknown model {model}, using default pricing")
        return 0.0

    model_meta = MODELS[model]

    input_cost = (input_tokens / 1000) * model_meta.input_token_cost
    output_cost = (output_tokens / 1000) * model_meta.output_token_cost

    return input_cost + output_cost

def track_cost_awareness(
    messages: list[Message],
    response: Message,
    model: str
) -> None:
    """成本感知追踪"""
    input_tokens = sum(len_tokens(msg.content) for msg in messages)
    output_tokens = len_tokens(response.content)
    cost = estimate_cost(input_tokens, output_tokens, model)

    # 更新消息元数据
    response.metadata = MessageMetadata(
        model=model,
        input_tokens=input_tokens,
        output_tokens=output_tokens,
        cost=cost,
        provider=parse_provider_from_model(model)
    )

    # 记录成本信息
    logger.info(
        f"API call cost: ${cost:.4f} "
        f"({input_tokens} input + {output_tokens} output tokens)"
    )
```

### 2. 智能缓存策略

#### 2.1 多层缓存系统

```python
import hashlib
import pickle
from pathlib import Path

class LLMCache:
    def __init__(self, cache_dir: Path):
        self.cache_dir = cache_dir
        self.cache_dir.mkdir(exist_ok=True)
        self.memory_cache = {}  # L1: 内存缓存
        self.file_cache = {}    # L2: 文件缓存

    def _get_cache_key(self, messages: list[Message], model: str, **kwargs) -> str:
        """生成缓存键"""
        content = {
            "messages": [(msg.role, msg.content) for msg in messages],
            "model": model,
            "kwargs": kwargs
        }
        content_str = json.dumps(content, sort_keys=True)
        return hashlib.sha256(content_str.encode()).hexdigest()

    def get(self, cache_key: str) -> Message | None:
        """获取缓存的响应"""
        # L1: 内存缓存
        if cache_key in self.memory_cache:
            logger.debug("Cache hit: L1 memory cache")
            return self.memory_cache[cache_key]

        # L2: 文件缓存
        cache_file = self.cache_dir / f"{cache_key}.pkl"
        if cache_file.exists():
            try:
                with open(cache_file, 'rb') as f:
                    cached_response = pickle.load(f)
                logger.debug("Cache hit: L2 file cache")
                return cached_response
            except Exception as e:
                logger.warning(f"Failed to load cache: {e}")

        return None

    def set(self, cache_key: str, response: Message) -> None:
        """缓存响应"""
        # L1: 内存缓存
        self.memory_cache[cache_key] = response

        # L2: 文件缓存
        cache_file = self.cache_dir / f"{cache_key}.pkl"
        try:
            with open(cache_file, 'wb') as f:
                pickle.dump(response, f)
        except Exception as e:
            logger.warning(f"Failed to save cache: {e}")
```

#### 2.2 缓存策略优化

```python
class SmartCacheStrategy:
    def __init__(self, cache: LLMCache):
        self.cache = cache
        self.hit_count = 0
        self.miss_count = 0

    def should_cache(
        self,
        messages: list[Message],
        response: Message,
        model: str
    ) -> bool:
        """决定是否应该缓存响应"""
        # 不缓存包含工具调用的响应
        if response.metadata and response.metadata.tool_calls:
            return False

        # 不缓存包含文件的响应
        if response.files:
            return False

        # 不缓存过长的响应
        if len(response.content) > 10000:
            return False

        # 缓存简单的事实性回答
        if self._is_factual_response(response.content):
            return True

        return True

    def _is_factual_response(self, content: str) -> bool:
        """判断是否为事实性回答"""
        # 检查是否包含确定性信息
        factual_indicators = [
            "是", "不是", "等于", "包含", "不包含",
            "可以", "不可以", "存在", "不存在"
        ]

        return any(indicator in content for indicator in factual_indicators)
```

## 总结

gptme 的 LLM 集成层体现了现代 AI 应用的最佳实践：

### 架构优势

1. **统一抽象**：隐藏提供商差异，提供一致的调用接口
2. **智能路由**：自动根据模型名称选择合适的提供商
3. **模块化设计**：清晰的层次分离，易于扩展新提供商
4. **错误处理**：完善的错误处理和重试机制

### 对话管理特色

1. **消息结构化**：丰富的元数据支持成本追踪和分析
2. **持久化存储**：JSONL 格式支持增量写入和版本控制
3. **智能压缩**：基于重要性的自适应上下文压缩
4. **教训集成**：自动匹配和注入相关教训

### 提示工程创新

1. **动态提示构建**：根据上下文动态生成系统提示
2. **工具上下文注入**：自动生成可用工具描述
3. **教训系统集成**：自动匹配相关最佳实践
4. **用户偏好适应**：支持个性化提示定制

### 成本优化策略

1. **精确 Token 计算**：使用官方编码器确保准确性
2. **智能缓存**：多层缓存策略提高响应速度
3. **成本追踪**：实时监控和记录 API 调用成本
4. **优化建议**：基于使用模式提供成本优化建议

这种设计使得 gptme 能够在提供强大 AI 能力的同时，保持高效、经济和可扩展的特性，为用户提供最佳的 AI 助手体验。

---

*本文档深入解析了 gptme 的 LLM 集成和对话管理机制。下一章将详细介绍 CLI 交互和会话管理系统的设计与实现。*