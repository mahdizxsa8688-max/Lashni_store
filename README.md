<!DOCTYPE html>
<html lang="fa">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>فروشگاه لشنی</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            direction: rtl;
            text-align: center;
        }
        header {
            background-color: #4CAF50;
            color: white;
            padding: 20px;
        }
        main {
            padding: 20px;
        }
        footer {
            background-color: #f1f1f1;
            padding: 10px;
            position: fixed;
            bottom: 0;
            width: 100%;
        }
        .form-container, .store-container, .order-container, .verify-container {
            margin: 20px auto;
            max-width: 500px;
        }
        input[type="text"], input[type="number"], input[type="tel"] {
            padding: 10px;
            margin: 5px;
            width: 150px;
            border: 1px solid #ccc;
            border-radius: 4px;
        }
        button {
            padding: 10px 20px;
            background-color: #4CAF50;
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
        }
        button:hover {
            background-color: #45a049;
        }
        #welcomeMessage, #totalPrice, #orderMessage, #verifyMessage {
            margin-top: 20px;
            font-size: 1.2em;
            color: #333;
        }
        .store-container, .order-container, .verify-container {
            display: none;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }
        th, td {
            border: 1px solid #ddd;
            padding: 8px;
        }
        th {
            background-color: #f2f2f2;
        }
        .note {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 10px;
        }
        canvas {
            border: 1px solid #ccc;
            margin: 10px auto;
        }
    </style>
