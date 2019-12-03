# Передача Client ID в Google Analytics в качестве пользовательского параметра

## Создание пользовательских параметров в GA

Заходим в раздел “Администратор” в GA


Создаем специальный параметр в GA

После того, как пользовательский параметр создан, необходимо запомнить его индекс, отображаемый в списке


## Настройка Google Tag Manager

В первую очередь нам необходимо создать переменную «Session ID» типа «Собственный код JavaScript», которая должна содержать следующий код:

`function () {`
`function writeCookie(name, value, minutes) {`
    `var date, expires;`
    `if (minutes) {`
        `date = new Date();`
        `date.setTime(date.getTime() + (minutes * 60 * 1000));`
        `expires = "; expires=" + date.toGMTString();`
    `} else {`
        `expires = "";`
    `}`
    `document.cookie = name + "=" + value + expires + "; path=/";`
`}`

`function readCookie(name, minutes) {`
    `var i, c, ca, nameEQ = name + "=";`
    `ca = document.cookie.split(';');`
    `for (i = 0; i < ca.length; i++) {`
        `c = ca[i];`
        `while (c.charAt(0) == ' ') {`
            `c = c.substring(1, c.length);`
        `}`
        `if (c.indexOf(nameEQ) == 0) {`
            `var value = c.substring(nameEQ.length, c.length);`
            `writeCookie(name, value, minutes);`
            `return value;`
        `}`
    `}`
    `return '';`
`}`

`var sId = readCookie('sessionId', 30);`

`if (sId) {`
    `return sId;`
`} else {`
    `sId = Date.now() + Math.floor((Math.random() * 10000000) + 1).toString();`
    `writeCookie('sessionId', sId, 30);`
    `return sId;`
`}`
`}`


 В результате должно получиться следующее:


После того как переменные были созданы нам необходимо настроить их передачу в Google Analytics. Для это нужно внести изменения в тег просмотра страницы.


В секции «Специальные параметры» добавляем новый параметр с индексом параметра «sid», который был создан ранее, и значением {{Session ID}}.

Далее сохраняем наши изменения и публикуем контейнер.

