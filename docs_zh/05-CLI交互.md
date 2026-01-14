# gptme CLI 交互与会话管理系统

## CLI 系统概览

gptme 的 CLI 系统是其用户交互的核心入口，基于现代命令行最佳实践构建，提供了丰富的交互功能和强大的会话管理能力。系统采用模块化设计，将命令行解析、用户交互、会话管理和配置处理清晰分离。

### 核心特性

- **现代 CLI 架构**：基于 Click 框架的命令行界面
- **智能交互体验**：PromptToolkit 集成的丰富交互功能
- **强大的会话管理**：分支管理、视图系统、文件锁定
- **多层配置系统**：CLI > 会话 > 项目 > 用户 > 默认
- **实时流式响应**：支持流式输出和中断处理
- **丰富的命令集**：20+ 内置命令支持各种操作

## 命令行界面设计

### 1. 整体架构

```
┌─────────────────────────────────────────────────────────┐
│                     CLI 入口层                            │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────┐ │
│  │   主命令入口    │  │   参数解析      │  │   配置初始化 │ │
│  │  (cli.py:60)    │  │ (Click 装饰器)   │  │(setup_config)│ │
│  └─────────────────┘  └─────────────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────┐
│                     命令系统层                            │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────┐ │
│  │   命令注册      │  │   命令执行      │  │   命令补全  │ │
│  │(command registry)│  │ (command runner) │ │(auto_completer)│ │
│  └─────────────────┘  └─────────────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────┐
│                     交互界面层                            │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────┐ │
│  │   PromptToolkit │  │   消息显示      │  │   快捷键    │ │
│  │   (现代化终端)    │  │ (rich/格式化)   │  │ (key_binding)│ │
│  └─────────────────┘  └─────────────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────┐
│                     会话管理层                            │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────┐ │
│  │   会话选择      │  │   日志管理      │  │   分支管理  │ │
│  │ (session_picker)│  │ (logmanager)    │  │ (branch_mgr)│ │
│  └─────────────────┘  └─────────────────┘  └─────────────┘ │
└─────────────────────────────────────────────────────────┘
```

### 2. 主命令设计 (cli.py:60-150)

#### 2.1 命令结构定义

```python
@click.command(help=docstring)
@click.pass_context
@click.argument(
    "prompts",
    default=None,
    required=False,
    nargs=-1,
)
@click.option(
    "--name",
    default="random",
    help="Name of conversation. Defaults to generating a random name.",
)
@click.option(
    "-m",
    "--model",
    default=None,
    help=f"Model to use, e.g. openai/{get_recommended_model('openai')}, anthropic/{get_recommended_model('anthropic')}. If only provider given then a default is used.",
)
@click.option(
    "-w",
    "--workspace",
    "workspace",
    default=None,
    help="Path to workspace directory. Pass '@log' to create a workspace in the log directory.",
)
@click.option(
    "--agent-path",
    "agent_path",
    default=None,
    help="Path to agent workspace directory.",
)
@click.option(
    "-r",
    "--resume",
    is_flag=True,
    help="Load most recent conversation.",
)
@click.option(
    "-y",
    "--no-confirm",
    is_flag=True,
    help="Skip all confirmation prompts.",
)
@click.option(
    "-n",
    "--non-interactive",
    is_flag=True,
    help="Non-interactive mode. Implies --no-confirm.",
)
def main(
    ctx: click.Context,
    prompts: tuple[str, ...],
    name: str,
    model: str | None,
    workspace: Path | None,
    agent_path: Path | None,
    resume: bool,
    no_confirm: bool,
    non_interactive: bool,
    **kwargs
):
    """gptme 主命令入口"""
    # 设置默认参数
    if non_interactive:
        no_confirm = True

    # 初始化日志系统
    init_logging(verbose=kwargs.get("verbose", False))

    # 设置配置
    config = setup_config_from_cli(
        name=name,
        model=model,
        workspace=workspace,
        agent_path=agent_path,
        resume=resume,
        no_confirm=no_confirm,
        non_interactive=non_interactive,
        prompts=prompts,
        **kwargs
    )

    # 启动聊天
    chat(config, prompts)
```

#### 2.2 参数处理策略

**多层次参数合并**：

```python
def setup_config_from_cli(**cli_params) -> Config:
    """从 CLI 参数设置配置"""
    # 1. 加载基础配置
    config = get_config()

    # 2. 检查现有会话配置
    existing_chat_config = None
    if cli_params.get("logdir"):
        existing_chat_config = ChatConfig.from_logdir(cli_params["logdir"])

    # 3. 解析 CLI 覆盖参数
    resolved_model = (
        cli_params.get("model") or
        (existing_chat_config and existing_chat_config.model) or
        config.get_env("MODEL")
    )

    resolved_tools = (
        cli_params.get("tools") or
        (existing_chat_config and existing_chat_config.tools) or
        config.get_env("TOOLS", "").split(",") if config.get_env("TOOLS") else []
    )

    # 4. 创建最终配置
    config.chat = ChatConfig.load_or_create(
        logdir=cli_params.get("logdir"),
        cli_config=ChatConfig(
            name=cli_params.get("name"),
            model=resolved_model,
            tools=resolved_tools,
            workspace=cli_params.get("workspace"),
            **cli_params
        ),
    )

    return config
```

### 3. 命令系统架构

#### 3.1 命令注册机制 (commands/base.py:50-150)

**全局命令注册表**：

