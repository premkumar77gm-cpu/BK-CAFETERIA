# BK-CAFETERIA
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>B K CAFETERIA | Booking</title>
    <style>
        :root {
            /* Teal Green Brand Colors */
            --primary: #008080;
            --primary-light: #e6f2f2;
            --primary-dark: #006666;
            --bg: #f9fafb;
            --surface: #ffffff;
            --text-main: #1f2937;
            --text-muted: #6b7280;
            --border: #e5e7eb;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            background-color: var(--bg);
            color: var(--text-main);
            padding: 16px;
            display: flex;
            justify-content: center;
            min-height: 100vh;
        }

        .app-container {
            background-color: var(--surface);
            width: 100%;
            max-width: 480px; /* Mobile-first constraint */
            border-radius: 20px;
            box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.05);
            padding: 24px;
            display: flex;
            flex-direction: column;
            position: relative;
        }

        /* Header */
        .header {
            text-align: center;
            margin-bottom: 24px;
        }
        .header h1 {
            color: var(--primary);
            font-size: 24px;
            font-weight: 800;
            letter-spacing: 1px;
            text-transform: uppercase;
        }
        .header p {
            color: var(--text-muted);
            font-size: 14px;
            margin-top: 4px;
        }

        /* Progress Bar */
        .progress-container {
            display: flex;
            gap: 8px;
            margin-bottom: 32px;
        }
        .progress-bar {
            flex: 1;
            height: 6px;
            background-color: var(--border);
            border-radius: 4px;
            transition: background-color 0.3s ease;
        }
        .progress-bar.active {
            background-color: var(--primary);
        }

        /* Steps */
        .step-section {
            display: none;
            flex-grow: 1;
            animation: fadeIn 0.4s ease;
        }
        .step-section.active {
            display: block;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(5px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .step-title {
            font-size: 18px;
            font-weight: 700;
            margin-bottom: 16px;
        }

        /* Cards for Selection */
        .card {
            border: 2px solid var(--border);
            border-radius: 12px;
            padding: 16px;
            margin-bottom: 12px;
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            align-items: center;
            transition: all 0.2s ease;
        }
        .card:hover {
            border-color: #b2d8d8;
        }
        .card.selected {
            border-color: var(--primary);
            background-color: var(--primary-light);
        }
        .card-details h3 {
            font-size: 16px;
            margin-bottom: 4px;
        }
        .card-details p {
            font-size: 13px;
            color: var(--text-muted);
        }
        .card-price {
            font-weight: 700;
            color: var(--primary);
            font-size: 16px;
        }

        /* Forms */
        .input-group {
            margin-bottom: 16px;
        }
        .input-group label {
            display: block;
            font-size: 14px;
            font-weight: 600;
            margin-bottom: 8px;
            color: var(--text-main);
        }
        .input-group input {
            width: 100%;
            padding: 14px;
            border: 2px solid var(--border);
            border-radius: 10px;
            font-size: 16px;
            transition: border-color 0.2s;
        }
        .input-group input:focus {
            outline: none;
            border-color: var(--primary);
        }

        /* Buttons */
        .button-group {
            display: flex;
            gap: 12px;
            margin-top: 24px;
        }
        .btn {
            flex: 1;
            padding: 16px;
            border-radius: 12px;
            font-size: 16px;
            font-weight: 700;
            cursor: pointer;
            text-align: center;
            border: none;
            transition: opacity 0.2s;
        }
        .btn:active {
            opacity: 0.8;
        }
        .btn-primary {
            background-color: var(--primary);
            color: white;
        }
        .btn-primary:disabled {
            background-color: var(--border);
            cursor: not-allowed;
        }
        .btn-secondary {
            background-color: transparent;
            color: var(--primary);
            border: 2px solid var(--primary);
            flex: 0.5; /* Makes the back button a bit smaller */
        }

        /* Summary Screen */
        .summary-box {
            background-color: var(--primary-light);
            padding: 20px;
            border-radius: 12px;
            margin-bottom: 24px;
        }
        .summary-row {
            display: flex;
            justify-content: space-between;
            margin-bottom: 12px;
            font-size: 15px;
        }
        .summary-row.total {
            margin-top: 16px;
            padding-top: 16px;
            border-top: 1px dashed var(--primary);
            font-weight: 800;
            font-size: 18px;
        }
        .success-icon {
            text-align: center;
            font-size: 48px;
            margin-bottom: 16px;
        }
        
        .note {
            font-size: 12px;
            color: var(--text-muted);
            text-align: center;
            margin-top: -4px;
            margin-bottom: 16px;
            font-style: italic;
        }
    </style>
</head>
<body>

<div class="app-container">
    <div class="header">
        <h1>B K CAFETERIA</h1>
        <p>Delicious meals, served right on time.</p>
    </div>

    <div class="progress-container" id="progressBar">
        <div class="progress-bar active"></div>
        <div class="progress-bar"></div>
        <div class="progress-bar"></div>
        <div class="progress-bar"></div>
    </div>

    <div class="step-section active" id="step1">
        <h2 class="step-title">1. Select your meal time</h2>
        
        <div class="card service-option" onclick="selectService('Breakfast', '8 AM to 9 AM', 35)">
            <div class="card-details">
                <h3>Breakfast</h3>
                <p>8 AM to 9 AM</p>
            </div>
            <div class="card-price">Rs 35/-</div>
        </div>

        <div class="card service-option" onclick="selectService('Lunch', '1 PM to 2 PM', 60)">
            <div class="card-details">
                <h3>Lunch</h3>
                <p>1 PM to 2 PM</p>
            </div>
            <div class="card-price">Rs 60/-</div>
        </div>

        <div class="card service-option" onclick="selectService('Dinner', '8 PM to 9 PM', 50)">
            <div class="card-details">
                <h3>Dinner</h3>
                <p>8 PM to 9 PM</p>
            </div>
            <div class="card-price">Rs 50/-</div>
        </div>
    </div>

    <div class="step-section" id="step2">
        <h2 class="step-title">2. Add extra items</h2>
        <p class="note">Icecream & Cold drinks also available at the counter!</p>

        <div class="card extra-option" onclick="toggleExtra('Chicken', 50, this)">
            <div class="card-details"><h3>Chicken</h3></div>
            <div class="card-price">+ Rs 50/-</div>
        </div>
        <div class="card extra-option" onclick="toggleExtra('Fish', 50, this)">
            <div class="card-details"><h3>Fish</h3></div>
            <div class="card-price">+ Rs 50/-</div>
        </div>
        <div class="card extra-option" onclick="toggleExtra('Paneer', 50, this)">
            <div class="card-details"><h3>Paneer</h3></div>
            <div class="card-price">+ Rs 50/-</div>
        </div>
        <div class="card extra-option" onclick="toggleExtra('Mushroom', 50, this)">
            <div class="card-details"><h3>Mushroom</h3></div>
            <div class="card-price">+ Rs 50/-</div>
        </div>
        <div class="card extra-option" onclick="toggleExtra('Egg', 40, this)">
            <div class="card-details"><h3>Egg</h3></div>
            <div class="card-price">+ Rs 40/-</div>
        </div>
        <div class="card extra-option" onclick="toggleExtra('Curd', 20, this)">
            <div class="card-details"><h3>Curd</h3></div>
            <div class="card-price">+ Rs 20/-</div>
        </div>
    </div>

    <div class="step-section" id="step3">
        <h2 class="step-title">3. Your details</h2>
        
        <div class="input-group">
            <label for="custName">Full Name</label>
            <input type="text" id="custName" placeholder="Enter your name" oninput="checkDetails()">
        </div>

        <div class="input-group">
            <label for="custPhone">Phone Number</label>
            <input type="tel" id="custPhone" placeholder="Enter your phone number" oninput="checkDetails()">
        </div>
    </div>

    <div class="step-section" id="step4">
        <div class="success-icon">✅</div>
        <h2 class="step-title" style="text-align: center;">Booking Confirmed!</h2>
        <p style="text-align: center; color: var(--text-muted); margin-bottom: 24px;">See you at B K CAFETERIA.</p>

        <div class="summary-box">
            <div class="summary-row">
                <span id="sumName" style="font-weight: 600;">Name</span>
                <span id="sumPhone">Phone</span>
            </div>
            <hr style="border: 0; border-top: 1px solid var(--border); margin: 12px 0;">
            <div class="summary-row">
                <span id="sumService">Service</span>
                <span id="sumBasePrice">Rs 0/-</span>
            </div>
            <div id="sumExtrasContainer">
                </div>
            <div class="summary-row total">
                <span>Total Amount Payable</span>
                <span id="sumTotal">Rs 0/-</span>
            </div>
        </div>
    </div>

    <div class="button-group" id="navButtons">
        <button class="btn btn-secondary" id="btnBack" onclick="prevStep()" style="display: none;">Back</button>
        <button class="btn btn-primary" id="btnNext" onclick="nextStep()" disabled>Continue</button>
    </div>
</div>

<script>
    // Booking Data State
    const bookingData = {
        service: null,
        time: null,
        basePrice: 0,
        extras: [], // Array of objects {name, price}
        name: '',
        phone: ''
    };

    let currentStep = 1;
    const totalSteps = 4;

    // STEP 1 Logic
    function selectService(serviceName, time, price) {
        // Update State
        bookingData.service = serviceName;
        bookingData.time = time;
        bookingData.basePrice = price;

        // UI Updates
        document.querySelectorAll('.service-option').forEach(el => el.classList.remove('selected'));
        event.currentTarget.classList.add('selected');
        
        // Enable Next Button
        document.getElementById('btnNext').disabled = false;
    }

    // STEP 2 Logic
    function toggleExtra(itemName, price, element) {
        const index = bookingData.extras.findIndex(e => e.name === itemName);
        
        if (index > -1) {
            // Remove extra
            bookingData.extras.splice(index, 1);
            element.classList.remove('selected');
        } else {
            // Add extra
            bookingData.extras.push({ name: itemName, price: price });
            element.classList.add('selected');
        }
    }

    // STEP 3 Logic
    function checkDetails() {
        const nameVal = document.getElementById('custName').value.trim();
        const phoneVal = document.getElementById('custPhone').value.trim();
        
        bookingData.name = nameVal;
        bookingData.phone = phoneVal;

        // Only allow clicking "Confirm" if both fields have text
        if (nameVal.length > 0 && phoneVal.length >= 8) {
            document.getElementById('btnNext').disabled = false;
        } else {
            document.getElementById('btnNext').disabled = true;
        }
    }

    // Navigation Logic
    function updateUI() {
        // 1. Show correct step
        document.querySelectorAll('.step-section').forEach((el, index) => {
            el.classList.toggle('active', index + 1 === currentStep);
        });

        // 2. Update Progress Bar
        const progressBars = document.getElementById('progressBar').children;
        for (let i = 0; i < progressBars.length; i++) {
            if (i < currentStep) {
                progressBars[i].classList.add('active');
            } else {
                progressBars[i].classList.remove('active');
            }
        }

        // 3. Update Buttons
        const btnNext = document.getElementById('btnNext');
        const btnBack = document.getElementById('btnBack');

        // Back button visibility
        if (currentStep === 1 || currentStep === totalSteps) {
            btnBack.style.display = 'none';
        } else {
            btnBack.style.display = 'block';
        }

        // Next button logic per step
        if (currentStep === 1) {
            btnNext.textContent = 'Continue';
            btnNext.disabled = !bookingData.service; // Disabled if no service picked
        } else if (currentStep === 2) {
            btnNext.textContent = 'Continue to Details';
            btnNext.disabled = false; // Extras are optional
        } else if (currentStep === 3) {
            btnNext.textContent = 'Confirm Booking';
            checkDetails(); // Check if valid to enable
        } else if (currentStep === totalSteps) {
            // Hide buttons on final screen
            document.getElementById('navButtons').style.display = 'none';
            generateSummary();
        }
    }

    function nextStep() {
        if (currentStep < totalSteps) {
            currentStep++;
            updateUI();
        }
    }

    function prevStep() {
        if (currentStep > 1) {
            currentStep--;
            updateUI();
        }
    }

    // Build Final Screen
    function generateSummary() {
        document.getElementById('sumName').textContent = bookingData.name;
        document.getElementById('sumPhone').textContent = bookingData.phone;
        
        document.getElementById('sumService').textContent = `${bookingData.service} (${bookingData.time})`;
        document.getElementById('sumBasePrice').textContent = `Rs ${bookingData.basePrice}/-`;

        const extrasContainer = document.getElementById('sumExtrasContainer');
        extrasContainer.innerHTML = '';
        let extrasTotal = 0;

        bookingData.extras.forEach(item => {
            extrasTotal += item.price;
            extrasContainer.innerHTML += `
                <div class="summary-row" style="color: var(--text-muted);">
                    <span>+ Extra: ${item.name}</span>
                    <span>Rs ${item.price}/-</span>
                </div>
            `;
        });

        const grandTotal = bookingData.basePrice + extrasTotal;
        document.getElementById('sumTotal').textContent = `Rs ${grandTotal}/-`;
    }
</script>

</body>
</html>
