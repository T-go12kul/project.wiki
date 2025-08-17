<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>JCB Hours Meter Calculator</title>
  <style>
    /* General Page Styling */
    body {
      font-family: Arial, sans-serif;
      background-color: #f5f5f5;
      margin: 0;
      padding: 20px;
    }

    .calculator {
      max-width: 800px;
      margin: auto;
      background-color: #fff;
      border-radius: 8px;
      padding: 20px;
      box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
    }

    .header {
      background-color: #FAAB18;
      padding: 15px;
      border-radius: 6px;
      display: flex;
      align-items: center;
      color: #000;
      margin-bottom: 20px;
    }

    .logo {
      font-weight: bold;
      font-size: 24px;
      margin-right: 10px;
    }

    h1 {
      margin: 0;
      font-size: 22px;
    }

    .tabs {
      display: flex;
      margin-bottom: 20px;
    }

    .tab {
      padding: 10px 20px;
      background-color: #e0e0e0;
      cursor: pointer;
      border-radius: 4px 4px 0 0;
      margin-right: 5px;
    }

    .tab.active {
      background-color: #fff;
      font-weight: bold;
    }

    .tab-content {
      display: none;
    }

    .tab-content.active {
      display: block;
    }

    .input-group {
      margin-bottom: 15px;
    }

    label {
      font-weight: bold;
      display: block;
      margin-bottom: 5px;
    }

    input, select {
      width: 100%;
      padding: 8px;
      border-radius: 4px;
      border: 1px solid #ccc;
      box-sizing: border-box;
    }

    button {
      background-color: #FAAB18;
      border: none;
      color: #000;
      padding: 10px 15px;
      font-weight: bold;
      border-radius: 4px;
      cursor: pointer;
    }

    button:hover {
      background-color: #e09100;
    }

    .results {
      display: none;
      margin-top: 20px;
      padding: 15px;
      background-color: #f9f9f9;
      border-left: 4px solid #FAAB18;
      border-radius: 6px;
    }

    .history-entry {
      padding: 10px;
      border-bottom: 1px solid #eee;
    }

    .history-entry:last-child {
      border-bottom: none;
    }
  </style>