```python
# 全局命令字典
_command_registry: dict[str, "Command"] = {}

# 命令补全器字典
_command_completers: dict[str, Callable] = {}

class Command:
    def __init__(
        self,
        name: str,
        func: Callable,
        aliases: list[str] | None = None,
        completer: Callable | None = None,
        description: str = "",
    ):
        self.name = name
        self.func = func
        self.aliases = aliases or []
        self.completer = completer
        self.description = description

        # 注册主命令和别名
        _command_registry[name] = self
        for alias in self.aliases:
            _command_registry[alias] = self

        # 注册补全器
        if completer:
            _command_completers[name] = completer

def command(
    name: str | None = None,
    aliases: list[str] | None = None,
    completer: Callable | None = None,
):
    """命令装饰器"""
    def decorator(func: Callable) -> Callable:
        cmd_name = name or func.__name__
        cmd = Command(
            name=cmd_name,
            func=func,
            aliases=aliases,
            completer=completer,
            description=func.__doc__ or "",
        )
        return func

    return decorator
```

**命令注册示例**：

```python
@command("log", aliases=["ll"], completer=_complete_log)
def cmd_log(ctx: CommandContext) -> None:
    """Show the conversation log."""
    ctx.manager.undo(1, quiet=True)
    ctx.manager.log.print(show_hidden="--hidden" in ctx.args)

@command("undo", aliases=["u"])
def cmd_undo(ctx: CommandContext, n: int = 1) -> None:
    """Undo the last n actions."""
    ctx.manager.undo(n)

@command("edit", aliases=["e"])
def cmd_edit(ctx: CommandContext) -> None:
    """Edit the conversation in your editor."""
    ctx.manager.edit_conversation()
```

#### 3.2 命令执行流程

**命令解析和执行**：

```python
def execute_command(user_input: str, context: ChatContext) -> bool:
    """执行用户命令，返回是否应该继续主循环"""
    if not user_input.startswith('/'):
        return False  # 不是命令，继续主循环

    # 解析命令
    parts = user_input[1:].split()  # 移除前导 '/'
    cmd_name = parts[0]
    cmd_args = parts[1:]

    # 查找命令
    if cmd_name not in _command_registry:
        print(f"❌ Unknown command: {cmd_name}")
        print(f"💡 Available commands: {', '.join(_command_registry.keys())}")
        return True

    command = _command_registry[cmd_name]

    # 构建命令上下文
    cmd_context = CommandContext(
        args=cmd_args,
        manager=context.manager,
        config=context.config,
        original_input=user_input
    )

    try:
        # 执行命令
        result = command.func(cmd_context)

        # 检查返回值，决定是否继续
        if result is False:
            return False  # 退出主循环

    except KeyboardInterrupt:
        print("\n⚠️  Command interrupted")
    except Exception as e:
        logger.exception(f"Error executing command {cmd_name}: {e}")
        print(f"❌ Error: {e}")

    return True
```

### 4. 内置命令集

#### 4.1 会话管理命令

```python
# 会话管理命令集
SESSION_COMMANDS = {
    "/log": "Show the conversation log",
    "/undo": "Undo the last action",
    "/edit": "Edit the conversation in your editor",
    "/rename": "Rename the conversation",
    "/fork": "Create a copy of the conversation",
    "/delete": "Delete the conversation",
    "/clear": "Clear the screen",
    "/restart": "Restart gptme process",
    "/exit": "Exit the program",
}

# LLM 控制命令
LLM_COMMANDS = {
    "/model": "List or switch models",
    "/tokens": "Show token usage and costs",
    "/context": "Show context token breakdown",
}

# 工具相关命令
TOOL_COMMANDS = {
    "/tools": "Show available tools",
    "/impersonate": "Impersonate the assistant",
}

# 系统命令
SYSTEM_COMMANDS = {
    "/help": "Show this help message",
    "/setup": "Setup gptme",
    "/commit": "Ask assistant to git commit",
    "/summarize": "Summarize the conversation",
    "/export": "Export conversation as HTML",
}
```

## 用户交互机制

### 1. 交互界面架构

#### 1.1 PromptToolkit 集成 (util/prompt.py:50-150)

**会话创建**：

```python
from prompt_toolkit import PromptSession
from prompt_toolkit.completion import WordCompleter, PathCompleter
from prompt_toolkit.history import FileHistory
from prompt_toolkit.auto_suggest import AutoSuggestFromHistory

class GptmePromptSession:
    def __init__(self, history_file: Path):
        self.history = FileHistory(str(history_file))

        # 创建自动补全器
        command_completer = WordCompleter(
            commands=list(_command_registry.keys()),
            ignore_case=True
        )

        path_completer = PathCompleter(
            expanduser=True,
            get_paths=lambda: [Path.cwd()]
        )

        # 组合补全器
        self.completer = MergeCompleter([
            command_completer,
            path_completer
        ])

        # 创建会话
        self.session = PromptSession(
            history=self.history,
            completer=self.completer,
            complete_while_typing=True,
            auto_suggest=AutoSuggestFromHistory(),
            complete_style=CompleteStyle.READLINE_LIKE,
            multiline=True,
            enable_history_search=True,
            key_bindings=self._create_key_bindings(),
        )

    def _create_key_bindings(self) -> KeyBindings:
        """创建键盘绑定"""
        kb = KeyBindings()

        @kb.add("c-j")  # Ctrl+J
        def _(event):
            """插入换行符"""
            event.current_buffer.newline()

        @kb.add("escape", "enter")  # Meta+Enter
        def _(event):
            """在多行模式下插入换行"""
            if event.current_buffer.is_multiline():
                event.current_buffer.newline()

        @kb.add("c-x", "c-e")  # Ctrl+X Ctrl+E
        def _(event):
            """在编辑器中打开"""
            event.app.editing_mode = EditingMode.VI  # 或 Emacs
            event.app.exit()

        return kb
```

