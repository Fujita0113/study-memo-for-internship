# 基本用語確認
## SDKって何？
Software Development Kitの略で、ライブラリ、API、サンプルコード、ドキュメントなど、このサービスを使うための便利機能詰め合わせキットみたいな感じ

## .NETって何？
C#版のJDK
Microsoft 365 Agents ToolkitはC#で開発されているから、これが入っていないと動かないらしい？
SDKの権限が動くためには必要らしい

## 仮想環境有効化
作成
```
uv venv
```
uv run main.pyのようにしてpythonスクリプトを実行すれば、自動で仮想環境がオンになるらしい？
## 詰まったところ
### クイックスタート　12
uvは仮想環境必須なので、仮想環境を有効にしてから次のコマンドを流す。.が抜けているけど必須
```
uv pip install -e .
```

### クイックスタート　13
次のエラーログが発生。原因は.envがないこと。そして.envには詰めないといけない値があった
```
Starting Generic Agent Host with AgentFrameworkAgent...                          
                                                                                 
❌ Failed to start server: No service connection configuration provided.         
Traceback (most recent call last):                                               
  File "C:\Users\c-yuki.fujita\AgentsToolkitProjects\agent365-agentframework-python\start_with_generic_host.py", line 27, in main                                 
    create_and_run_host(AgentFrameworkAgent)                                     
    ~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^                                     
  File "C:\Users\c-yuki.fujita\AgentsToolkitProjects\agent365-agentframework-python\host_agent_server.py", line 78, in create_and_run_host
    host = GenericAgentHost(agent_class, *agent_args, **agent_kwargs)
  File "C:\Users\c-yuki.fujita\AgentsToolkitProjects\agent365-agentframework-python\host_agent_server.py", line 102, in __init__
    self.connection_manager = MsalConnectionManager(**agents_sdk_config)
                              ~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\c-yuki.fujita\AgentsToolkitProjects\agent365-agentframework-python\.venv\Lib\site-packages\microsoft_agents\authentication\msal\msal_connection_manager.py", line 60, in __init__
    raise ValueError("No service connection configuration pro
```

#### 解決手順
```
a365 setup
```
を流す。流せていないっぽい

Azure CLIへのログインが必須っぽい。
Azureのアカウントなんて持ってないんだけど、一回試してみようかな

python 3.12の古いpythonじゃないとバージョン対応していなかったので仮想環境を消して入れ直し
```
uv venv --python 3.12
.venv\Scripts\activate
uv pip install azure-cli
```
