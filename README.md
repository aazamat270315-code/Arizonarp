<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Анкета Администратора</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f4f7f6;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }
        .form-container {
            background: white;
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
            width: 100%;
            max-width: 400px;
        }
        h2 {
            text-align: center;
            color: #333;
            margin-bottom: 20px;
        }
        .form-group {
            margin-bottom: 15px;
        }
        label {
            display: block;
            margin-bottom: 5px;
            color: #666;
            font-weight: bold;
        }
        input, select, textarea {
            width: 100%;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 6px;
            box-sizing: border-box; /* Чтобы padding не раздувал ширину */
        }
        button {
            width: 100%;
            padding: 12px;
            background-color: #007bff;
            border: none;
            color: white;
            font-size: 16px;
            border-radius: 6px;
            cursor: pointer;
            transition: background 0.3s;
        }
        button:hover {
            background-color: #0056b3;
        }
    </style>
</head>
<body>

<div class="form-container">
    <h2>Подача заявки</h2>
    <form id="adminForm">
        <div class="form-group">
            <label for="experience">Какой у тебя опыт на админке?</label>
            <textarea id="experience" name="experience" rows="3" placeholder="Расскажите о своих прошлых проектах..." required></textarea>
        </div>

        <div class="form-group">
            <label for="age">Сколько тебе лет?</label>
            <input type="number" id="age" name="age" min="1" max="99" required>
        </div>

        <div class="form-group">
            <label for="role">На какую должность идете?</label>
            <select id="role" name="role" required>
                <option value="">Выберите должность...</option>
                <option value="Хелпер">Хелпер</option>
                <option value="Модератор">Модератор</option>
                <option value="Администратор">Администратор</option>
                <option value="Куратор">Куратор</option>
            </select>
        </div>

        <button type="submit">Отправить заявку</button>
    </form>
</div>

<script>
    document.getElementById('adminForm').addEventListener('submit', function(e) {
        e.preventDefault();
        alert('Спасибо! Ваша заявка отправлена (это демонстрация).');
        this.reset();
    });
</script>

</body>
</html>
