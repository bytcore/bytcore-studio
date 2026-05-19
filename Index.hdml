<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BYTCORE | الاشتراكات والحسابات الرقمية</title>
    <style>
        /* إعدادات عامة وتصفير الأبعاد ليعمل على كل الشاشات */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: sans-serif;
        }

        :root {
            --neon-cyan: #06b6d4;
            --tech-purple: #7c3aed;
            --dark-bg: #0b0f19;
            --card-bg: #1e293b;
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
        }

        body {
            background-color: var(--dark-bg);
            color: var(--text-main);
            overflow-x: hidden;
            padding-bottom: 40px;
        }

        /* شريط التنقل العلوي Navbar */
        header {
            background-color: #1e293b;
            padding: 20px 8%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 2px solid var(--neon-cyan);
        }

        .logo {
            font-size: 26px;
            font-weight: bold;
            letter-spacing: 1px;
            color: var(--neon-cyan);
        }

        nav a {
            color: var(--text-muted);
            text-decoration: none;
            margin-right: 20px;
            font-weight: bold;
        }

        /* واجهة الموقع الرئيسية */
        .hero {
            text-align: center;
            padding: 90px 20px;
            background: linear-gradient(135deg, #0f172a 0%, #1e293b 50%, #0b0f19 100%);
            border-bottom: 1px solid rgba(124, 58, 237, 0.3);
        }

        .hero h1 {
            font-size: 36px;
            margin-bottom: 20px;
        }

        .hero h1 span {
            color: var(--neon-cyan);
        }

        .hero p {
            color: var(--text-muted);
            font-size: 18px;
            max-width: 600px;
            margin: 0 auto 30px auto;
            line-height: 1.6;
        }

        /* أزرار تفاعلية */
        .btn {
            background: linear-gradient(45deg, #1d4ed8, var(--tech-purple));
            color: white;
            padding: 12px 30px;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            text-decoration: none;
            display: inline-block;
            box-shadow: 0 4px 15px rgba(124, 58, 237, 0.3);
            transition: 0.3s;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 0 15px var(--neon-cyan);
        }

        /* قسم الخدمات الرقمية */
        .services {
            padding: 60px 8%;
            text-align: center;
        }

        .services h2 {
            font-size: 30px;
            margin-bottom: 40px;
        }

        .grid {
            display: flex;
            flex-wrap: wrap;
            gap: 25px;
            justify-content: center;
        }

        /* كروت الاشتراكات والحسابات */
        .card {
            background-color: var(--card-bg);
            border: 1px solid rgba(255, 255, 255, 0.05);
            border-radius: 12px;
            padding: 30px 20px;
            width: 300px;
            text-align: right;
            position: relative;
        }

        .card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 4px;
            background: linear-gradient(90deg, var(--neon-cyan), var(--tech-purple));
        }

        .card h3 {
            font-size: 20px;
            margin-bottom: 15px;
            color: var(--text-main);
        }

        .card p {
            color: var(--text-muted);
            font-size: 14px;
            line-height: 1.5;
            margin-bottom: 20px;
        }

        .card .price-tag {
            display: block;
            font-size: 16px;
            font-weight: bold;
            color: #10b981;
            margin-bottom: 15px;
        }

        /* تذييل الموقع */
        footer {
            background-color: #090d16;
            padding: 30px 8%;
            text-align: center;
            margin-top: 40px;
            border-top: 1px solid rgba(255, 255, 255, 0.05);
            color: var(--text-muted);
            font-size: 14px;
        }

        .payments {
            margin-bottom: 15px;
            font-size: 15px;
            color: var(--text-main);
        }

        .payments span {
            color: var(--neon-cyan);
        }
    </style>
</head>
<body>

    <header>
        <div class="logo">BYTCORE</div>
        <nav>
            <a href="#">الرئيسية</a>
            <a href="#">الاشتراكات</a>
        </nav>
    </header>

    <section class="hero">
        <h1>متجر <span>BYTCORE</span> للاشتراكات الرقمية</h1>
        <p>بوابتك للحصول على الحسابات الرسمية، اشتراكات البث، وبطاقات الألعاب بأعلى ضمان وأسرع تسليم في العراق.</p>
        <a href="#products" class="btn">تصفح الاشتراكات المتوفرة</a>
    </section>

    <section class="services" id="products">
        <h2>الاشتراكات والحسابات المتوفرة</h2>
        <div class="grid">
            
            <div class="card">
                <h3>اشتراكات الترفيه والبث</h3>
                <p>حسابات رسمية ومضمونة لمنصات Netflix، شاهد VIP، وSpotify بأسعار تنافسية وبضمان كامل المدة.</p>
                <span class="price-tag">تسليم فوري ومضمون</span>
                <button class="btn" onclick="orderService('اشتراكات الترفيه والبث')">اطلب الآن</button>
            </div>

            <div class="card">
                <h3>حسابات البرامج والتطبيقات</h3>
                <p>تفعيل حسابات وبرامج التصميم والذكاء الاصطناعي مثل Canva Pro، وتفعيلات Windows الأصلية، وحسابات ChatGPT.</p>
                <span class="price-tag">تفعيل رسمي وآمن</span>
                <button class="btn" onclick="orderService('حسابات البرامج والتطبيقات')">اطلب الآن</button>
            </div>

            <div class="card">
                <h3>بطاقات شحن الألعاب</h3>
                <p>أكواد وبطاقات رقمية لشحن شدات ببجي، بطاقات بلايستيشن (ستور)، بطاقات آيتونز وجوجل بلاي.</p>
                <span class="price-tag">أكواد أصلية 100%</span>
                <button class="btn" onclick="orderService('بطاقات شحن الألعاب')">اطلب الآن</button>
            </div>

        </div>
    </section>

    <footer>
        <div class="payments">
            طرق الدفع المحلية السهلة: <span>زين كاش | آسيا حوالة | ماستر كارد</span>
        </div>
        <p>&copy; 2026 BYTCORE. جميع الحقوق محفوظة.</p>
    </footer>

    <script>
        function orderService(serviceName) {
            // رقم الهاتف الفعلي الخاص بك مع رمز العراق الدولي المباشر
            const whatsappNumber = "9647814469433"; 
            
            // صياغة نص الرسالة المشفرة التي ستصلك على هاتفك
            const message = encodeURIComponent(`مرحباً متجر BYTCORE، أود طلب وشراء: [ ${serviceName} ] وطريقة الدفع المفضلة لدي هي زين كاش.`);
            
            // تنبيه العميل وتحويله تلقائياً
            alert(`شكراً لاختيارك BYTCORE. سيتم فتح الواتساب الآن مباشرة لإرسال طلبك للرقم الخاص بنا.`);
            
            // الأمر البرمجي لفتح الرابط أونلاين
            window.open(`https://wa.me/${whatsappNumber}?text=${message}`, '_blank');
        }
    </script>

</body>
</html>
