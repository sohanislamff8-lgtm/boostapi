const express = require("express");
const axios = require("axios");

const app = express();
app.use(express.json());

app.post("/api/run-boost", async (req, res) => {
  try {
    const { access_token, ad_account_id, post_id } = req.body;

    let ad = await axios.post(
      `https://graph.facebook.com/v19.0/${ad_account_id}/ads`,
      {
        name: "Auto Ad",
        status: "ACTIVE",
        access_token
      }
    );

    res.json({ success: true, ad_id: ad.data.id });

  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

app.listen(3000, () => console.log("Server running"));
