const express = require('express');
const app = express();
const port = 3000;

app.use(express.json());

app.post('/api/test/:number', (req, res) => {
    const urlNumber = req.params.number;
    const headerId = req.headers.id;
    const bodyArray = req.body;

    if (!Array.isArray(bodyArray)) {
        return res.status(400).json({ message: "not found" });
    }

    const foundItem = bodyArray.find(item => {
        return item.BodyId === headerId || item.BodyIdNumber === urlNumber;
    });

    if (foundItem) {
        res.json(foundItem);
    } else {
        res.status(404).json({ message: "not found" });
    }
});

app.listen(port, () => {
    console.log(`Server running on port ${port}`);
});
#package.json
{
  "name": "esb-test",
  "version": "1.0.0",
  "main": "app.js",
  "dependencies": {
    "express": "^4.18.0"
  }
}
