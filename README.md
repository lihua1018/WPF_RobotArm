# WPF_RobotArm
機械手臂 (控制器) 人機介面設計與 VLA 結合
#OPC UA 連線與機械手臂狀態監聽實作計畫

## 概述

在 `MainWindow.xaml` 的底部狀態列新增持續監聽功能，監控 OPC UA 連線狀態與機械手臂初始化狀態。當連線斷開時顯示警告並自動停止運動。

## 架構設計

```mermaid
graph TD
    A[MainWindow] --> B[OPC UA Client Manager]
    A --> C[Status Monitor Timer]
    C --> D[檢查 OPC UA 連線]
    C --> E[檢查機械手臂狀態]
    D --> F{連線狀態}
    F -->|已連線| G[更新狀態列]
    F -->|斷線| H[顯示警告]
    H --> I[自動停止運動]
    H --> J[提醒按急停]
    E --> K{初始化狀態}
    K -->|已初始化| L[更新狀態列]
    K -->|未初始化| M[顯示警告]
```



## 實作步驟

### 1. 新增 OPC UA 函式庫依賴

- 在 `Wpf_RobotArm.csproj` 新增 PackageReference：
- `OPCFoundation.NetStandard.Opc.Ua` (最新穩定版)
- `OPCFoundation.NetStandard.Opc.Ua.Client` (最新穩定版)

### 2. 建立 OPC UA 客戶端管理類別

建立 `Services/OpcUaClientManager.cs`：

- 封裝 OPC UA 連線邏輯
- 提供連線/斷線方法
- 提供連線狀態屬性 (`IsConnected`)
- 實作連線狀態變更事件
- 使用 Session 的 `KeepAlive` 機制監控連線

### 3. 更新 MainWindow.xaml.cs

在 `MainWindow.xaml.cs` 中：**新增欄位：**

- `OpcUaClientManager opcUaClient` - OPC UA 客戶端實例
- `DispatcherTimer statusMonitorTimer` - 狀態監聽計時器（1秒間隔）
- `bool lastOpcUaConnectionState` - 記錄上次連線狀態（用於偵測狀態變更）
- `bool lastRobotArmInitState` - 記錄上次初始化狀態

**修改 `ConnectOpcUa()` 方法：**

- 實作真實的 OPC UA 連線邏輯
- 使用 `OpcUaClientManager` 連線到指定 IP:Port
- 更新狀態列顯示

**修改 `DisconnectOpcUa()` 方法：**

- 呼叫 `OpcUaClientManager.Disconnect()`
- 更新狀態列顯示

**新增 `StatusMonitorTimer_Tick()` 方法：**

- 檢查 OPC UA 連線狀態（透過 `opcUaClient.IsConnected`）
- 檢查機械手臂初始化狀態（透過 `InitContent.IsSystemInitialized` 和 `InitContent.CurrentManipulator.CheckDrvStatus()`）
- 偵測狀態變更並觸發相應處理

**新增 `OnOpcUaConnectionLost()` 方法：**

- 顯示警告 MessageBox：「OPC UA 連線已斷開！請立即按下急停按鈕！」
- 自動呼叫 `StopAllMotion()` 和 `EmergencyStopTask()`
- 更新狀態列為紅色警告狀態

**新增 `UpdateStatusBar()` 方法：**

- 更新 `ConnectionStatus` TextBlock 顯示 OPC UA 連線狀態
- 新增 `RobotArmStatus` TextBlock 顯示機械手臂初始化狀態
- 根據狀態設定不同顏色（綠色=正常，橙色=警告，紅色=錯誤）

### 4. 更新 MainWindow.xaml

在狀態列 (`StatusBar`) 中：

- 保留現有的 `ConnectionStatus` TextBlock（用於顯示 OPC UA 狀態）
- 新增 `RobotArmStatus` TextBlock（用於顯示機械手臂初始化狀態）
- 調整佈局以容納兩個狀態顯示

### 5. 初始化監聽機制

在 `MainWindow` 建構函式中：

- 初始化 `OpcUaClientManager` 實例
- 建立並啟動 `statusMonitorTimer`（間隔 1 秒）
- 訂閱 OPC UA 連線狀態變更事件

## 檔案修改清單

1. **Wpf_RobotArm.csproj** - 新增 NuGet 套件引用
2. **Services/OpcUaClientManager.cs** - 新建 OPC UA 客戶端管理類別
3. **MainWindow.xaml** - 更新狀態列 UI，新增機械手臂狀態顯示
4. **MainWindow.xaml.cs** - 實作監聽邏輯與事件處理

## 技術細節

### OPC UA 連線檢查

- 使用 Session 的 `KeepAlive` 機制自動偵測連線中斷
- 定期檢查 Session 狀態（`Session.Connected`）
- 處理連線逾時與網路錯誤

### 機械手臂狀態檢查

- 檢查 `InitContent.IsSystemInitialized` 屬性
- 呼叫 `InitContent.CurrentManipulator?.CheckDrvStatus()` 檢查驅動器狀態
- 檢查錯誤碼：`InitContent.CurrentManipulator?.GetErrorCode()`

### 狀態列顯示格式

- OPC UA: `"OPC UA: Connected"` (綠色) / `"OPC UA: Disconnected"` (紅色)
- 機械手臂: `"Robot: Initialized"` (綠色) / `"Robot: Not Initialized"` (橙色)

## 注意事項

- OPC UA 連線操作需在背景執行緒進行，UI 更新需透過 `Dispatcher.Invoke`