#### 1.2 智能补全系统

**多层次补全**：

```python
class GptmeCompleter:
    def __init__(self):
        self.command_completer = WordCompleter(
            commands=list(_command_registry.keys()),
            ignore_case=True
        )

        self.path_completer = PathCompleter(
            expanduser=True,
            get_paths=lambda: self._get_workspace_paths()
        )

        self.llm_completer = self._create_llm_completer()

    def _get_workspace_paths(self) -> list[str]:
        """获取工作空间路径"""
        paths = [str(Path.cwd())]

        # 添加会话目录
        if hasattr(self, 'current_logdir'):
            paths.append(str(self.current_logdir))

        # 添加用户配置目录
        config_dir = get_config_dir()
        if config_dir.exists():
            paths.append(str(config_dir))

        return paths

    def _create_llm_completer(self) -> WordCompleter:
        """创建 LLM 模型补全器"""
        models = []
        for provider in ["openai", "anthropic", "openrouter"]:
            try:
                provider_models = get_available_models(provider)
                models.extend([f"{provider}/{model}" for model in provider_models])
            except Exception:
                continue

        return WordCompleter(models, ignore_case=True)

    def get_completions(self, document, complete_event):
        """获取补全建议"""
        text_before_cursor = document.text_before_cursor

        # 命令补全
        if text_before_cursor.startswith('/'):
            yield from self.command_completer.get_completions(document, complete_event)

        # 路径补全
        elif '/' in text_before_cursor:
            yield from self.path_completer.get_completions(document, complete_event)

        # LLM 模型补全
        elif text_before_cursor.startswith('-m '):
            model_text = text_before_cursor[3:]
            yield from self.llm_completer.get_completions(document, complete_event)
```

#### 1.3 多行输入模式

**大括号多行模式**：

```python
def get_multiline_input(prompt_session: PromptSession) -> str | None:
    """获取多行输入"""
    lines = []

    while True:
        try:
            line = prompt_session.prompt("... ")
            lines.append(line)

            # 检查是否完成输入
            if lines and lines[-1].strip() == "}":
                if len(lines) > 1:  # 至少有两行内容
                    content = "\n".join(lines[1:-1])  # 移除开始和结束的括号
                    return content
                else:
                    lines = []  # 重置，继续输入

            elif lines and lines[0].strip() == "{":
                continue  # 继续多行输入

            else:
                # 单行输入模式
                return " ".join(lines)

        except KeyboardInterrupt:
            print("\n⚠️  Input cancelled")
            return None
        except EOFError:
            if lines:
                content = "\n".join(lines[1:] if lines[0].strip() == "{" else lines)
                return content
            return None
```

### 2. 消息显示和格式化

#### 2.1 消息结构化显示 (message.py:300-400)

**角色颜色和格式化**：

```python
from rich.console import Console
from rich.panel import Panel
from rich.syntax import Syntax
from rich.text import Text

console = Console()

def display_message(message: Message, show_metadata: bool = True):
    """显示消息到控制台"""
    # 根据角色选择颜色
    role_colors = {
        "system": "blue",
        "user": "green",
        "assistant": "yellow",
        "tool": "cyan"
    }

    color = role_colors.get(message.role, "white")

    # 构建消息文本
    content = Text(message.content, style=color)

    # 添加角色标签
    role_text = Text(f"[{message.role.upper()}] ", style=f"bold {color}")

    # 组合文本
    full_text = role_text + content

    # 创建面板
    panel = Panel(
        full_text,
        title=f"🤖 {message.role.title()}" if message.role == "assistant" else f"👤 {message.role.title()}",
        border_style=color,
        expand=False
    )

    # 显示面板
    console.print(panel)

    # 显示元数据
    if show_metadata and message.metadata:
        display_message_metadata(message.metadata)

    # 显示附件文件
    if message.files:
        display_message_files(message.files)

def display_message_metadata(metadata: MessageMetadata):
    """显示消息元数据"""
    meta_parts = []

    if metadata.input_tokens > 0:
        meta_parts.append(f"📝 {metadata.input_tokens} tokens")

    if metadata.cost > 0:
        meta_parts.append(f"💰 ${metadata.cost:.4f}")

    if metadata.duration > 0:
        meta_parts.append(f"⏱️ {metadata.duration:.1f}s")

    if metadata.provider:
        meta_parts.append(f"🔌 {metadata.provider}")

    if meta_parts:
        console.print(f"_{' | '.join(meta_parts)}_", style="dim")

def display_message_files(files: list[Path]):
    """显示消息附件"""
    if not files:
        return

    console.print("📎 附件文件:", style="dim")
    for file_path in files:
        if file_path.exists():
            size = file_path.stat().st_size
            console.print(f"  📄 {file_path} ({size} bytes)", style="dim")
        else:
            console.print(f"  ❌ {file_path} (不存在)", style="dim red")
```

#### 2.2 代码语法高亮

**智能代码检测和显示**：

