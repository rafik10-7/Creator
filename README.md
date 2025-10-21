<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>متجري الخاص للأحذية</title> <link rel="stylesheet" href="style.css">
</head>
<body>

    <header class="main-header">
        <h1>متجر الأحذية الرياضية</h1> <nav>
            <a href="#accueil">الرئيسية</a>
            <a href="#produits">الأحذية</a> <a href="#contact">تواصل معنا</a>
        </nav>
    </header>

    <main>
        <section id="produits" class="product-section">
            <h2>اختر حذاءك الرياضي المفضل</h2> <div class="product-grid">

                <div class="product-card">
                    <img src="sneaker_nike.jpg" alt="حذاء نايكي"> 
                    <h3>حذاء نايكي "إير ماكس"</h3> <p class="price">9500 د.ج</p>
                    <button>أضف للسلة</button>
                </div>

                <div class="product-card">
                    <img src="sneaker_adidas.jpg" alt="حذاء أديداس">
                    <h3>حذاء أديداس "الترا بوست"</h3> <p class="price">8800 د.ج</p>
                    <button>أضف للسلة</button>
                </div>

                <div class="product-card">
                    <img src="sneaker_puma.jpg" alt=nikeا">
                 <h3>حذاء بوما "ريد بل"</h3> <p class="price">7500 د.ج</p>
                    <button>أضف للسلة</button>
                </div>

            </div>
        </section>

        <section id="contact" class="order-form-section">
            <h2>نموذج الطلب السريع</h2>
            <form>
                <label for="full_name">الاسم الكامل:</label>
                <input type="text" id="full_name" name="full_name" required>
                
                <label for="phone">رقم الهاتف:</label>
                <input type="tel" id="phone" name="phone" required>
                
                <label for="address">العنوان:</label>
                <input type="text" id="address" name="address" required>

                <label for="size">المقاس:</label>
                <select id="size" name="size" required>
                    <option value="" disabled selected>اختر مقاساً</option>
                    <option value="38">38</option>
                    <option value="39">39</option>
                    <option value="40">40</option>
                    <option value="41">41</option>
                    <option value="42">42</option>
                    <option value="43">43</option>
                    <option value="44">44</option>
                    <option value="45">45</option>
                </select>

                <button type="submit" class="whatsapp-btn">اطلب عبر واتساب</button>
            </form>
        </section>
    </main>

    <footer>
        <p>&copy; 2025 متجر الأحذية الرياضية. جميع الحقوق محفوظة.</p> </footer>

</body>
</html>