</head>
<body>
    <header>
        <h1>به فروشگاه لشنی خوش آمدید!</h1>
    </header>
    <main>
        <div id="nameForm" class="form-container">
            <h3>اطلاعات خود را وارد کنید</h3>
            <input type="text" id="firstName" placeholder="نام">
            <input type="text" id="lastName" placeholder="نام خانوادگی">
            <input type="tel" id="phoneNumber" placeholder="شماره تلفن (۱۱ رقم)">
            <br>
            <button onclick="sendCode()">ارسال کد تأیید</button>
            <p id="welcomeMessage"></p>
        </div>
        <div id="verifySection" class="verify-container">
            <h3>کد تأیید را وارد کنید</h3>
            <p>کد ۵ رقمی زیر را وارد کنید:</p>
            <canvas id="captchaCanvas" width="150" height="50"></canvas>
            <input type="text" id="verificationCode" placeholder="کد ۵ رقمی">
            <br>
            <button onclick="verifyCode()">تأیید کد</button>
            <p id="verifyMessage"></p>
        </div>
        <div id="storeSection" class="store-container">
            <h2>فروشگاه لشنی</h2>
            <p id="greeting"></p>
            <p class="note">نکته: قیمت‌ها به ازای هر کیلوگرم است. عدد وارد شده در ستون تعداد به معنای کیلوگرم می‌باشد (مثلاً عدد ۱ یعنی ۱ کیلوگرم).</p>
            <table>
                <tr>
                    <th>میوه</th>
                    <th>قیمت (تومان / کیلوگرم)</th>
                    <th>تعداد (کیلوگرم)</th>
                </tr>
                <tr>
                    <td>سیب</td>
                    <td>12,000</td>
                    <td><input type="number" id="appleQty" min="0" value="0" onchange="calculateTotal()"></td>
                </tr>
                <tr>
                    <td>پرتقال</td>
                    <td>30,000</td>
                    <td><input type="number" id="orangeQty" min="0" value="0" onchange="calculateTotal()"></td>
                </tr>
                <tr>
                    <td>انگور</td>
                    <td>40,000</td>
                    <td><input type="number" id="grapeQty" min="0" value="0" onchange="calculateTotal()"></td>
                </tr>
                <tr>
                    <td>شلیل</td>
                    <td>65,000</td>
                    <td><input type="number" id="nectarineQty" min="0" value="0" onchange="calculateTotal()"></td>
                </tr>
            </table>
            <p id="totalPrice">جمع کل: ۰ تومان</p>
            <button onclick="showOrder()">ثبت سفارش</button>
        </div>
        <div id="orderSection" class="order-container">
            <h2>تأیید سفارش</h2>
            <p id="orderDetails"></p>
            <button onclick="confirmOrder()">تأیید نهایی سفارش</button>
            <p id="orderMessage"></p>
        </div>
    </main>
    <footer>
        <p>تمامی حقوق محفوظه &copy; ۱۴۰۴</p>
    </footer>

    <script>
        let userData = {};
        let generatedCode = null;

        function sendCode() {
            let firstName = document.getElementById("firstName").value;
            let lastName = document.getElementById("lastName").value;
            let phoneNumber = document.getElementById("phoneNumber").value;
            let welcomeMessage = document.getElementById("welcomeMessage");
            let nameForm = document.getElementById("nameForm");
            let verifySection = document.getElementById("verifySection");

            // اعتبارسنجی شماره تلفن (دقیقاً ۱۱ رقم)
            if (!/^\d{11}$/.test(phoneNumber)) {
                welcomeMessage.innerHTML = "شماره تلفن باید دقیقاً ۱۱ رقم باشد!";
                welcomeMessage.style.color = "#f44336";
                return;
            }

            if (firstName && lastName && phoneNumber) {
                userData = { firstName, lastName, phoneNumber };
                // تولید کد ۵ رقمی تصادفی
                generatedCode = Math.floor(10000 + Math.random() * 90000);
                // نمایش کد در canvas به صورت CAPTCHA
                drawCaptcha(generatedCode);
                nameForm.style.display = "none";
                verifySection.style.display = "block";
            } else {
                welcomeMessage.innerHTML = "لطفاً نام، نام خانوادگی و شماره تلفن را وارد کنید!";
                welcomeMessage.style.color = "#f44336";
            }
        }

        function drawCaptcha(code) {
            let canvas = document.getElementById("captchaCanvas");
            let ctx = canvas.getContext("2d");

            // پاک کردن canvas
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            // پس‌زمینه نویزدار
            ctx.fillStyle = "#f0f0f0";
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            for (let i = 0; i < 100; i++) {
                ctx.fillStyle = `rgba(${Math.random() * 255}, ${Math.random() * 255}, ${Math.random() * 255}, 0.3)`;
                ctx.fillRect(Math.random() * canvas.width, Math.random() * canvas.height, 2, 2);
            }

            // نوشتن کد با فونت و رنگ
            ctx.font = "bold 30px Arial";
            ctx.fillStyle = "#333";
            ctx.textAlign = "center";
            ctx.textBaseline = "middle";
            ctx.fillText(code, canvas.width / 2, canvas.height / 2);
        }

        function verifyCode() {
            let enteredCode = document.getElementById("verificationCode").value;
            let verifyMessage = document.getElementById("verifyMessage");
            let verifySection = document.getElementById("verifySection");
            let storeSection = document.getElementById("storeSection");
            let greeting = document.getElementById("greeting");

            if (enteredCode == generatedCode) {
                greeting.innerHTML = `خوش آمدید، ${userData.firstName} ${userData.lastName} عزیز! میوه‌های مورد نظر خود را انتخاب کنید.`;
                verifySection.style.display = "none";
                storeSection.style.display = "block";
            } else {
                verifyMessage.innerHTML = "کد وارد شده اشتباه است! لطفاً دوباره امتحان کنید.";
                verifyMessage.style.color = "#f44336";
            }
        }

        function calculateTotal() {
            let appleQty = parseInt(document.getElementById("appleQty").value) || 0;
            let orangeQty = parseInt(document.getElementById("orangeQty").value) || 0;
            let grapeQty = parseInt(document.getElementById("grapeQty").value) || 0;
            let nectarineQty = parseInt(document.getElementById("nectarineQty").value) || 0;

            let total = (appleQty * 12000) + (orangeQty * 30000) + (grapeQty * 40000) + (nectarineQty * 65000);
            document.getElementById("totalPrice").innerHTML = `جمع کل: ${total.toLocaleString()} تومان`;
            return { total, appleQty, orangeQty, grapeQty, nectarineQty };
        }

        function showOrder() {
            let orderData = calculateTotal();
            let storeSection = document.getElementById("storeSection");
            let orderSection = document.getElementById("orderSection");
            let orderDetails = document.getElementById("orderDetails");

            if (orderData.total > 0) {
                let details = `نام: ${userData.firstName} ${userData.lastName}<br>`;
                details += `شماره تلفن: ${userData.phoneNumber}<br><br>`;
                details += `جزئیات سفارش:<br>`;
                if (orderData.appleQty > 0) details += `سیب: ${orderData.appleQty} کیلوگرم<br>`;
                if (orderData.orangeQty > 0) details += `پرتقال: ${orderData.orangeQty} کیلوگرم<br>`;
                if (orderData.grapeQty > 0) details += `انگور: ${orderData.grapeQty} کیلوگرم<br>`;
                if (orderData.nectarineQty > 0) details += `شلیل: ${orderData.nectarineQty} کیلوگرم<br>`;
                details += `<br>جمع کل: ${orderData.total.toLocaleString()} تومان`;

                orderDetails.innerHTML = details;
                storeSection.style.display = "none";
                orderSection.style.display = "block";
            } else {
                document.getElementById("totalPrice").innerHTML = "لطفاً حداقل یک میوه انتخاب کنید!";
                document.getElementById("totalPrice").style.color = "#f44336";
            }
        }

        function confirmOrder() {
            let orderData = calculateTotal();
            let orderMessage = document.getElementById("orderMessage");
            orderMessage.innerHTML = `سفارش شما با موفقیت ثبت شد! جزئیات سفارش به شماره ${userData.phoneNumber} ارسال خواهد شد.`;
            orderMessage.style.color = "#4CAF50";
        }
    </script>
</body>
</html>
