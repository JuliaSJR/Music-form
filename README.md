# Music-form
<!-- 1. Создайте файл index.html -->
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🎄 Новогодняя форма</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', -apple-system, system-ui, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #1a2980, #26d0ce);
            min-height: 100vh;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
        }
        
        .container {
            width: 100%;
            max-width: 500px;
            background: white;
            border-radius: 25px;
            overflow: hidden;
            box-shadow: 0 20px 50px rgba(0,0,0,0.3);
            animation: fadeIn 0.5s ease;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .header {
            background: linear-gradient(45deg, #d31027, #ea384d);
            color: white;
            padding: 30px 20px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }
        
        .header::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: url("data:image/svg+xml,%3Csvg width='100' height='100' viewBox='0 0 100 100' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M11 18c3.866 0 7-3.134 7-7s-3.134-7-7-7-7 3.134-7 7 3.134 7 7 7zm48 25c3.866 0 7-3.134 7-7s-3.134-7-7-7-7 3.134-7 7 3.134 7 7 7zm-43-7c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zm63 31c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zM34 90c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zm56-76c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343 3 3 3zM12 86c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm28-65c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm23-11c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zm-6 60c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm29 22c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zM32 63c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zm57-13c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24 5 5 5zm-9-21c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2zM60 91c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2zM35 41c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2zM12 60c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895 2 2 2z' fill='%23ffffff' fill-opacity='0.1' fill-rule='evenodd'/%3E%3C/svg%3E");
            opacity: 0.3;
            animation: snowMove 20s linear infinite;
        }
        
        @keyframes snowMove {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        
        .header h1 {
            font-size: 28px;
            margin-bottom: 10px;
            position: relative;
            z-index: 1;
        }
        
        .header p {
            font-size: 16px;
            opacity: 0.9;
            position: relative;
            z-index: 1;
        }
        
        .form-container {
            padding: 30px;
        }
        
        .form-container h3 {
            color: #333;
            margin-bottom: 20px;
            font-size: 20px;
            text-align: center;
        }
        
        iframe {
            width: 100%;
            height: 600px;
            border: 2px solid #e0e0e0;
            border-radius: 15px;
        }
        
        .footer {
            text-align: center;
            padding: 20px;
            color: #666;
            font-size: 14px;
            border-top: 1px solid #eee;
        }
        
        .decorations {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-top: 15px;
            font-size: 24px;
        }
        
        /* Телеграм WebApp адаптация */
        @media (max-height: 700px) {
            iframe {
                height: 450px;
            }
            .header {
                padding: 20px 15px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🎄 Новогодний корпоратив 2025</h1>
            <p>Кафедра - 24 декабря</p>
            <div class="decorations">
                <span>🎅</span>
                <span>🎁</span>
                <span>✨</span>
                <span>🎶</span>
                <span>🍰</span>
            </div>
        </div>
        
        <div class="form-container">
            <h3>📝 Заполните форму подготовки</h3>
            <!-- ВСТАВЬТЕ ВАШУ ССЫЛКУ НА ЯНДЕКС ФОРМУ -->
            <iframe 
                src="https://forms.yandex.ru/u/ВАША_ССЫЛКА_НА_ФОРМУ/" 
                frameborder="0" 
                allowfullscreen>
            </iframe>
            
            <p style="text-align: center; margin-top: 15px; color: #666; font-size: 14px;">
                Форма загружена. Пожалуйста, подождите...
            </p>
        </div>
        
        <div class="footer">
            <p>С ❤️ для коллег | Сроки: до 22 декабря</p>
            <p>Техподдержка: @ваш_логин_в_тг</p>
        </div>
    </div>

    <script>
        // Проверка, что открыто в Telegram WebApp
        if (window.Telegram && Telegram.WebApp) {
            // Расширяем на весь экран
            Telegram.WebApp.expand();
            
            // Меняем цвет шапки Telegram
            Telegram.WebApp.setHeaderColor('#d31027');
            Telegram.WebApp.setBackgroundColor('#f8f9fa');
            
            // Отслеживаем отправку формы
            window.addEventListener('message', function(event) {
                if (event.data && event.data.type === 'form_submitted') {
                    // Закрываем WebApp после отправки
                    setTimeout(() => {
                        Telegram.WebApp.close();
                    }, 2000);
                }
            });
        }
        
        // Анимация загрузки
        window.onload = function() {
            const iframe = document.querySelector('iframe');
            iframe.onload = function() {
                document.querySelector('.form-container p').textContent = 'Форма готова к заполнению!';
            };
        };
    </script>
</body>
</html>
