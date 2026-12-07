# 📡 Rumor Radar
### An AI fact-checking prompt for the messages you get on WhatsApp
**رادار الإشاعات: الصق أي رسالة "عاجل… انشرها" ويفحصها لك بالمصادر**

![Prompt Engineering](https://img.shields.io/badge/Prompt-Engineering-blue) ![Fact Check](https://img.shields.io/badge/Fact-Checking-orange) ![Works with](https://img.shields.io/badge/Works%20with-ChatGPT%20%7C%20Claude%20%7C%20Gemini-green)

> Tool #2 in my AI-tools series, after the [Cross-Verified News Prompt](https://github.com/alkaki412/Cross-Verified-News-Prompt).

---

## 🎯 The problem
"Urgent… share it!" messages spread fast on WhatsApp: fake decisions, wrong numbers, health myths. Most people can't easily check them.

## ⚙️ How it works
1. **Breaks the message into claims:** numbers, dates, names, decisions
2. **Searches each claim** in official government sources, news agencies and fact-checking sites
3. **Gives a verdict with evidence and links**, never without a source

## 🎨 Four color-coded verdicts
| Color | Verdict |
|---|---|
| 🟢 | True · صحيح |
| 🟡 | Misleading · مضلل |
| 🔴 | False · كاذب |
| ⚪ | Unconfirmed · غير مؤكد |

## 🧪 Example test
**Rumor:** "Restaurants will cancel human jobs and replace them with AI."

**Result: 🟡 Misleading**
- ✔️ Real automation exists for specific tasks (ordering, payment, inventory)
- ✖️ No decision exists to cancel human jobs
- 💡 The industry itself says AI supports staff rather than replacing them

## 🛡️ Built-in safety rules
- No evidence → "Unconfirmed". It never guesses.
- Never invents sources or links
- Neutral and polite, no mockery of whoever shared the rumor

## 🚀 How to use
1. Open **[prompt.md](prompt.md)** and copy the prompt
2. Paste it into ChatGPT, Claude or Gemini
3. Replace the last line with the message you want to check
4. Make sure **web search is ON**

## 🛠️ Skills shown
`Prompt Engineering` `Fact-Checking` `Misinformation` `AI Tools` `Community Engagement`

---
👤 **Ahmed Kaki** · [All my links](https://rbt.bio/ahmed-kaki)
