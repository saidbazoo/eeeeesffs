
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🏆 بطولة رمضان - ببجي موبايل 2026</title>
    <meta name="description" content="سجّل فريقك في بطولة رمضان الرسمية للعبة ببجي موبايل 2026">
    
    <!-- 🔐 Security Headers -->
    <meta http-equiv="X-Content-Type-Options" content="nosniff">
    <meta http-equiv="X-Frame-Options" content="DENY">
    
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700&display=swap" rel="stylesheet">
    
    <!-- EmailJS SDK -->
    <script type="text/javascript" src="https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/email.min.js"></script>
    <script type="text/javascript">
        // 🔑 تهيئة EmailJS (استبدل بمفاتيحك)
        (function() {
            emailjs.init("YOUR_PUBLIC_KEY");
        })();
    </script>
    
    <style>
        /* 🎨 Dark Theme - CSS مدمج */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Cairo', 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #0a0a0a 0%, #1a1a2e 50%, #16213e 100%);
            color: #ffffff;
            min-height: 100vh;
            padding: 20px;
            line-height: 1.6;
        }

        .container {
            max-width: 600px;
            margin: 0 auto;
            background: rgba(30, 30, 46, 0.95);
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
            border: 1px solid #333;
            animation: fadeIn 0.5s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* 🏆 Header */
        header {
            text-align: center;
            padding: 20px 0;
            border-bottom: 2px solid #e94560;
            margin-bottom: 30px;
        }

        header h1 {
            font-size: 2.2rem;
            color: #e94560;
            text-shadow: 0 0 15px rgba(233, 69, 96, 0.6);
            margin-bottom: 10px;
            animation: glow 2s ease-in-out infinite alternate;
        }

        @keyframes glow {
            from { text-shadow: 0 0 10px rgba(233, 69, 96, 0.3); }
            to { text-shadow: 0 0 20px rgba(233, 69, 96, 0.8); }
        }

        header h2 {
            font-size: 1.5rem;
            background: linear-gradient(90deg, #00d9ff, #00ff88);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .subtitle {
            color: #a0a0c0;
            font-size: 1.1rem;
            margin-top: 10px;
        }

        /* 📝 Form */
        .form-group {
            margin-bottom: 25px;
            transition: transform 0.2s ease;
        }

        .form-group:hover {
            transform: translateX(5px);
        }

        label {
            display: block;
            margin-bottom: 8px;
            font-weight: bold;
            color: #e0e0ff;
            font-size: 1.05rem;
        }

        input[type="text"],
        input[type="tel"],
        input[type="email"],
        input[type="file"] {
            width: 100%;
            padding: 14px;
            border: 2px solid #3a3a5a;
            border-radius: 10px;
            background: #1e1e2e;
            color: #fff;
            font-size: 1rem;
            font-family: inherit;
            transition: all 0.3s ease;
        }

        input:focus {
            outline: none;
            border-color: #e94560;
            box-shadow: 0 0 0 3px rgba(233, 69, 96, 0.3);
            background: #252538;
        }

        input::placeholder {
            color: #666;
        }

        small {
            display: block;
            margin-top: 5px;
            color: #888;
            font-size: 0.85rem;
        }

        /* 🚀 Submit Button */
        .submit-btn {
            width: 100%;
            padding: 16px;
            background: linear-gradient(135deg, #e94560, #c23a51);
            color: white;
            border: none;
            border-radius: 12px;
            font-size: 1.2rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 1px;
            font-family: inherit;
            position: relative;
            overflow: hidden;
        }

        .submit-btn::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
            transition: 0.5s;
        }

        .submit-btn:hover::before {
            left: 100%;
        }

        .submit-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 30px rgba(233, 69, 96, 0.5);
        }

        .submit-btn:active {
            transform: translateY(0);
        }

        .submit-btn:disabled {
            opacity: 0.6;
            cursor: not-allowed;
            transform: none;
        }

        /* 💬 Messages */
        .message {
            margin-top: 20px;
            padding: 15px;
            border-radius: 10px;
            text-align: center;
            font-weight: 600;
            display: none;
            animation: slideIn 0.3s ease;
        }

        @keyframes slideIn {
            from { opacity: 0; transform: translateY(-10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .message.success {
            background: rgba(0, 255, 136, 0.15);
            color: #00ff88;
            border: 2px solid #00ff88;
            display: block;
        }

        .message.error {
            background: rgba(233, 69, 96, 0.15);
            color: #ff6b8a;
            border: 2px solid #e94560;
            display: block;
        }

        .loading {
            display: none;
            text-align: center;
            margin: 15px 0;
            color: #00d9ff;
            font-weight: bold;
        }

        .loading-spinner {
            display: inline-block;
            width: 22px;
            height: 22px;
            border: 3px solid #00d9ff;
            border-top-color: transparent;
            border-radius: 50%;
            animation: spin 1s linear infinite;
            margin-right: 10px;
            vertical-align: middle;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        /* 🦶 Footer */
        footer {
            text-align: center;
            margin-top: 40px;
            padding-top: 20px;
            border-top: 1px solid #333;
            color: #666;
            font-size: 0.9rem;
        }

        /* 📱 Responsive */
        @media (max-width: 480px) {
            .container {
                padding: 20px;
                margin: 10px;
            }
            
            header h1 {
                font-size: 1.8rem;
            }
            
            header h2 {
                font-size: 1.2rem;
            }
            
            .submit-btn {
                font-size: 1rem;
                padding: 14px;
            }
        }

        /* 🎮 Gaming Effects */
        .emoji {
            font-size: 1.3em;
            margin-left: 5px;
            display: inline-block;
            animation: bounce 2s infinite;
        }

        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-3px); }
        }

        .required {
            color: #e94560;
        }

        /* Progress Bar */
        .progress-container {
            width: 100%;
            background: #1e1e2e;
            border-radius: 10px;
            margin: 15px 0;
            overflow: hidden;
            display: none;
        }

        .progress-bar {
            height: 8px;
            background: linear-gradient(90deg, #e94560, #00d9ff);
            width: 0%;
            transition: width 0.3s ease;
            animation: shimmer 2s infinite;
        }

        @keyframes shimmer {
            0% { opacity: 0.6; }
            50% { opacity: 1; }
            100% { opacity: 0.6; }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>🏆 بطولة رمضان</h1>
            <h2>🎮 ببجي موبايل 2026</h2>
            <p class="subtitle">سجّل فريقك الآن في البطولة الرسمية</p>
        </header>

        <form id="tournamentForm">
            
            <div class="form-group">
                <label for="username">
                    <span class="emoji">✨</span>اسم المستخدم (الكابتن) <span class="required">*</span>
                </label>
                <input type="text" 
                       id="username" 
                       name="username" 
                       required 
                       placeholder="أدخل اسمك في اللعبة" 
                       minlength="3" 
                       maxlength="50">
            </div>

            <div class="form-group">
                <label for="teamname">
                    <span class="emoji">👥</span>اسم الفريق <span class="required">*</span>
                </label>
                <input type="text" 
                       id="teamname" 
                       name="teamname" 
                       required 
                       placeholder="أدخل اسم فريقكم الرسمي" 
                       minlength="3" 
                       maxlength="50">
            </div>

            <div class="form-group">
                <label for="whatsapp">
                    <span class="emoji">📱</span>رقم الواتساب (مع مفتاح الدولة) <span class="required">*</span>
                </label>
                <input type="tel" 
                       id="whatsapp" 
                       name="whatsapp" 
                       required 
                       placeholder="مثال: +201000000000">
                <small>✓ أدخل الرقم بصيغة دولية بدون مسافات</small>
            </div>

            <div class="form-group">
                <label for="teamlogo">
                    <span class="emoji">🖼️</span>صورة شعار الفريق <span class="required">*</span>
                </label>
                <input type="file" 
                       id="teamlogo" 
                       name="teamlogo" 
                       accept="image/png,image/jpeg,image/jpg" 
                       required>
                <small>✓ صيغ مسموحة: PNG, JPG, JPEG | الحد الأقصى: 2MB</small>
            </div>

            <!-- حقل مخفي للإيميل المستقبل -->
            <input type="hidden" id="adminEmail" value="saidbazoo61@gmail.com">

            <div class="progress-container" id="progressContainer">
                <div class="progress-bar" id="progressBar"></div>
            </div>

            <button type="submit" class="submit-btn" id="submitBtn">
                🚀 تسجيل الفريق الآن
            </button>
            
            <div class="loading" id="loading">
                <span class="loading-spinner"></span>
                <span id="loadingText">جاري الإرسال...</span>
            </div>
            
            <div id="message" class="message"></div>
        </form>

        <footer>
            <p>© 2026 بطولة رمضان - ببجي موبايل | جميع الحقوق محفوظة 🔐</p>
            <p style="margin-top: 10px; font-size: 0.8rem; color: #888;">
                🎮 Good Luck Have Fun | حظاً موفقاً في البطولة 🏆
            </p>
        </footer>
    </div>

    <script>
        // 🎯 إعدادات EmailJS
        const EMAILJS_CONFIG = {
            publicKey: 'y4HzB6JTLuFUY1wc1',      // 🔑 من EmailJS
            serviceId: ' service_35jd11f',       // 🔑 من EmailJS
            templateId: 'template_z7km1mp '      // 🔑 من EmailJS
        };

        // 🛡️ دوال الأمان
        function sanitize(input) {
            const div = document.createElement('div');
            div.textContent = input;
            return div.innerHTML.trim();
        }

        function validateWhatsapp(phone) {
            return /^\+?[0-9]{10,15}$/.test(phone);
        }

        function validateFile(file) {
            const validTypes = ['image/png', 'image/jpeg', 'image/jpg'];
            const maxSize = 2 * 1024 * 1024; // 2MB
            
            if (!validTypes.includes(file.type)) {
                return { valid: false, message: 'نوع الصورة غير مدعوم' };
            }
            if (file.size > maxSize) {
                return { valid: false, message: 'حجم الصورة كبير جداً' };
            }
            return { valid: true };
        }

        // 💬 عرض الرسائل
        function showMessage(text, type) {
            const messageDiv = document.getElementById('message');
            messageDiv.textContent = text;
            messageDiv.className = `message ${type}`;
            messageDiv.style.display = 'block';
            
            if (type === 'success') {
                setTimeout(() => {
                    messageDiv.style.display = 'none';
                }, 10000);
            }
        }

        // 📊 شريط التقدم
        function updateProgress(percent) {
            const progressBar = document.getElementById('progressBar');
            const progressContainer = document.getElementById('progressContainer');
            progressContainer.style.display = 'block';
            progressBar.style.width = percent + '%';
        }

        // 🎯 معالجة الإرسال
        document.getElementById('tournamentForm').addEventListener('submit', function(e) {
            e.preventDefault();

            const submitBtn = document.getElementById('submitBtn');
            const loading = document.getElementById('loading');
            const loadingText = document.getElementById('loadingText');

            // جمع البيانات
            const username = sanitize(document.getElementById('username').value);
            const teamname = sanitize(document.getElementById('teamname').value);
            const whatsapp = sanitize(document.getElementById('whatsapp').value);
            const adminEmail = document.getElementById('adminEmail').value;
            const fileInput = document.getElementById('teamlogo');
            const file = fileInput.files[0];

            // التحقق من البيانات
            if (username.length < 3) {
                showMessage('❌ اسم المستخدم يجب أن يكون 3 أحرف على الأقل', 'error');
                return;
            }

            if (teamname.length < 3) {
                showMessage('❌ اسم الفريق يجب أن يكون 3 أحرف على الأقل', 'error');
                return;
            }

            if (!validateWhatsapp(whatsapp)) {
                showMessage('❌ رقم الواتساب غير صحيح. مثال: +201000000000', 'error');
                return;
            }

            if (!file) {
                showMessage('❌ يرجى اختيار صورة الفريق', 'error');
                return;
            }

            const fileValidation = validateFile(file);
            if (!fileValidation.valid) {
                showMessage(`❌ ${fileValidation.message}`, 'error');
                return;
            }

            // تعطيل الزر
            submitBtn.disabled = true;
            submitBtn.textContent = '⏳ جاري الإرسال...';
            loading.style.display = 'block';
            updateProgress(30);

            // تحويل الصورة إلى Base64
            const reader = new FileReader();
            reader.onload = function(event) {
                updateProgress(60);
                
                // تجهيز البيانات للإيميل
                const templateParams = {
                    to_email: adminEmail,
                    username: username,
                    teamname: teamname,
                    whatsapp: whatsapp,
                    teamlogo: event.target.result,
                    date: new Date().toLocaleString('ar-EG'),
                    message: `فريق جديد سجل في بطولة رمضان 2026`
                };

                // إرسال عبر EmailJS
                emailjs.send(EMAILJS_CONFIG.serviceId, EMAILJS_CONFIG.templateId, templateParams)
                    .then(function(response) {
                        updateProgress(100);
                        loadingText.textContent = '✅ تم الإرسال!';
                        
                        setTimeout(() => {
                            showMessage('✅ تم تسجيل فريقكم بنجاح! 🎉\nسيتم التواصل معكم على الواتساب قريباً. حظاً موفقاً في البطولة! 🏆', 'success');
                            
                            // إعادة تعيين الفورم
                            document.getElementById('tournamentForm').reset();
                            submitBtn.disabled = false;
                            submitBtn.textContent = '🚀 تسجيل الفريق الآن';
                            loading.style.display = 'none';
                            updateProgress(0);
                            document.getElementById('progressContainer').style.display = 'none';
                        }, 1000);
                        
                        console.log('✅ SUCCESS:', response.status, response.text);
                    }, function(error) {
                        loading.style.display = 'none';
                        submitBtn.disabled = false;
                        submitBtn.textContent = '🚀 تسجيل الفريق الآن';
                        updateProgress(0);
                        document.getElementById('progressContainer').style.display = 'none';
                        
                        showMessage('❌ حدث خطأ أثناء الإرسال. يرجى المحاولة لاحقاً.\nخطأ: ' + (error.text || 'غير معروف'), 'error');
                        console.error('❌ FAILED:', error);
                    });
            };

            reader.onerror = function() {
                loading.style.display = 'none';
                submitBtn.disabled = false;
                submitBtn.textContent = '🚀 تسجيل الفريق الآن';
                showMessage('❌ خطأ في قراءة الصورة', 'error');
            };

            reader.readAsDataURL(file);
        });

        // 🎮 تأثيرات إضافية
        document.querySelectorAll('input').forEach(input => {
            input.addEventListener('focus', function() {
                this.parentElement.style.transform = 'scale(1.02)';
            });
            
            input.addEventListener('blur', function() {
                this.parentElement.style.transform = 'scale(1)';
            });
        });

        // عرض اسم الملف المختار
        document.getElementById('teamlogo').addEventListener('change', function() {
            const fileName = this.files[0]?.name;
            if (fileName) {
                const label = this.parentElement.querySelector('label');
                if (label) {
                    label.innerHTML = `<span class="emoji">✅</span>صورة الفريق: ${fileName} <span class="required">*</span>`;
                }
            }
        });
    </script>
</body>
</html>
