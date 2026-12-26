# omp 桥接

查看会话工作台、候选网关与诊断。选择卡片只预览；切换和重启可能中断在途请求。

## 构建与启动

从仓库根目录执行：

```powershell
.\omp-bridge\build.cmd
```

核对依赖与本机配置后，在仓库根目录启动：

```powershell
.\omp-bridge\bin\OmpBridge.exe
```

## 使用前请确认

运行依赖 Windows WMI、配置中的 Python、已有网关和本地服务配置。示例中的服务器开发版使用保留占位域名 `gateway.example.invalid`，不会显示为可切换目标；部署者必须在维护和验证真实 endpoint 后，才可将其加入本地选择列表。AXO 本地适配脚本在 payload 下；AxonHub 和 Octopus 外部服务适配器、个人前台扩展及服务数据库不在包中。请只接入自己有权使用的网关。