```python
def display_code_block(content: str, language: str = "text"):
    """显示代码块"""
    # 尝试检测语言
    if language == "text":
        language = detect_language(content)

    # 创建语法高亮
    syntax = Syntax(
        content,
        language,
        theme="monokai",
        line_numbers=True,
        word_wrap=True,
        background_color="default"
    )

    console.print(syntax)

def detect_language(content: str) -> str:
    """检测代码语言"""
    # 简单的语言检测
    if "def " in content and ":" in content:
        return "python"
    elif "function" in content and "{" in content:
        return "javascript"
    elif "class " in content and ":" in content:
        return "python"
    elif "<html" in content.lower():
        return "html"
    elif "SELECT" in content.upper() and "FROM" in content.upper():
        return "sql"
    else:
        return "text"
```

### 3. 用户确认和交互

#### 3.1 确认对话框 (util/ask_execute.py:50-150)

**多选项确认**：

```python
from typing import Protocol

class ConfirmChoice(Protocol):
    """确认选项协议"""
    pass

EXECUTE_CHOICES = [
    {"key": "y", "description": "Yes", "value": "execute"},
    {"key": "n", "description": "No", "value": "cancel"},
]

def ask_execute(
    question: str = "Execute code?",
    default: bool = True,
    copiable: bool = False,
    editable: bool = False
) -> str:
    """询问用户是否执行"""
    # 构建选择字符串
    choicestr = f"[{'Y' if default else 'y'}/{'n' if default else 'N'}"
    if copiable:
        choicestr += "/c"  # 复制选项
    if editable:
        choicestr += "/e"  # 编辑选项
    choicestr += "/?]"    # 帮助选项

    # 显示问题
    console.print(f"\n❓ {question} {choicestr}")

    while True:
        try:
            choice = input("Choice: ").strip().lower()

            # 帮助选项
            if choice == "?":
                display_help_message(copiable, editable)
                continue

            # 复制选项
            if choice == "c" and copiable:
                return "copy"

            # 编辑选项
            if choice == "e" and editable:
                return "edit"

            # 执行选项
            if choice in ["y", "yes"]:
                return "execute"

            # 取消选项
            if choice in ["n", "no", ""]:
                return "cancel"

            console.print("❌ Invalid choice. Please try again.")

        except KeyboardInterrupt:
            console.print("\n⚠️  Operation cancelled")
            return "cancel"

def display_help_message(copiable: bool, editable: bool):
    """显示帮助信息"""
    console.print("\n📖 可用选项:")
    console.print("  y - 执行操作")
    console.print("  n - 取消操作")

    if copiable:
        console.print("  c - 复制到剪贴板")

    if editable:
        console.print("  e - 编辑后执行")

    console.print("  ? - 显示此帮助信息\n")
```

#### 3.2 编辑器集成

**外部编辑器调用**：

```python
import subprocess
import tempfile

def edit_in_editor(initial_content: str = "") -> str:
    """在外部编辑器中编辑内容"""
    # 获取编辑器
    editor = os.environ.get("EDITOR", "vim")

    # 创建临时文件
    with tempfile.NamedTemporaryFile(mode='w+', suffix='.txt', delete=False) as f:
        if initial_content:
            f.write(initial_content)
        f.flush()

        temp_path = f.name

    try:
        # 调用编辑器
        result = subprocess.run(
            [editor, temp_path],
            check=True,
            capture_output=False,
            text=True
        )

        # 读取编辑后的内容
        with open(temp_path, 'r', encoding='utf-8') as f:
            content = f.read().strip()

        return content

    except subprocess.CalledProcessError as e:
        console.print(f"❌ Editor error: {e}")
        return initial_content

    finally:
        # 清理临时文件
        try:
            os.unlink(temp_path)
        except OSError:
            pass
```

## 会话管理和持久化

### 1. 会话选择机制

#### 1.1 自动会话恢复 (cli.py:200-300)

**会话选择流程**：

```python
def get_or_create_session(
    name: str,
    resume: bool,
    prompts: list[str],
    interactive: bool
) -> tuple[Path, ChatConfig]:
    """获取或创建会话"""
    if resume:
        # 恢复最近的会话
        logdir = get_logdir_resume()
        chat_config = ChatConfig.from_logdir(logdir)

    elif interactive and name == "random" and not prompts:
        # 交互式选择会话
        logdir = pick_log()
        chat_config = ChatConfig.from_logdir(logdir)

    else:
        # 创建/使用指定会话
        logdir = get_logdir(name)
        chat_config = ChatConfig.load_or_create(logdir)

    return logdir, chat_config

def get_logdir_resume() -> Path:
    """获取最近的会话目录"""
    conversations = list(get_user_conversations())

    if not conversations:
        raise ValueError("No previous conversations to resume")

    # 返回最近的会话
    return conversations[0].path.parent

def pick_log(limit: int = 20) -> Path:
    """交互式选择会话"""
    conversations = list(get_user_conversations(limit=limit))

    if not conversations:
        raise ValueError("No conversations found")

    # 显示会话列表
    console.print(f"\n📋 选择会话 (最近 {len(conversations)} 个):\n")

    options = []
    for i, conv in enumerate(conversations):
        # 格式化显示信息
        display_name = format_conversation_display(conv)
        options.append(display_name)

        console.print(f"  {i + 1}. {display_name}")

    console.print(f"  {len(options) + 1}. <新建会话>")
    console.print(f"  {len(options) + 2}. <取消>")

    while True:
        try:
            choice = input(f"\n请选择 (1-{len(options) + 2}): ").strip()

            if choice.isdigit():
                idx = int(choice) - 1

                if 0 <= idx < len(options):
                    # 选择现有会话
                    return conversations[idx].path.parent

                elif idx == len(options):
                    # 新建会话
                    new_name = input("输入会话名称: ").strip()
                    return get_logdir(new_name or "untitled")

                elif idx == len(options) + 1:
                    # 取消
                    raise KeyboardInterrupt

            console.print("❌ 无效选择，请重试。")

        except KeyboardInterrupt:
            console.print("\n⚠️  选择已取消")
            raise
```

