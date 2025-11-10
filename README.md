# 信通 (Xintong) v0.1 JSON 协议规范

所有通信均基于 JSON over WebSockets。

---

### 1. `register` (Client -> Core)

**方向：** 客户端在 WebSocket 连接成功后，**必须**发送的第一条消息。
**目的：** 向 Core 注册自己的身份和能力。

```json
{
  "type": "register",
  "agent_id": "math-agent-001",
  "capabilities": [
    "service:math/add",
    "service:math/subtract"
  ]
}

### 2. register_ack (Core -> Client)
**方向：** Core -> 客户端 
**目的：** 确认注册成功。

```json

{
  "type": "register_ack",
  "status": "success",
  "message": "Agent 'math-agent-001' registered."
}

### 3. request (Client -> Core -> Client)
**方向：** 客户端 A -> Core -> 客户端 B 
**目的：** 请求另一个 Agent 执行任务。

```json

{
  "type": "request",
  "message_id": "uuid-1234-abcd",
  "source_agent_id": "web-agent-a",
  "target_agent_id": "math-agent-001",
  "service": "math",
  "method": "add",
  "payload": {"a": 10, "b": 20}
}

### 4. response (Client -> Core -> Client)
**方向：** 客户端 B -> Core -> 客户端 A 
**目的：** 返回任务的执行结果。

```json

{
  "type": "response",
  "correlation_id": "uuid-1234-abcd",
  "source_agent_id": "math-agent-001",
  "target_agent_id": "web-agent-a",
  "status": 200,
  "payload": {"result": 30}
}

### 5. error_response (Core -> Client)
**方向：** Core -> 客户端 A 
**目的：** 当路由失败时（例如 Agent B 不在线），Core 主动返回错误。

```json

{
  "type": "response",
  "correlation_id": "uuid-1234-abcd",
  "source_agent_id": "xintong-core",
  "target_agent_id": "web-agent-a",
  "status": 404,
  "payload": {"error": "Target agent 'math-agent-001' not found."}
}