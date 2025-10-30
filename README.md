<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Expenses & Savings Tracker (Instant Update)</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    :root {
      --primary: #2563eb;
      --secondary: #16a34a;
      --danger: #dc2626;
      --bg: #f9fafb;
      --card: #ffffff;
      --radius: 12px;
    }

    body {
      font-family: system-ui, sans-serif;
      background: var(--bg);
      margin: 0;
      padding: 0;
    }

    header {
      background: var(--primary);
      color: white;
      padding: 16px;
      text-align: center;
    }

    main {
      max-width: 900px;
      margin: 24px auto;
      padding: 0 16px;
    }

    .card {
      background: var(--card);
      padding: 20px;
      border-radius: var(--radius);
      box-shadow: 0 4px 12px rgba(0,0,0,0.05);
      margin-bottom: 20px;
    }

    h2 {
      margin: 0 0 12px 0;
      font-size: 18px;
      color: #111827;
    }

    form {
      display: grid;
      grid-template-columns: 1fr 1fr 1fr auto;
      gap: 12px;
      align-items: center;
    }

    input, select {
      padding: 8px;
      border: 1px solid #d1d5db;
      border-radius: 8px;
      font-size: 14px;
    }

    button {
      padding: 10px 14px;
      border: none;
      border-radius: 8px;
      background: var(--primary);
      color: white;
      cursor: pointer;
      font-weight: 500;
    }
    button:hover { opacity: 0.9; }

    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 12px;
    }

    th, td {
      text-align: left;
      padding: 10px;
      border-bottom: 1px solid #e5e7eb;
      font-size: 14px;
    }

    th {
      background: #f3f4f6;
    }

    .income { color: var(--secondary); font-weight: 600; }
    .expense { color: var(--danger); font-weight: 600; }

    .summary {
      display: flex;
      justify-content: space-between;
      font-size: 16px;
      font-weight: 600;
      margin-top: 12px;
    }
  </style>
</head>
<body>
  <header>
    <h1>Expenses & Savings Tracker</h1>
  </header>

  <main>
    <!-- Add Entry -->
    <div class="card">
      <h2>Add Transaction</h2>
      <form id="transactionForm">
        <input type="text" id="desc" placeholder="Description" required>
        <input type="number" id="amount" placeholder="Amount" required>
        <select id="type">
          <option value="income">Income</option>
          <option value="expense">Expense</option>
        </select>
        <button type="submit">Add</button>
      </form>
    </div>

    <!-- Transactions List -->
    <div class="card">
      <h2>Transactions</h2>
      <table id="transactionsTable">
        <thead>
          <tr>
            <th>Description</th>
            <th>Amount (₹)</th>
            <th>Type</th>
          </tr>
        </thead>
        <tbody></tbody>
      </table>
      <div class="summary">
        <div>Total Income: <span id="totalIncome">₹0</span></div>
        <div>Total Expense: <span id="totalExpense">₹0</span></div>
        <div>Savings: <span id="savings">₹0</span></div>
      </div>
    </div>
  </main>

  <script>
    const form = document.getElementById("transactionForm");
    const tableBody = document.querySelector("#transactionsTable tbody");
    const totalIncomeEl = document.getElementById("totalIncome");
    const totalExpenseEl = document.getElementById("totalExpense");
    const savingsEl = document.getElementById("savings");
    const descInput = document.getElementById("desc");
    const amountInput = document.getElementById("amount");
    const typeSelect = document.getElementById("type");

    let transactions = [];

    form.addEventListener("submit", (e) => {
      e.preventDefault();
      addTransaction();
    });

    // Add transaction function
    function addTransaction() {
      const desc = descInput.value.trim();
      const amount = parseFloat(amountInput.value);
      const type = typeSelect.value;

      if (!desc || isNaN(amount) || amount <= 0) return;

      // Save transaction
      const transaction = { desc, amount, type };
      transactions.push(transaction);

      // Update UI
      renderTable();
      updateSummary();

      form.reset();
    }

    // Render transactions
    function renderTable() {
      tableBody.innerHTML = "";
      transactions.forEach(t => {
        const row = document.createElement("tr");
        row.innerHTML = `
          <td>${t.desc}</td>
          <td>${t.amount.toFixed(2)}</td>
          <td class="${t.type}">${t.type}</td>
        `;
        tableBody.appendChild(row);
      });
    }

    // Update summary totals instantly
    function updateSummary() {
      let income = 0, expense = 0;
      transactions.forEach(t => {
        if (t.type === "income") income += t.amount;
        else expense += t.amount;
      });

      totalIncomeEl.textContent = "₹" + income.toFixed(2);
      totalExpenseEl.textContent = "₹" + expense.toFixed(2);
      savingsEl.textContent = "₹" + (income - expense).toFixed(2);
    }

    // Instant preview while typing
    amountInput.addEventListener("input", () => {
      const tempAmount = parseFloat(amountInput.value) || 0;
      const tempType = typeSelect.value;

      let income = 0, expense = 0;
      transactions.forEach(t => {
        if (t.type === "income") income += t.amount;
        else expense += t.amount;
      });

      if (tempType === "income") income += tempAmount;
      else expense += tempAmount;

      totalIncomeEl.textContent = "₹" + income.toFixed(2);
      totalExpenseEl.textContent = "₹" + expense.toFixed(2);
      savingsEl.textContent = "₹" + (income - expense).toFixed(2);
    });

    typeSelect.addEventListener("change", () => {
      amountInput.dispatchEvent(new Event("input")); // trigger recalculation instantly
    });
  </script>
</body>
</html>