#### 1.2 会话元数据管理

```python
@dataclass
class ConversationMeta:
    """会话元数据"""
    path: Path
    name: str
    created_at: datetime
    last_activity: datetime
    message_count: int
    model: str | None
    workspace: Path | None
    tags: list[str] = field(default_factory=list)
    description: str = ""

def get_user_conversations(limit: int = 50) -> Iterator[ConversationMeta]:
    """获取用户会话列表"""
    logs_dir = get_logs_dir()

    if not logs_dir.exists():
        return

    # 遍历会话目录
    for conv_dir in sorted(logs_dir.iterdir(), reverse=True):
        if not conv_dir.is_dir():
            continue

        try:
            meta = load_conversation_meta(conv_dir)
            if meta:
                yield meta

        except Exception as e:
            logger.debug(f"Failed to load conversation meta from {conv_dir}: {e}")
            continue

        if limit and sum(1 for _ in get_user_conversations()) >= limit:
            break

def load_conversation_meta(conv_dir: Path) -> ConversationMeta | None:
    """加载会话元数据"""
    try:
        # 加载配置文件
        config_file = conv_dir / "config.toml"
        if not config_file.exists():
            return None

        config_data = tomlkit.load(config_file.open())
        chat_config = config_data.get("chat", {})

        # 加载对话文件
        conv_file = conv_dir / "conversation.jsonl"
        message_count = 0
        last_activity = datetime.fromtimestamp(conv_dir.stat().st_mtime)

        if conv_file.exists():
            with open(conv_file, 'r', encoding='utf-8') as f:
                message_count = sum(1 for line in f if line.strip())

        return ConversationMeta(
            path=conv_dir,
            name=chat_config.get("name", conv_dir.name),
            created_at=datetime.fromtimestamp(conv_dir.stat().st_ctime),
            last_activity=last_activity,
            message_count=message_count,
            model=chat_config.get("model"),
            workspace=Path(chat_config.get("workspace", "")) if chat_config.get("workspace") else None,
            tags=chat_config.get("tags", []),
            description=chat_config.get("description", "")
        )

    except Exception as e:
        logger.error(f"Failed to load conversation meta from {conv_dir}: {e}")
        return None
```

### 2. 日志管理系统

#### 2.1 分支管理机制 (logmanager.py:100-300)

**核心 LogManager 类**：

```python
class LogManager:
    def __init__(
        self,
        log: list[Message] | None = None,
        logdir: Path | None = None,
        branch: str | None = None,
        lock: bool = True,
        view: str | None = None,
    ):
        self.current_branch = branch or "main"
        self.current_view = view
        self._branches: dict[str, Log] = {self.current_branch: Log(log or [])}
        self._views: dict[str, Log] = {}
        self._lock_file = None
        self._lock_fd = None

        if logdir:
            self.set_logdir(logdir, lock=lock)

    def set_logdir(self, logdir: Path, lock: bool = True):
        """设置日志目录"""
        self.logdir = logdir
        self.logfile = logdir / "conversation.jsonl"

        # 文件锁定
        if lock:
            self._acquire_lock()

        # 加载现有数据
        self._load_from_file()

    def _acquire_lock(self):
        """获取文件锁"""
        lock_file = self.logdir / ".lock"
        self._lock_fd = os.open(lock_file, os.O_CREAT | os.O_RDWR)

        try:
            fcntl.flock(self._lock_fd, fcntl.LOCK_EX | fcntl.LOCK_NB)
            self._lock_file = lock_file
        except BlockingIOError:
            raise RuntimeError(f"对话已在使用中: {self.logdir}")

    def _load_from_file(self):
        """从文件加载数据"""
        if not self.logfile.exists():
            return

        try:
            with open(self.logfile, 'r', encoding='utf-8') as f:
                messages = []
                for line in f:
                    if line.strip():
                        data = json.loads(line)
                        message = Message(**data)
                        messages.append(message)

                self._branches[self.current_branch] = Log(messages)

                # 加载其他分支
                branches_dir = self.logdir / "branches"
                if branches_dir.exists():
                    for branch_file in branches_dir.glob("*.jsonl"):
                        branch_name = branch_file.stem
                        messages = []
                        with open(branch_file, 'r', encoding='utf-8') as bf:
                            for line in bf:
                                if line.strip():
                                    data = json.loads(line)
                                    messages.append(Message(**data))
                        self._branches[branch_name] = Log(messages)

        except (json.JSONDecodeError, KeyError) as e:
            logger.error(f"Failed to load log file {self.logfile}: {e}")

    def append(self, message: Message) -> None:
        """追加消息"""
        # 双写模式：在视图分支同时写入主分支和视图
        if self.current_view:
            self._branches["main"] = self._branches["main"].append(message)
            self._views[self.current_view] = self._views[self.current_view].append(message)
        else:
            self._branches[self.current_branch] = self._branches[self.current_branch].append(message)

        # 持久化
        self._persist_branch(self.current_branch)

        if self.current_view:
            self._persist_view(self.current_view)

    def _persist_branch(self, branch: str):
        """持久化分支"""
        messages = self._branches[branch].messages

        if branch == "main":
            file_path = self.logfile
        else:
            file_path = self.logdir / "branches" / f"{branch}.jsonl"

        # 确保目录存在
        file_path.parent.mkdir(parents=True, exist_ok=True)

        # 原子性写入
        with open(file_path, 'w', encoding='utf-8') as f:
            for message in messages:
                message_dict = dataclasses.asdict(message)
                f.write(json.dumps(message_dict, ensure_ascii=False, default=str) + '\n')
                f.flush()
            os.fsync(f.fileno())
```