</head>
<body>
  <div class="calculator">
    <div class="header">
      <div class="logo">JCB</div>
      <h1>Hours Meter Calculator</h1>
    </div>

    <div class="tabs">
      <div class="tab active" onclick="showTab('calculator')">Calculator</div>
      <div class="tab" onclick="showTab('history')">History</div>
      <div class="tab" onclick="showTab('help')">Help</div>
    </div>

    <div id="calculator" class="tab-content active">
      <div class="input-group">
        <label for="machineType">Machine Type:</label>
        <select id="machineType">
          <option value="standard">Standard JCB Machine</option>
          <option value="backhoeLoader">Backhoe Loader</option>
          <option value="excavator">Excavator</option>
          <option value="telehandler">Telehandler</option>
          <option value="wheel-loader">Wheel Loader</option>
          <option value="custom">Custom</option>
        </select>
      </div>

      <div id="customFactorGroup" class="input-group" style="display: none;">
        <label for="customFactor">Custom Conversion Factor:</label>
        <input type="number" id="customFactor" step="0.01" value="1.0" min="0.1" max="10">
      </div>

      <div class="input-group">
        <label for="previousReading">Previous Meter Reading:</label>
        <input type="number" id="previousReading" min="0" step="0.1" placeholder="e.g., 1234.5">
      </div>

      <div class="input-group">
        <label for="currentReading">Current Meter Reading:</label>
        <input type="number" id="currentReading" min="0" step="0.1" placeholder="e.g., 1345.6">
      </div>

      <div class="input-group">
        <label for="date">Calculation Date:</label>
        <input type="date" id="date">
      </div>

      <button onclick="calculateHours()">Calculate Hours</button>

      <div id="results" class="results">
        <h3>Results</h3>
        <p><strong>Machine Type:</strong> <span id="resultMachineType"></span></p>
        <p><strong>Meter Difference:</strong> <span id="meterDifference"></span></p>
        <p><strong>Conversion Factor:</strong> <span id="conversionFactor"></span></p>
        <p><strong>Total Hours:</strong> <span id="totalHours"></span></p>
        <p><strong>Date:</strong> <span id="resultDate"></span></p>
      </div>
    </div>

    <div id="history" class="tab-content">
      <h2>Calculation History</h2>
      <div id="historyList"></div>
      <button onclick="clearHistory()" style="background-color: #ff6b6b; margin-top: 20px;">Clear History</button>
    </div>

    <div id="help" class="tab-content">
      <h2>JCB Hours Meter Help</h2>
      <h3>Machine Conversion Factors</h3>
      <ul>
        <li><strong>Standard:</strong> 1.0</li>
        <li><strong>Backhoe Loader:</strong> 1.1</li>
        <li><strong>Excavator:</strong> 1.2</li>
        <li><strong>Telehandler:</strong> 1.05</li>
        <li><strong>Wheel Loader:</strong> 1.15</li>
      </ul>
      <p>Enter readings and choose a machine type to get the effective operating hours.</p>
    </div>
  </div>

  <script>
    document.getElementById('date').valueAsDate = new Date();

    document.getElementById('machineType').addEventListener('change', function () {
      document.getElementById('customFactorGroup').style.display = this.value === 'custom' ? 'block' : 'none';
    });

    function showTab(tabId) {
      document.querySelectorAll('.tab-content').forEach(tab => tab.classList.remove('active'));
      document.querySelectorAll('.tab').forEach(tab => tab.classList.remove('active'));
      document.getElementById(tabId).classList.add('active');
      document.querySelector(`.tab[onclick="showTab('${tabId}')"]`).classList.add('active');
    }

    function calculateHours() {
      const machineType = document.getElementById('machineType').value;
      const previousReading = parseFloat(document.getElementById('previousReading').value);
      const currentReading = parseFloat(document.getElementById('currentReading').value);
      const date = document.getElementById('date').value;

      if (isNaN(previousReading) || isNaN(currentReading)) {
        alert("Enter valid numeric readings.");
        return;
      }
      if (currentReading < previousReading) {
        alert("Current reading must be greater than previous.");
        return;
      }

      const difference = currentReading - previousReading;
      let factor = 1.0;
      let machineName = "Standard JCB Machine";

      switch (machineType) {
        case "backhoeLoader": factor = 1.1; machineName = "Backhoe Loader"; break;
        case "excavator": factor = 1.2; machineName = "Excavator"; break;
        case "telehandler": factor = 1.05; machineName = "Telehandler"; break;
        case "wheel-loader": factor = 1.15; machineName = "Wheel Loader"; break;
        case "custom":
          factor = parseFloat(document.getElementById('customFactor').value);
          machineName = "Custom";
          break;
      }

      const total = (difference * factor).toFixed(2);

      document.getElementById("resultMachineType").textContent = machineName;
      document.getElementById("meterDifference").textContent = difference.toFixed(2);
      document.getElementById("conversionFactor").textContent = factor.toFixed(2);
      document.getElementById("totalHours").textContent = total;
      document.getElementById("resultDate").textContent = new Date(date).toLocaleDateString();
      document.getElementById("results").style.display = "block";

      saveToHistory({
        machineType: machineName,
        previousReading,
        currentReading,
        meterDifference: difference,
        conversionFactor: factor,
        totalHours: total,
        date
      });
    }

    function saveToHistory(entry) {
      let history = JSON.parse(localStorage.getItem("jcbCalculatorHistory")) || [];
      history.push({ ...entry, timestamp: new Date().toISOString() });
      localStorage.setItem("jcbCalculatorHistory", JSON.stringify(history));
      displayHistory();
    }

    function displayHistory() {
      const list = document.getElementById("historyList");
      const history = JSON.parse(localStorage.getItem("jcbCalculatorHistory")) || [];
      if (history.length === 0) {
        list.innerHTML = "<p>No calculations saved yet.</p>";
        return;
      }

      history.sort((a, b) => new Date(b.timestamp) - new Date(a.timestamp));

      list.innerHTML = history.map(entry => `
        <div class="history-entry">
          <p><strong>Date:</strong> ${new Date(entry.date).toLocaleDateString()}</p>
          <p><strong>Machine:</strong> ${entry.machineType}</p>
          <p><strong>Readings:</strong> ${entry.previousReading} → ${entry.currentReading}</p>
          <p><strong>Total Hours:</strong> ${entry.totalHours}</p>
        </div>
      `).join('');
    }

    function clearHistory() {
      if (confirm("Clear all saved calculations?")) {
        localStorage.removeItem("jcbCalculatorHistory");
        displayHistory();
      }
    }

    displayHistory();
  </script>
</body>
</html>

