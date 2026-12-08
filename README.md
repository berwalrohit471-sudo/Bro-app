# Bro-app
<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Bro — Tumhara Apna Dost & Guide</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    body {
      background: #0f172a;
      color: #f8fafc;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      padding: 12px;
    }

    .app-container {
      width: 100%;
      max-width: 480px;
      height: 88vh;
      max-height: 760px;
      background: #1e293b;
      border: 1px solid #334155;
      border-radius: 20px;
      display: flex;
      flex-direction: column;
      overflow: hidden;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.45);
    }

    .header {
      background: #0f172a;
      padding: 16px 20px;
      border-bottom: 1px solid #334155;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .header h1 {
      font-size: 1.35rem;
      font-weight: 700;
      color: #38bdf8;
    }

    .header span {
      font-size: 0.8rem;
      color: #94a3b8;
    }

    .chat-area {
      flex: 1;
      padding: 18px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .message {
      max-width: 84%;
      padding: 12px 15px;
      border-radius: 16px;
      line-height: 1.48;
      font-size: 0.95rem;
      white-space: pre-line;
    }

    .bot-msg {
      background: #334155;
      color: #f8fafc;
      align-self: flex-start;
      border-bottom-left-radius: 4px;
    }

    .user-msg {
      background: #0284c7;
      color: #ffffff;
      align-self: flex-end;
      border-bottom-right-radius: 4px;
    }

    .quick-actions {
      padding: 0 18px 12px;
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .quick-btn {
      background: #0f172a;
      color: #e2e8f0;
      border: 1px solid #475569;
      padding: 8px 12px;
      border-radius: 999px;
      font-size: 0.82rem;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .quick-btn:hover {
      background: #38bdf8;
      color: #0f172a;
      border-color: #38bdf8;
      font-weight: 600;
    }

    .input-area {
      background: #0f172a;
      padding: 12px 14px;
      border-top: 1px solid #334155;
      display: flex;
      gap: 10px;
    }

    .input-area input {
      flex: 1;
      background: #1e293b;
      border: 1px solid #475569;
      color: #f8fafc;
      padding: 11px 14px;
      border-radius: 12px;
      font-size: 0.95rem;
      outline: none;
    }

    .input-area input:focus {
      border-color: #38bdf8;
    }

    .input-area button {
      background: #38bdf8;
      color: #0f172a;
      border: none;
      padding: 0 18px;
      border-radius: 12px;
      font-weight: 700;
      cursor: pointer;
      font-size: 0.92rem;
    }

    .input-area button:hover {
      background: #7dd3fc;
    }
  </style>
</head>
<body>
  <div class="app-container">
    <div class="header">
      <h1>Bro</h1>
      <span>Tumhara Apna Dost &amp; Guide</span>
    </div>

    <div class="chat-area" id="chatArea">
      <div class="message bot-msg">Hey Bro! Kaise ho? Padhai, career, kaam, ya zindagi ki koi bhi uljhan ho—bina kisi tension ke batao. Main yahin hoon.</div>
    </div>

    <div class="quick-actions" id="quickActions">
      <button class="quick-btn" onclick="sendQuick('Padhai aur Exam ki tension')">📚 Padhai aur Exam ki tension</button>
      <button class="quick-btn" onclick="sendQuick('Aage kya karun (Career / Kaam)')">🚀 Aage kya karun (Career / Kaam)</button>
      <button class="quick-btn" onclick="sendQuick('Kisi faisle mein uljhan hai')">🤔 Kisi faisle mein uljhan hai</button>
    </div>

    <form class="input-area" onsubmit="handleSubmit(event)">
      <input
        type="text"
        id="userInput"
        placeholder="Yahan apni baat likho..."
        autocomplete="off"
        required
      />
      <button type="submit">Bhejo</button>
    </form>
  </div>

  <script>
    const chatArea = document.getElementById("chatArea");
    const userInput = document.getElementById("userInput");

    function addMessage(text, sender) {
      const msgDiv = document.createElement("div");
      msgDiv.className = `message ${sender === "user" ? "user-msg" : "bot-msg"}`;
      msgDiv.textContent = text;
      chatArea.appendChild(msgDiv);
      chatArea.scrollTop = chatArea.scrollHeight;
    }

    function getBroReply(text) {
      const lower = text.toLowerCase();

      if (lower.includes("padhai") || lower.includes("exam") || lower.includes("test")) {
        return "Samajh gaya bro. Jab exam ya padhai ka load badhta hai toh sab ek saath bhari lagne lagta hai.\n\nAaj ke liye sirf ek chhota kaam karte hain: kaunsa subject ya topic sabse zyada dara raha hai? Wahi se shuru karte hain.";
      }

      if (lower.includes("career") || lower.includes("kaam") || lower.includes("aage")) {
        return "Aage ka rasta tab saaf hota hai jab hum bina shor-sharabe ke apni asli taqat dekhte hain.\n\nAbhi tum kis stage par ho (school, college, ya kaam), aur tumhe kya karne mein sabse zyada maza aata hai?";
      }

      if (lower.includes("faisle") || lower.includes("uljhan") || lower.includes("confused")) {
        return "Jab do raaste dikhein aur samajh na aaye ki kaunsa sahi hai, toh pehle ek saans lo—har faisla life ka aakhiri faisla nahi hota.\n\nKis do cheezon ke beech atke ho, seedhe-seedhe batao?";
      }

      return "Main sun raha hoon bro. Thoda aur detail mein batao ki abhi kya chal raha hai—hum mil kar iska seedha aur practical hal nikalenge.\n\nIs waqt tumhari sabse badi pareshani kya hai?";
    }

    function sendQuick(text) {
      addMessage(text, "user");
      setTimeout(() => {
        addMessage(getBroReply(text), "bot");
      }, 300);
    }

    function handleSubmit(e) {
      e.preventDefault();
      const text = userInput.value.trim();
      if (!text) return;
      addMessage(text, "user");
      userInput.value = "";
      setTimeout(() => {
        addMessage(getBroReply(text), "bot");
      }, 350);
    }
  </script>
</body>
</html>
