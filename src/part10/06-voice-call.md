# 语音与通话 (Voice and Calls)

OpenClaw 支持实时语音交互和电话通话，使 AI 能够通过声音与人类沟通。这为无障碍访问、车载系统和自动化客服提供了无限可能。

## 核心技术栈

1.  **语音转文本 (STT)**: 使用 OpenAI Whisper 或 Google Speech-to-Text 将语音实时转换为文本。
2.  **文本转语音 (TTS)**: 使用 ElevenLabs 或 OpenAI TTS 生成自然流畅、具有情感表现力的语音。
3.  **实时流式传输 (Streaming)**: 基于 WebSocket 实现极低延迟的音频流传输。
4.  **电话集成 (Telephony Integration)**: 通过 Twilio 或类似服务拨打和接听电话。

## 语音交互模式

*   **对讲模式 (Push-to-Talk)**: 用户按下按钮说话，松开后 AI 回复。适用于移动端应用。
*   **全双工模式 (Full-Duplex)**: 双方可以随时说话，AI 能够识别并处理插话（VAD - Voice Activity Detection）。

## 实现示例：自动化电话预约

```python
from openclaw import VoiceAgent

# 1. 配置语音代理
agent = VoiceAgent(
    voice="eleven_labs_bella",
    stt_model="whisper-1",
    telephony_provider="twilio"
)

# 2. 拨打电话并执行任务
call = agent.make_call(
    to="+1234567890",
    task="拨打牙医诊所电话，预约下周二下午 3 点的洗牙服务。"
)

# 3. 监听通话状态
@call.on_event("completed")
def on_call_done(result):
    print(f"预约结果：{result}")
```

## 电话自动化场景

*   **预约服务**: 拨打餐厅、诊所或理发店电话进行预约。
*   **客户支持**: 自动接听常见问题并提供解答，必要时转接人工。
*   **外呼通知**: 拨打电话通知用户重要事件（如快递到达、会议提醒）。

## 隐私与合规

*   **录音告知**: 在通话开始时告知对方正在录音，符合法律要求。
*   **数据加密**: 确保语音数据在传输和存储过程中的安全。
*   **合规性**: 遵守当地关于自动拨号和录音的法律法规（如 GDPR, CCPA）。