#### 2.2 分支操作

```python
def create_branch(self, branch_name: str, from_branch: str | None = None) -> None:
    """创建新分支"""
    if from_branch is None:
        from_branch = self.current_branch

    if branch_name in self._branches:
        raise ValueError(f"Branch '{branch_name}' already exists")

    # 复制分支
    self._branches[branch_name] = Log(self._branches[from_branch].messages.copy())

    logger.info(f"Created branch '{branch_name}' from '{from_branch}'")

def switch_branch(self, branch_name: str) -> None:
    """切换分支"""
    if branch_name not in self._branches:
        raise ValueError(f"Branch '{branch_name}' does not exist")

    self.current_branch = branch_name
    logger.info(f"Switched to branch '{branch_name}'")

def merge_branch(self, source_branch: str, target_branch: str | None = None) -> None:
    """合并分支"""
    if target_branch is None:
        target_branch = self.current_branch

    if source_branch not in self._branches:
        raise ValueError(f"Source branch '{source_branch}' does not exist")

    if target_branch not in self._branches:
        raise ValueError(f"Target branch '{target_branch}' does not exist")

    # 简单的快进合并
    source_messages = self._branches[source_branch].messages
    target_messages = self._branches[target_branch].messages

    # 找到共同祖先
    common_ancestor = find_common_ancestor(source_messages, target_messages)

    # 提取新消息
    new_messages = source_messages[len(common_ancestor):]

    # 追加到目标分支
    for message in new_messages:
        self._branches[target_branch] = self._branches[target_branch].append(message)

    logger.info(f"Merged branch '{source_branch}' into '{target_branch}'")

def delete_branch(self, branch_name: str) -> None:
    """删除分支"""
    if branch_name not in self._branches:
        raise ValueError(f"Branch '{branch_name}' does not exist")

    if branch_name == "main":
        raise ValueError("Cannot delete main branch")

    if branch_name == self.current_branch:
        raise ValueError("Cannot delete current branch")

    # 删除分支
    del self._branches[branch_name]

    # 删除文件
    branch_file = self.logdir / "branches" / f"{branch_name}.jsonl"
    if branch_file.exists():
        branch_file.unlink()

    logger.info(f"Deleted branch '{branch_name}'")
```

### 3. 视图系统

#### 3.1 压缩视图机制

**视图分支管理**：

```python
def create_view(self, view_name: str, compress_rules: list[CompressRule]) -> None:
    """创建压缩视图"""
    if view_name in self._views:
        raise ValueError(f"View '{view_name}' already exists")

    # 生成压缩视图
    compressed_messages = self._compress_messages(
        self._branches[self.current_branch].messages,
        compress_rules
    )

    self._views[view_name] = Log(compressed_messages)
    self._persist_view(view_name)

    logger.info(f"Created view '{view_name}'")

def _compress_messages(
    self,
    messages: list[Message],
    rules: list[CompressRule]
) -> list[Message]:
    """压缩消息"""
    compressed = []
    i = 0

    while i < len(messages):
        message = messages[i]

        # 检查是否应该压缩
        if self._should_compress(message, rules):
            # 找到要压缩的范围
            start_idx = i
            end_idx = self._find_compress_range(i, messages, rules)

            # 生成摘要消息
            summary = self._generate_summary(messages[start_idx:end_idx + 1])
            compressed.append(summary)

            i = end_idx + 1
        else:
            compressed.append(message)
            i += 1

    return compressed

def _should_compress(self, message: Message, rules: list[CompressRule]) -> bool:
    """判断消息是否应该被压缩"""
    for rule in rules:
        if rule.matches(message):
            return True
    return False

def _find_compress_range(
    self,
    start_idx: int,
    messages: list[Message],
    rules: list[CompressRule]
) -> int:
    """找到压缩范围的结束位置"""
    # 简单的压缩：压缩接下来的 N 条消息
    max_compress_count = 10
    end_idx = min(start_idx + max_compress_count, len(messages) - 1)

    # 检查是否遇到不应该压缩的消息
    for i in range(start_idx + 1, end_idx + 1):
        if not self._should_compress(messages[i], rules):
            return i - 1

    return end_idx

def _generate_summary(self, messages: list[Message]) -> Message:
    """生成消息摘要"""
    # 提取关键信息
    key_actions = []
    for msg in messages:
        if msg.metadata and msg.metadata.tool_calls:
            tools = [call.get("name", "unknown") for call in msg.metadata.tool_calls]
            key_actions.extend(tools)

    summary_content = f"执行了 {len(messages)} 步操作: {', '.join(key_actions)}"

    return Message(
        role="system",
        content=summary_content,
        timestamp=datetime.now(),
        hide=True  # 隐藏摘要消息
    )
```

## 配置系统详解

### 1. 多层配置架构

#### 1.1 配置层次结构 (config.py:50-200)

**配置类定义**：

