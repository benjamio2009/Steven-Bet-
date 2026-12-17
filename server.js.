const express = require("express");
const cors = require("cors");

const app = express();

app.use(cors());
app.use(express.json());

app.get("/", (req, res) => {
  res.send("STEVEN BET SERVER IS RUNNING!");
});

app.get("/api/fixtures", async (req, res) => {
  try {
    const response = await fetch(
      "https://v3.football.api-sports.io/fixtures?live=all",
      {
        headers: {
          "x-apisports-key": process.env.API_FOOTBALL_KEY
        }
      }
    );

    const data = await response.json();
    res.json(data);
  } catch (error) {
    res.status(500).json({ error: "Football data unavailable" });
  }
});

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
  console.log("STEVEN BET server is running");
});
