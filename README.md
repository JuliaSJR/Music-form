<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🎵 Музыка на корпоратив 2025</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', -apple-system, system-ui, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #1a1a2e, #16213e, #0f3460);
            min-height: 100vh;
            padding: 15px;
            display: flex;
            justify-content: center;
            align-items: center;
            position: relative;
            overflow-x: hidden;
        }
        
        /* Анимированные элементы */
        .music-note {
            position: absolute;
            font-size: 24px;
            opacity: 0.3;
            user-select: none;
            pointer-events: none;
            animation: float 6s linear infinite;
        }
        
        @keyframes float {
            0% {
                transform: translateY(100vh) rotate(0deg);
                opacity: 0;
            }
            10% {
                opacity: 0.5;
            }
            90% {
                opacity: 0.5;
            }
            100% {
                transform: translateY(-100px) rotate(360deg);
                opacity: 0;
            }
        }
        
        .container {
            width: 100%;
            max-width: 500px;
            background: rgba(255, 255, 255, 0.98);
            border-radius: 25px;
            overflow: hidden;
            box-shadow: 
                0 25px 60px rgba(231, 76, 60, 0.3),
                0 0 0 1px rgba(255, 255, 255, 0.1);
            animation: appear 0.8s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            position: relative;
            z-index: 10;
        }
        
        @keyframes appear {
            from {
                opacity: 0;
                transform: translateY(30px) scale(0.9);
            }
            to {
                opacity: 1;
                transform: translateY(0) scale(1);
            }
        }
        
        .header {
            background: linear-gradient(45deg, #e74c3c, #c0392b);
            color: white;
            padding: 35px 25px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }
        
        .header::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: 
                radial-gradient(circle at 20% 80%, rgba(255, 255, 255, 0.1) 0%, transparent 50%),
                radial-gradient(circle at 80% 20%, rgba(255, 255, 255, 0.1) 0%, transparent 50%);
        }
        
        .header h1 {
            font-size: 32px;
            margin-bottom: 10px;
            position: relative;
            z-index: 2;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
            letter-spacing: 0.5px;
        }
        
        .header .subtitle {
            font-size: 18px;
            opacity: 0.95;
            position: relative;
            z-index: 2;
            font-weight: 300;
            letter-spacing: 1px;
        }
        
        .header .party-emoji {
            font-size: 28px;
            margin-top: 15px;
            display: block;
            position: relative;
            z-index: 2;
            animation: pulse 2s infinite;
        }
        
        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }
        
        .content {
            padding: 30px;
        }
        
        .info-box {
            background: linear-gradient(135deg, #f8f9fa, #e9ecef);
            border-radius: 20px;
            padding: 25px;
            margin-bottom: 30px;
            border-left: 5px solid #e74c3c;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
        }
        
        .info-box h3 {
            color: #2c3e50;
            margin-bottom: 15px;
            font-size: 20px;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .info-box p {
            color: #34495e;
            line-height: 1.6;
            margin-bottom: 15px;
            font-size: 16px;
        }
        
        .info-box ul {
            color: #34495e;
            padding-left: 20px;
            line-height: 1.8;
        }
        
        .info-box li {
            margin-bottom: 8px;
            position: relative;
        }
        
        .info-box li:before {
            content: '🎵';
            position: absolute;
            left: -25px;
        }
        
        .deadline {
            background: #fff3cd;
            border: 2px dashed #ffc107;
            border-radius: 15px;
            padding: 20px;
            text-align: center;
            margin-bottom: 25px;
            animation: blink 2s infinite;
        }
        
        @keyframes blink {
            0%, 100% { border-color: #ffc107; }
            50% { border-color: #e74c3c; }
        }
        
        .deadline strong {
            color: #e74c3c;
            font-size: 18px;
        }
        
        .form-container {
            background: white;
            border-radius: 20px;
            padding: 5px;
            border: 2px solid #e9ecef;
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.08);
        }
        
        iframe {
            width: 100%;
            height: 650px;
            border: none;
            border-radius: 15px;
            display: block;
        }
        
        .loading {
            text-align: center;
            padding: 20px;
            color: #6c757d;
            font-style: italic;
            background: #f8f9fa;
            border-radius: 15px;
            margin: 10px 0;
        }
        
        .contact-info {
            text-align: center;
            padding: 25px;
            background: linear-gradient(135deg, #2c3e50, #34495e);
            color: white;
            border-radius: 0 0 23px 23px;
            margin-top: 30px;
        }
        
        .contact-info p {
            margin-bottom: 10px;
            font-size: 15px;
            opacity: 0.9;
        }
        
        .contact-info strong {
            color: #e74c3c;
            font-weight: 600;
        }
        
        .telegram-btn {
            display: inline-block;
            background: #0088cc;
            color: white;
            padding: 12px 25px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            margin-top: 15px;
            transition: all 0.3s;
            box-shadow: 0 5px 15px rgba(0, 136, 204, 0.3);
        }
        
        .telegram-btn:hover {
            background: #0077b5;
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(0, 136, 204, 0.4);
        }
        
        .logo {
            font-size: 24px;
            font-weight: bold;
            color: #e74c3c;
            text-align: center;
            margin-bottom: 15px;
            letter-spacing: 2px;
            text-transform: uppercase;
            background: linear-gradient(45deg, #e74c3c, #f39c12);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        
        /* Адаптация для Telegram WebApp */
        @media (max-height: 700px) {
            iframe {
                height: 500px;
            }
            .header {
                padding: 25px 20px;
            }
            .content {
                padding: 20px;
            }
        }
        
        /* Мобильная адаптация */
        @media (max-width: 480px) {
            .header h1 {
                font-size: 26px;
            }
            .header .subtitle {
                font-size: 16px;
            }
            .info-box {
                padding: 20px;
            }
        }
    </style>
</head>
<body>
    <!-- Плавающие музыкальные ноты -->
    <div id="musicNotes"></div>
    
    <div class="container">
        <div class="header">
            <h1>🎵 МУЗЫКА НА КОРПОРАТИВ</h1>
            <div class="subtitle">24 декабря • 17:00 • 4 аудитория</div>
            <div class="party-emoji">🎄✨🎶🎁🍰</div>
        </div>
        
        <div class="content">
            <div class="logo">Плейлист 2025</div>
            
            <div class="info-box">
                <h3>🎯 Что нужно сделать?</h3>
                <p>Предложите 3 трека, которые <strong>обязательно</strong> должны звучать на нашем празднике!</p>
                
                <h3>📝 Как заполнять:</h3>
                <ul>
                    <li>Формат: "Исполнитель - Название песни"</li>
                    <li>Можно указать жанр в скобках</li>
                    <li>Пишите разборчиво и точно</li>
                </ul>
                
                <h3>🎭 Какая музыка нужна?</h3>
                <ul>
                    <li>Танцевальные хиты</li>
                    <li>Ретро для ностальгии</li>
                    <li>Фоновая музыка для общения</li>
                    <li>Новогодние песни</li>
                </ul>
            </div>
            
            <div class="deadline">
                ⏰ <strong>Дедлайн:</strong> до 22 декабря включительно!
            </div>
            
            <div class="form-container">
                <div class="loading">⏳ Загрузка формы... Пожалуйста, подождите</div>
                <iframe 
                    src="https://forms.yandex.ru/u/694293e11f1eb5002014d35b/" 
                    frameborder="0" 
                    allowfullscreen
                    onload="document.querySelector('.loading').style.display='none';">
                </iframe>
            </div>
        </div>
        
        <div class="contact-info">
            <p>По всем вопросам обращайтесь:</p>
            <p><strong>🎶 Музыка:</strong> Юлия Соколова</p>
            <p><strong>📸 Фото:</strong> Кира Хилай</p>
            <p><strong>🍰 Угощения:</strong> Организатор праздника</p>
            <a href="https://t.me/" class="telegram-btn" target="_blank">Написать в Telegram</a>
        </div>
    </div>

    <script>
        // Создаем плавающие музыкальные ноты
        const notes = ['♪', '♫', '♬', '🎵', '🎶', '🎼', '🎤', '🎧'];
        const colors = ['#e74c3c', '#3498db', '#2ecc71', '#f39c12', '#9b59b6', '#1abc9c'];
        
        function createMusicNote() {
            const note = document.createElement('div');
            note.className = 'music-note';
            note.textContent = notes[Math.floor(Math.random() * notes.length)];
            note.style.left = Math.random() * 100 + 'vw';
            note.style.color = colors[Math.floor(Math.random() * colors.length)];
            note.style.fontSize = (Math.random() * 20 + 15) + 'px';
            note.style.animationDuration = (Math.random() * 5 + 8) + 's';
            note.style.animationDelay = Math.random() * 2 + 's';
            
            document.getElementById('musicNotes').appendChild(note);
            
            // Удаляем ноту после анимации
            setTimeout(() => {
                if (note.parentNode) {
                    note.parentNode.removeChild(note);
                }
            }, 10000);
        }
        
        // Создаем ноты каждые 500ms
        setInterval(createMusicNote, 500);
        
        // Создаем начальные ноты
        for (let i = 0; i < 15; i++) {
            setTimeout(createMusicNote, i * 200);
        }
        
        // Интеграция с Telegram WebApp
        if (window.Telegram && Telegram.WebApp) {
            document.addEventListener('DOMContentLoaded', function() {
                // Расширяем на весь экран
                Telegram.WebApp.expand();
                
                // Настраиваем цвета под новогоднюю тему
                Telegram.WebApp.setHeaderColor('#e74c3c');
                Telegram.WebApp.setBackgroundColor('#1a1a2e');
                
                // Меню бота
                Telegram.WebApp.MainButton.setText('🎵 Форма заполнена!');
                Telegram.WebApp.MainButton.hide();
                
                // Отслеживаем отправку формы
                window.addEventListener('message', function(event) {
                    if (event.data && event.data.type === 'form_submitted') {
                        Telegram.WebApp.MainButton.show();
                        Telegram.WebApp.MainButton.onClick(function() {
                            Telegram.WebApp.close();
                        });
                    }
                });
                
                // Отправляем данные в бота при успешной отправке
                function checkFormSubmission() {
                    try {
                        const iframe = document.querySelector('iframe');
                        if (iframe && iframe.contentWindow) {
                            // Пытаемся определить, отправлена ли форма
                            // Это зависит от структуры Яндекс Формы
                            setTimeout(() => {
                                const thankYouMsg = iframe.contentDocument?.body?.innerText;
                                if (thankYouMsg && thankYouMsg.includes('спасибо') || 
                                    thankYouMsg.includes('Спасибо') ||
                                    thankYouMsg.includes('отправлено')) {
                                    
                                    // Отправляем данные в Telegram бота
                                    if (Telegram.WebApp.sendData) {
                                        Telegram.WebApp.sendData(JSON.stringify({
                                            type: 'music_form_submitted',
                                            timestamp: new Date().toISOString()
                                        }));
                                    }
                                    
                                    // Показываем кнопку закрытия
                                    Telegram.WebApp.MainButton.show();
                                }
                            }, 1000);
                        }
                    } catch (e) {
                        // Игнорируем ошибки кросс-доменной политики
                    }
                }
                
                // Проверяем каждые 2 секунды
                setInterval(checkFormSubmission, 2000);
            });
        }
        
        // Анимация загрузки формы
        const iframe = document.querySelector('iframe');
        if (iframe) {
            iframe.onload = function() {
                const loadingElement = document.querySelector('.loading');
                if (loadingElement) {
                    loadingElement.innerHTML = '✅ Форма готова! Заполняйте 👇';
                    loadingElement.style.color = '#2ecc71';
                    loadingElement.style.fontWeight = 'bold';
                    
                    // Через 3 секунды скрываем сообщение
                    setTimeout(() => {
                        loadingElement.style.opacity = '0';
                        loadingElement.style.transition = 'opacity 0.5s';
                        setTimeout(() => {
                            loadingElement.style.display = 'none';
                        }, 500);
                    }, 3000);
                }
            };
        }
    </script>
</body>
</html>