```python
@dataclass
class ChatConfig:
    """会话配置"""
    name: str | None = None
    model: str | None = None
    tools: list[str] = field(default_factory=list)
    tool_format: ToolFormat = "markdown"
    workspace: Path | None = None
    stream: bool = True
    interactive: bool = True
    non_interactive: bool = False
    no_confirm: bool = False
    agent_config: AgentConfig | None = None
    env: dict[str, str] = field(default_factory=dict)

    @classmethod
    def load_or_create(cls, logdir: Path, cli_config: "ChatConfig") -> "ChatConfig":
        """从文件加载或创建配置"""
        config_file = logdir / "config.toml"

        if config_file.exists():
            # 加载现有配置
            with open(config_file, 'r', encoding='utf-8') as f:
                data = tomlkit.load(f)

            chat_config = ChatConfig(**data.get("chat", {}))

            # 合并 CLI 配置
            return merge_configs(chat_config, cli_config)
        else:
            # 创建新配置
            config = cls(**dataclasses.asdict(cli_config))
            config.save(logdir)
            return config

    def save(self, logdir: Path) -> None:
        """保存配置到文件"""
        config_file = logdir / "config.toml"

        # 确保目录存在
        config_file.parent.mkdir(parents=True, exist_ok=True)

        # 准备配置数据
        config_data = {
            "chat": dataclasses.asdict(self)
        }

        # 原子性写入
        with tempfile.NamedTemporaryFile(
            mode='w',
            encoding='utf-8',
            suffix='.toml',
            dir=str(config_file.parent),
            delete=False
        ) as f:
            tomlkit.dump(config_data, f)
            f.flush()
            os.fsync(f.fileno())

        temp_path = Path(f.name)
        temp_path.replace(config_file)

@dataclass
class UserConfig:
    """用户配置"""
    prompt: UserPromptConfig = field(default_factory=UserPromptConfig)
    env: dict[str, str] = field(default_factory=dict)
    mcp: MCPConfig = field(default_factory=MCPConfig)
    providers: list[ProviderConfig] = field(default_factory=list)

@dataclass
class ProjectConfig:
    """项目配置"""
    prompt: str | None = None
    files: list[str] = field(default_factory=list)
    context_cmd: str | None = None
    rag: RagConfig = field(default_factory=RagConfig)
    plugins: PluginConfig = field(default_factory=PluginConfig)
```

#### 1.2 配置合并策略

**多层合并逻辑**：

```python
def merge_configs(*configs: dict) -> dict:
    """合并多个配置字典"""
    merged = {}

    # 按优先级合并（后面的优先级更高）
    for config in configs:
        if config is None:
            continue

        for key, value in config.items():
            if key in merged:
                # 深度合并字典
                if isinstance(merged[key], dict) and isinstance(value, dict):
                    merged[key] = merge_configs(merged[key], value)
                elif isinstance(merged[key], list) and isinstance(value, list):
                    # 合并列表（去重）
                    merged[key] = list(dict.fromkeys(merged[key] + value))
                else:
                    # 覆盖值
                    merged[key] = value
            else:
                merged[key] = value

    return merged

def get_config() -> Config:
    """获取完整配置"""
    # 1. 加载用户配置
    user_config = load_user_config()

    # 2. 加载项目配置
    project_config = load_project_config()

    # 3. 合并配置
    return Config(
        user=user_config,
        project=project_config
    )

def load_user_config() -> UserConfig:
    """加载用户配置"""
    config_dir = get_config_dir()
    config_file = config_dir / "config.toml"

    if config_file.exists():
        try:
            with open(config_file, 'r', encoding='utf-8') as f:
                data = tomlkit.load(f)
            return UserConfig(**data)
        except Exception as e:
            logger.warning(f"Failed to load user config: {e}")

    # 返回默认配置
    return UserConfig()

def load_project_config() -> ProjectConfig:
    """加载项目配置"""
    project_file = Path("gptme.toml")

    if project_file.exists():
        try:
            with open(project_file, 'r', encoding='utf-8') as f:
                data = tomlkit.load(f)
            return ProjectConfig(**data)
        except Exception as e:
            logger.warning(f"Failed to load project config: {e}")

    # 返回默认配置
    return ProjectConfig()
```

### 2. 环境变量处理

#### 2.1 环境变量系统

**环境变量优先级**：

```python
class Config:
    def get_env(self, key: str, default: str | None = None) -> str | None:
        """获取环境变量，支持多层查找"""
        # 1. 系统环境变量
        if os.environ.get(key):
            return os.environ.get(key)

        # 2. 会话环境变量
        if self.chat and key in self.chat.env:
            return self.chat.env[key]

        # 3. 项目环境变量
        if self.project and hasattr(self.project, 'env') and key in self.project.env:
            return self.project.env[key]

        # 4. 用户环境变量
        if self.user and key in self.user.env:
            return self.user.env[key]

        return default

    def set_env(self, key: str, value: str, scope: str = "session") -> None:
        """设置环境变量"""
        if scope == "session":
            if not self.chat:
                self.chat = ChatConfig()
            if not self.chat.env:
                self.chat.env = {}
            self.chat.env[key] = value

        elif scope == "project":
            if not self.project:
                self.project = ProjectConfig()
            if not self.project.env:
                self.project.env = {}
            self.project.env[key] = value

        elif scope == "user":
            if not self.user:
                self.user = UserConfig()
            if not self.user.env:
                self.user.env = {}
            self.user.env[key] = value
```

#### 2.2 敏感信息管理

**密钥管理**：

