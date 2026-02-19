# simple-atm
#ATM project using HTML and JavaScript
<!DOCTYPE html>
<html>
<head>
    <title>Simple ATM</title>
</head>
<body>

<h2>Simple ATM Machine</h2>

Enter Amount:
<input type="number" id="amt"><br><br>

<button onclick="deposit()">Deposit</button>
<button onclick="withdraw()">Withdraw</button>
<button onclick="balanceCheck()">Check Balance</button>
<button onclick="exitATM()">Exit</button>

<p id="output"></p>

<script>

var balance = 0;

function deposit() {
    var amount = Number(document.getElementById("amt").value);

    if (amount > 0) {
        balance = balance + amount;
        output.innerHTML = "Balance: " + balance;
    } else {
        output.innerHTML = "Enter valid amount";
    }
}

function withdraw() {
    var amount = Number(document.getElementById("amt").value);

    if (amount > 0 && amount <= balance) {
        balance = balance - amount;
        output.innerHTML = "Balance: " + balance;
    } else {
        output.innerHTML = "Not enough balance";
    }
}

function balanceCheck() {
    output.innerHTML = "Current Balance: " + balance;
}

function exitATM() {
    output.innerHTML = "Thank You!";
}

</script>

</body>
</html>
