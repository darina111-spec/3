<!DOCTYPE HTML>
<html>
<head>
    <meta charset="utf-8">
    <title>Урок 4. Списки</title>
    <link rel="stylesheet" href="less4.css">
</head>
<body>

    <p>Первый список.</p>

    <ol>
        <li>Пункт</li>
        <li>Еще один пункт</li>
        <li>Предпоследний пункт</li>
        <li>Вложенный список
            <ul>
                <li>Пункт</li>
                <li>Еще один пункт</li>
                <li>Последний пункт</li>
            </ul>
        </li>
    </ol>

    <hr>

    <div id="ls">
        <ul id="list1">
            <li>Первый пункт первого списка</li>
            <li>Второй пункт первого списка</li>
            <li>Третий пункт первого списка</li>
        </ul>

        <ul id="list2">
            <li>Первый пункт второго списка</li>
            <li>Второй пункт второго списка</li>
            <li>Третий пункт второго списка</li>
        </ul>
    </div>

</body>
</html> 

/* Нумерованный список римскими цифрами */
ol {
    list-style-type: upper-roman;
}

/* Вложенный список с картинкой вместо маркера */
ul li ul {
    list-style-image: url(one.png);
    padding-left: 10px;
}

/* Блок со списками */
#ls {
    width: 250px;
    background-color: #ffffcc;
    padding: 10px;
}

/* Маркеры внутри текста */
#list1 {
    list-style-position: inside;
}

/* Маркеры снаружи */
#list2 {
    list-style-position: outside;
}
