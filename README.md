<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Banking UI</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <div class="container">
    <div class="card">
      <div class="balance">$0</div>
      <button class="btn deposit">Deposit</button>
      <button class="btn withdraw">Withdraw</button>
    </div>
  </div>
</body>
</html>

*/ style.css*/
/* Reset and base styles */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body, html {
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #f5f5f5;
}

/* Main container */
.container {
  width: 100%;
  max-width: 320px;
  padding: 1rem;
}

/* Card styling */
.card {
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  padding: 2rem;
  text-align: center;
}

/* Balance display */
.balance {
  font-size: 2rem;
  color: #2ecc71;
  margin-bottom: 1.5rem;
}

/* Buttons */
.btn {
  display: block;
  width: 100%;
  padding: 0.75rem;
  margin-top: 0.5rem;
  border: none;
  border-radius: 6px;
  font-size: 1rem;
  cursor: pointer;
  transition: background 0.3s ease;
}

.deposit {
  background-color: #2ecc71;
  color: white;
}

.deposit:hover {
  background-color: #27ae60;
}

.withdraw {
  background-color: #e74c3c;
  color: white;
}

.withdraw:hover {
  background-color: #c0392b;
}

/* Responsive adjustments (optional) */
@media (max-width: 480px) {
  .card {
    padding: 1.5rem 1rem;
  }

  .balance {
    font-size: 1.75rem;
  }

  .btn {
    font-size: 0.95rem;
  }
}
<img width="519" height="544" alt="Screenshot 2025-08-04 122844" src="https://github.com/user-attachments/assets/09e4224f-c7a6-43c5-b533-4268da9e54c8" />