```python
import keyring
from cryptography.fernet import Fernet

class SecretsManager:
    def __init__(self):
        self.cipher_suite = Fernet(self._get_or_create_key())

    def _get_or_create_key(self) -> bytes:
        """获取或创建加密密钥"""
        key_file = Path.home() / ".config" / "gptme" / ".key"

        if key_file.exists():
            return key_file.read_bytes()
        else:
            key = Fernet.generate_key()
            key_file.parent.mkdir(parents=True, exist_ok=True)
            key_file.write_bytes(key)
            key_file.chmod(0o600)  # 限制文件权限
            return key

    def store_secret(self, service: str, key: str, value: str) -> None:
        """存储敏感信息"""
        # 使用系统密钥环
        service_key = f"{service}:{key}"

        # 加密存储
        encrypted_value = self.cipher_suite.encrypt(value.encode()).decode()
        keyring.set_password("gptme", service_key, encrypted_value)

    def get_secret(self, service: str, key: str) -> str | None:
        """获取敏感信息"""
        service_key = f"{service}:{key}"

        encrypted_value = keyring.get_password("gptme", service_key)
        if not encrypted_value:
            return None

        try:
            decrypted_value = self.cipher_suite.decrypt(encrypted_value.encode()).decode()
            return decrypted_value
        except Exception as e:
            logger.error(f"Failed to decrypt secret for {service_key}: {e}")
            return None

    def list_secrets(self, service: str) -> list[str]:
        """列出服务下的所有密钥"""
        # 注意：keyring 不提供列出功能，这里返回预定义的密钥
        service_keys = {
            "openai": ["api_key"],
            "anthropic": ["api_key"],
            "custom": ["api_key", "base_url"]
        }

        return service_keys.get(service, [])
```

### 3. 配置文件格式

#### 3.1 用户配置文件示例

**~/.config/gptme/config.toml**：

```toml
# gptme 用户配置

[prompt]
about_user = "我是一名专注于后端开发的程序员，熟练使用 Python、Go 和 Rust。"
response_preference = "提供简洁明了的回答，重点关注实用性和效率。"
system_message = "你是一个有用的AI编程助手..."

[env]
OPENAI_API_KEY = "sk-..."  # 通过密钥环管理
ANTHROPIC_API_KEY = "sk-ant-..."
DEFAULT_MODEL = "openai/gpt-4o"
TOOL_FORMAT = "markdown"

[[providers]]
name = "openai"
base_url = "https://api.openai.com/v1"
api_key_env = "OPENAI_API_KEY"
default_model = "gpt-4o"

[[providers]]
name = "anthropic"
base_url = "https://api.anthropic.com"
api_key_env = "ANTHROPIC_API_KEY"
default_model = "claude-3-sonnet-20240229"

[mcp]
servers = [
    "filesystem",
    "git",
    "postgres"
]

[tools]
allowed = ["shell", "python", "read", "write", "patch", "browser"]
blocked = ["format_disk", "delete_all"]
auto_confirm_safe = true

[ui]
theme = "dark"
show_metadata = true
enable_sounds = true
enable_vision = true

[cache]
enabled = true
max_size_mb = 512
ttl_hours = 24
```

#### 3.2 项目配置文件示例

**gptme.toml**：

```toml
# gptme 项目配置

[prompt]
prompt = "你是一个专门帮助这个项目的AI助手，熟悉项目结构和最佳实践。"

[context]
enabled = true
selector = "hybrid"
max_tokens = 5000

[rag]
enabled = true
max_results = 10
similarity_threshold = 0.7

[tools]
allowed = ["python", "read", "write", "patch"]
blocked = ["shell", "browser"]

[plugins]
paths = [
    "./custom_tools",
    "./plugins/my_plugin"
]
enabled = ["my_plugin"]

[lessons]
paths = [
    "./lessons",
    "./.gptme/lessons"
]
auto_include = true

[workspace]
auto_create = true
default_path = "./workspace"
```

#### 3.3 会话配置文件示例

**config.toml**（在会话目录中）：

```toml
# gptme 会话配置

[chat]
name = "Python Web 应用开发"
model = "openai/gpt-4o"
tools = ["python", "read", "write", "patch"]
tool_format = "markdown"
stream = true
interactive = true
non_interactive = false
no_confirm = false

[env]
WORKSPACE = "/Users/user/Projects/my_app"
DEBUG = "true"

[agent]
name = "my_assistant"
personality = "helpful"
expertise = ["python", "web_development"]
```

## 总结

gptme 的 CLI 交互和会话管理系统体现了现代命令行应用的优秀设计：

### CLI 设计优势

1. **现代化框架**：基于 Click 的声明式命令定义
2. **智能参数处理**：多层配置合并和环境变量支持
3. **丰富的命令集**：20+ 内置命令覆盖各种操作
4. **可扩展架构**：支持自定义命令和补全器

### 交互体验特色

1. **PromptToolkit 集成**：现代终端交互体验
2. **智能补全系统**：多层次自动补全支持
3. **多行输入模式**：大括号模式支持复杂输入
4. **实时流式响应**：支持流式输出和中断处理

### 会话管理创新

1. **分支管理**：类似 Git 的分支管理机制
2. **视图系统**：智能的消息压缩和摘要
3. **文件锁定**：防止多实例冲突
4. **原子性操作**：确保数据一致性

### 配置系统优势

1. **多层配置**：CLI > 会话 > 项目 > 用户 > 默认
2. **环境变量集成**：灵活的环境变量管理
3. **敏感信息保护**：密钥环和加密存储
4. **动态配置**：支持运行时配置更新

这种设计使得 gptme 能够在提供强大功能的同时，保持优秀的用户体验和可靠的数据管理能力。

---

*本文档深入解析了 gptme 的 CLI 交互和会话管理系统。下一章将详细介绍服务器架构和 Web UI 的设计与实现。*