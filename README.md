<html>
  <head>
    <title>Phishing URL Detector</title>
    <script src="https:                                                                 
  </head>
  <body>
    <h1>Phishing URL Detector</h1>
    <input id="url-input" type="text" placeholder="Enter URL">
    <button onclick="predict()">Check</button>
    <p id="result"></p>

    <script>
      async function predict() {
        const url = document.getElementById('url-input').value;
        const response = await fetch('/predict', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ url }),
        });
        const data = await response.json();
        const phishingProbability = data.phishing_probability;
        document.getElementById('result').innerText = `Phishing probability: ${phishingProbability * 100}%`;
      }
    </script>
  </body>
</html>
