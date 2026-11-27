# testRigor + GitHub Actions: смоук-тесты SauceDemo

Набор автоматизированных смоук-тестов для учебного интернет-магазина [saucedemo.com](https://www.saucedemo.com), созданный в testRigor с помощью AI-генерации, вручную проверенный и доработанный. Тесты запускаются из CI через GitHub Actions с использованием testRigor API

## Тестируемое приложение

- **URL:** https://www.saucedemo.com
- **Тип:** Web, Desktop Chrome
- **Тестовый пользователь:** `standard_user` / `secret_sauce` (официальные тестовые данные с главной страницы)

## Тест-кейсы

| # | Тест-кейс | Что проверяет |
|---|---|---|
| 1 | Successful login | Вход с валидными данными, открыт каталог товаров |
| 2 | Login with invalid password | Сообщение об ошибке при неверном пароле, пользователь остается на странице логина |
| 3 | Add product to cart | Товар добавляется в корзину и отображается в ней |
| 4 | Checkout to confirmation | Полный путь покупки до экрана подтверждения заказа |
| 5 | Sort products by price | Сортировка каталога по цене от меньшей к большей |

### Итоговые шаги

**1. Successful login**
```
login
check that page contains "Products"
check that page contains "Sauce Labs Backpack"
check that url contains "inventory"
```

**2. Login with invalid password**
```
enter "standard_user" into "Username"
enter "wrong_password" into "Password"
click "Login"
check that page contains "Username and password do not match any user in this service"
check that page does not contain "Products"
```

**3. Add product to cart**
```
login
click "Add to cart" below "Sauce Labs Backpack"
check that "Remove" below "Sauce Labs Backpack" is visible
click exactly "1"
check that page contains "Your Cart"
check that page contains "Sauce Labs Backpack"
```

**4. Checkout to confirmation**
```
login
click "Add to cart" below "Sauce Labs Backpack"
click exactly "1"
click "Checkout"
enter "Tanya" into "First Name"
enter "Test" into "Last Name"
enter "12345" into "Zip/Postal Code"
click "Continue"
check that page contains "Sauce Labs Backpack"
click "Finish"
check that page contains "Thank you for your order!"
check that url contains "checkout-complete"
```

**5. Sort products by price**
```
login
select "Price (low to high)" from "Name (A to Z)"
check that "Sauce Labs Onesie" above "Sauce Labs Backpack" is visible
check that page contains "$7.99"
check that page contains "$49.99"
```

## Анализ AI-генерации и внесенные правки

Тесты генерировались в testRigor из описаний на естественном языке. После первого прогона все сценарии были проверены вручную, и почти каждый потребовал доработки

### Ложно-зеленые тесты после AI-починки

Самая важная находка. Для тестов "Add product to cart", "Checkout to confirmation" и "Sort products by price" AI testRigor при автоматическом исправлении синтаксиса свел все шаги к одной строке `Login.`. Тесты стали зелеными, но фактически проверяли только вход: ни корзины, ни оформления заказа, ни сортировки. Все три теста переписаны вручную с явными действиями и проверками

### Слабые проверки

- **Successful login:** исходный шаг "Login with valid credentials and verify that the Products page is displayed" не давал явной проверки. Добавлены три конкретные проверки: заголовок страницы, наличие товара, URL каталога
- **Login with invalid password:** AI не смог разобрать описание и не нашел поле ввода. Шаги переписаны вручную, добавлена проверка точного текста ошибки и того, что пользователь не попал в каталог

### Поиск элементов

- Технические атрибуты (`add-to-cart-sauce-labs-backpack`, `shopping-cart-link`, `product-sort-container`) testRigor не находит, он ориентируется на то, что видит пользователь. Переход на видимые тексты и относительное расположение
- На странице 6 одинаковых кнопок "Add to cart", поэтому клик привязан к товару: `click "Add to cart" below "Sauce Labs Backpack"`
- У иконки корзины нет текста. Прямой переход на `cart.html` давал 404, поэтому корзина открывается кликом по счетчику товаров `click exactly "1"`, как это сделал бы пользователь
- У выпадающего списка сортировки нет подписи, обращение к нему идет по текущему значению "Name (A to Z)"

### Проверка сортировки

testRigor считает элемент "выше", только если он в той же колонке сетки. Исходная проверка Onesie ($7.99) над Fleece Jacket ($49.99) падала, так как товары в разных колонках. Выбрана пара из одной колонки: Onesie (самый дешевый) над Backpack. При сортировке по умолчанию (A-Z) Backpack стоит первым, поэтому проверка реально подтверждает, что сортировка сработала

### Вывод

AI-генерация хорошо ускоряет старт, но результат нельзя принимать без ревью: зеленый статус не гарантирует, что тест проверяет заявленный сценарий. Особенно стоит перепроверять тесты с меткой `fixed-by-ai`

## CI/CD: GitHub Actions

Workflow: [.github/workflows/testrigor.yml](.github/workflows/testrigor.yml)

### Когда запускается

- при push в ветку `main`
- вручную: **Actions - testRigor E2E - Run workflow**

### Как работает

1. **Start testRigor run** - запрос `POST /api/v1/apps/{suite}/retest` запускает весь test suite в testRigor
2. **Wait for testRigor results** - каждые 10 секунд запрос `GET
