import express from "express";
import cors from "cors";

const app = express();
app.use(cors());
app.use(express.json());
app.use(express.static("public"));

app.post("/api/chat", async (req, res) => {
  const { AI_API_URL, AI_API_KEY, AI_MODEL } = process.env;

  if (!AI_API_URL || !AI_API_KEY || !AI_MODEL) {
    return res.status(503).json({
      error: "AI ще не підключений. Потрібно налаштувати API."
    });
  }

  try {
    const response = await fetch(
      AI_API_URL.replace(/\/$/, "") + "/chat/completions",
      {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          "Authorization": `Bearer ${AI_API_KEY}`
        },
        body: JSON.stringify({
          model: AI_MODEL,
          messages: [{ role: "user", content: req.body.message }]
        })
      }
    );

    const data = await response.json();

    if (!response.ok) {
      return res.status(502).json({ error: "Помилка AI-провайдера." });
    }

    res.json({
      reply: data.choices?.[0]?.message?.content || "Немає відповіді."
    });
  } catch {
    res.status(500).json({ error: "Помилка сервера." });
  }
});

app.listen(process.env.PORT || 3000, "0.0.0.0");