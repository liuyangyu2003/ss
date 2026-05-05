# ss
```mermaid
graph TD
    %% 样式定义
    classDef user fill:#f9f9f9,stroke:#333,stroke-width:2px;
    classDef clientBlue fill:#d9e1f2,stroke:#4f81bd,stroke-width:1px;
    classDef clientOrange fill:#fce4d6,stroke:#e36c09,stroke-width:1px;
    classDef clientPurple fill:#e4dfec,stroke:#963634,stroke-width:1px;
    classDef cloudGreen fill:#e2efda,stroke:#76923c,stroke-width:1px;
    classDef db fill:#f2dcdb,stroke:#953734,stroke-width:1px;

    User((👤 用户)):::user
    
    User -- "1. 用户query:\n为我订阅每日股市总结\n今日股市总结" --> UI

    subgraph 端 [端侧 (Client)]
        subgraph YOYO_Assistant [YOYO助理]
            UI[交互框架]:::clientBlue --> VoiceSDK[voiceServicesSDK]:::clientBlue
            VoiceSDK --> CmdMgr[指令管理]:::clientBlue
            
            CmdMgr -- "3. 领域分发" --> BizDomain[业务领域 - 沈金明\n问答业务 / QA\n请求订阅出卡 / 追问]:::clientPurple
            
            BizDomain -- "6. 请求主端出卡\n(主动/引导订阅)" --> SubMgrClient[订阅管理 主端 - 李恒\n引导订阅卡片 / 订阅DP\n订阅弹窗卡片 / 订阅接口封装\n订阅设置 / 订阅事件捕获]:::clientOrange
        end
        
        subgraph YOYO_Suggest [YOYO建议]
            GlobalReach[全局触达 - 张元武\n通知栏 / 卡片集]:::clientBlue
            Brain[大脑\n计划类事件管理]:::clientBlue
            
            Brain -- "9.2 请求出卡" --> GlobalReach
        end
        
        GlobalReach -- "点击上屏" --> SubMgrClient
        SubMgrClient -- "8. 订阅任务事件推送" --> Brain
    end

    subgraph 云 [云侧 (Cloud)]
        IntentControl[意图中控 - 吕思佳\n意图识别]:::clientPurple
        QAACloud[问答云 - 沈金明\n问答\n引导订阅卡片组装\n调用引导订阅推荐]:::clientPurple
        
        SubMgrCloud[订阅管理 云端 - 郭亚彬\n订阅管理(订阅、修改、解订阅)\n订阅查询 / 订阅点击上报\n引导订阅推荐模型能力集成]:::clientOrange
        
        AgentModel[Agent算法模型 - 杨帆\n引导订阅推荐]:::cloudGreen
        
        ServiceDispatch[服务分发中控 - 商亚桥]:::clientPurple
        HISP[HISP]:::clientBlue
        ThirdLLM[三方LLM\n(豆包)]:::clientBlue
        
        SubDB[(订阅DB)]:::clientOrange
        
        ScenarioCloud[YOYO建议场景云 - 徐文涛\n场景管理]:::clientPurple
    end

    %% 跨端/云交互连接线
    CmdMgr -- "2. 意图识别" --> IntentControl
    BizDomain -- "4. 问答请求上云处理" --> QAACloud
    
    QAACloud -- "4.1 问答llm调用" --> ServiceDispatch
    ServiceDispatch --> HISP --> ThirdLLM
    
    QAACloud -- "4.2 金融类问答\n引导订阅推荐调用" --> SubMgrCloud
    
    SubMgrCloud -- "5. 模型调用" --> AgentModel
    
    SubMgrClient -- "7. 订阅设置保存" --> SubMgrCloud
    SubMgrCloud --> SubDB
    
    Brain -- "9.1 拉取配置" --> ScenarioCloud
```
