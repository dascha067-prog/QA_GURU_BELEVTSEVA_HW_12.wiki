# Что это такое?
Jenkins — система для обеспечения процесса непрерывной интеграции (CI) программного обеспечения. Jenkins написан на Java и у инструмента открытый исходный код.
Репозиторий [[ссылка]](https://github.com/jenkins-infra/jenkins.io)
Сайт [[ссылка]](https://www.jenkins.io/)
## Как обычно происходит процесс запуска тестов
Локально
<img width="914" height="404" alt="image" src="https://github.com/user-attachments/assets/b2750d5c-47f0-48e2-a1da-46b0e4ac24bc" />
Удаленно
<img width="953" height="466" alt="image" src="https://github.com/user-attachments/assets/03e8f443-59fd-414a-bb82-ddff01fdec56" />

# Создаём задачу/джобу в Jenkins
Для создания новой задачи необходимо на главной странице(Dashboard) Jenkins кликнуть на кнопку New Item.
<img width="926" height="458" alt="image" src="https://github.com/user-attachments/assets/338d9018-ee4b-44da-accf-9c483cc3ae09" />
Далее указать её название и выбрать тип Freestyle project. Нажимаем OK.
<img width="1024" height="445" alt="image" src="https://github.com/user-attachments/assets/2c5c9e5b-3596-4698-b16d-bf223a749131" />
Далее переходим во вкладку Configure.
<img width="919" height="446" alt="image" src="https://github.com/user-attachments/assets/b8f679b6-056d-4cc8-a32f-ab76c805f762" />
### ## Настраиваем задачу
Так как на сервере могут работать несколько агентов под разные задачи, то во время настройки задачи необходимо указать актуального Jenkins-агента. В нашем случае мы запускаем тесты на Python, поэтому переходим в настройки задачи, ставим галочку в поле Restrict where this project can be run и в поле Label Expression вводим python.
<img width="894" height="427" alt="image" src="https://github.com/user-attachments/assets/623e86ff-27af-4289-a6b4-203f2060d375" />
В блоке Source Code Management выбираем Git и в строку Repository URL вставляем ссылку на репозиторий. Немного проскролив ниже к блоку Branches to build в поле ввода Branch Specifier указываем ветку, которую будем тестировать.

Важно! По умолчанию в поле Branch Specifier указана ветка *master, что означает, что Jenkins будет тестировать эту ветку. Если у вас ветка main или любая другая, то необходимо указать ее заменив значение.
<img width="902" height="442" alt="image" src="https://github.com/user-attachments/assets/8cc903bb-cabe-48f5-bf6b-f97429c3f91c" />
После этого необходимо добавить шаги сборки. Переходим к блоку Build Environment. В разделе Build Steps кликаем на Add build step и в выпадающем списке кликаем на Execute shell.
<img width="927" height="436" alt="image" src="https://github.com/user-attachments/assets/76c7d457-710a-44bd-8f0c-4acd9656f174" />
В появившемся поле вводим следующий скрипт для установки виртуального окружения и запуска тестов которые используют requirements.txt:
```
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pytest .
```
Если в проекте используется poetry, то скрипт будет выглядеть следующим образом:
```
python -m venv .venv
source .venv/bin/activate
pip install poetry 
poetry install
pytest .
```
Чтобы добавить Allure-отчёт переходим к блоку Post-build Actions, выбираем и кликаем на Add post-build action и в выпадающем списке кликаем на Allure Report. В поле Path проверяем, чтобы путь указывал на правильную директорию в проекте, а именно на allure-results. Нажимаем Save для сохранения настроек.
<img width="915" height="889" alt="image" src="https://github.com/user-attachments/assets/24bdfe24-05f7-4b2b-9016-3e1a71cbc3ab" />
### Добавляем аттачменты
Jenkins в паре с Allure позволяет автоматически запускать тесты и снабжать их подробными отчётами с различными аттачментами: логи, скриншоты, скринкасты, исходный код страницы и другое.

Для этого необходимо сперва добавить некоторые утилиты в код тестов. Для этого в директории utils в проекте создаем файл attach.py и пропишем в нём реализацию аттачментов:
```
import allure
from allure_commons.types import AttachmentType

# Скриншоты
def add_screenshot(browser):
    png = browser.driver.get_screenshot_as_png()
    allure.attach(body=png, name='screenshot', attachment_type=AttachmentType.PNG, extension='.png')

# логи
def add_logs(browser):
    log = "".join(f'{text}\n' for text in browser.driver.get_log(log_type='browser'))
    allure.attach(log, 'browser_logs', AttachmentType.TEXT, '.log')

# html-код страницы
def add_html(browser):
    html = browser.driver.page_source
    allure.attach(html, 'page_source', AttachmentType.HTML, '.html')
```
В коде тестов можно вызывать эти функции для добавления необходимых аттачей. К примеру:
```
attach.add_html(browser)
attach.add_screenshot(browser)
attach.add_logs(browser)
```
### Selenoid
Для добавления Selenoid в проект переходим во вкладку Capabilities, выбираем Python и копируем код.
<img width="891" height="380" alt="image" src="https://github.com/user-attachments/assets/b4e4b787-ac48-4851-b830-7337a1397243" />
Далее код необходимо модернизировать:
```
options = Options()
selenoid_capabilities = {
    "browserName": "chrome",
    "browserVersion": "100.0",
    "selenoid:options": {
        "enableVNC": True,
        "enableVideo": False
    }
}

options.capabilities,update(selenoid_capabilities)
driver = webdriver.Remote(
    command_executor=f"https://{selenoid_login}:{selenoid_pass}@{selenoid_url}/wd/hub",
    options=options)

browser.config.driver = driver
```
### Добавляем видео
Для добавления видео заменим параметр enableVideo из кода выше на True:
```
options = Options()
selenoid_capabilities = {
    "browserName": "chrome",
    "browserVersion": "100.0",
    "selenoid:options": {
        "enableVNC": True,
        "enableVideo": True
    }
}

options.capabilities,update(selenoid_capabilities)
driver = webdriver.Remote(
    command_executor=f"https://{selenoid_login}:{selenoid_pass}@{selenoid_url}/wd/hub",
    options=options)

browser.config.driver = driver
```
Далее в файле attach.py добавим соответствующую функцию:
```
# скринкаст
def add_video(browser):
    video_url = f"{selenoid_url}/video/" + browser.driver.session_id + ".mp4"
    html = "<html><body><video width='100%' height='100%' controls autoplay><source src='" \
           + video_url \
           + "' type='video/mp4'></video></body></html>"
    allure.attach(html, 'video_' + browser.driver.session_id, AttachmentType.HTML, '.html')
```
Добавить видео в коде теста можно следующим образом:
```
attach.add_video(browser)
```
### Добавляем .env
Для безопасного хранения конфиденциальной информации, такой как логины, пароли, ключи и т.д., в проекте создаем файл .env и прописываем в нем переменные:
```
SELENOID_LOGIN=login
SELENOID_PASS=password
SELENOID_URL=selenoid_url
```
Вместо login, password и selenoid_url прописываем свои значения. Данный файл храниться в .gitignore и не попадает в репозиторий.

Для работы с переменными из файла .env в коде тестов устанавливаем библиотеку python-dotenv:
```
pip install python-dotenv
```
В файле conftest.py прописываем:
```
from dotenv import load_dotenv
import os

@pytest.fixture(scope="session", autouse=True)
def load_env():
    load_dotenv()

selenoid_login = os.getenv("SELENOID_LOGIN")
selenoid_pass = os.getenv("SELENOID_PASS")
selenoid_url = os.getenv("SELENOID_URL")
```
### Добавляем .env в Jenkins
Для того чтобы Jenkins мог использовать переменные из файла .env необходимо их добавить в него. Для этого в блоке Build Steps и кликаем на Add build step и в выпадающем списке кликаем на Create/Update Text File.
<img width="889" height="435" alt="image" src="https://github.com/user-attachments/assets/7b437c11-bfcd-4bd5-b1f6-8bfd01065a8a" />
В появившемся окне в поле File Path вводим .env, а в поле Text File Content прописываем переменные из файла .env. Обязательно указываем отметки в Create at Workspace и Overwrite file.

Важно! Блок с .env всегда должен быть выше блока с Execute shell. Нажимаем Save для сохранения настроек.
<img width="885" height="448" alt="image" src="https://github.com/user-attachments/assets/19b2ab9e-0a15-47b6-ba9d-fad5bca2c631" />
### Добавляем параметризацию
Для добавления параметризации необходимо в блоке General поставить галочку в поле This project is parameterized и выбрать тип параметра.
<img width="926" height="442" alt="image" src="https://github.com/user-attachments/assets/1fed7e7b-813a-4f25-88d5-20d589c34f9a" />
Если выбрать параметр String Parameter то в поле Name вводим имя переменной, а в поле Default Value вводим значение переменной которое будет использоваться по умолчанию.
<img width="825" height="328" alt="image" src="https://github.com/user-attachments/assets/a4098db1-5bf3-4359-989c-f2dd0f2bdf5f" />

Если выбрать параметр Choice Parameter то в поле Name вводим имя переменной, а в поле Choices вводим значения переменной в столбик. А в поле Description вводим описание переменной.
<img width="881" height="360" alt="image" src="https://github.com/user-attachments/assets/8d34ee39-467d-497e-8943-efa48b1b7270" />

При добавлении параметризации в команде запуска тестов необходимо указать переменные. Пример реализации если в коде указаны реализация парсера версии браузера и в jenkins реализуем выбор нужной версии:
```
pytest  --browser_version=${BROWSER_VERSION}
```
Если необходимо добавить несколько переменных, то в команде запуска тестов указываем их через пробел.
Если необходимо запустить определенную папку с тестами, то это можно реализовать следующим образом:
<img width="848" height="433" alt="image" src="https://github.com/user-attachments/assets/fb2d2fd1-9ef9-43d6-91f1-0330fb5ddd13" />
Команда запуска тестов будет выглядеть следующим образом:
```
pytest ${TESTS_TYPE}
```
Если добавляются параметры, которые не влияют на запуск тестов или на конфигурацию, то изменять команду запуска не нужно.

### Изменяем количество отображающихся билдов/прогонов тестов
Для изменения количества отображающихся билдов/прогонов тестов в блоке General ставим отметку Discard old builds. В поле Max # of builds to keep вводим количество отображаемых билдов/прогонов тестов.
<img width="899" height="398" alt="image" src="https://github.com/user-attachments/assets/da9f8e57-06b5-414a-8858-aa75b9fb0a4e" />

### Добавляем таймер для запуска тестов
Для добавления таймера для запуска тестов в блоке Build Triggers ставим отметку Build periodically. В поле Schedule вводим время запуска тестов. Для этого можно использовать следующие команды:

Запускать тесты каждый день в 12:00:
```
H 12 * * *
```
Запускать тесты каждый понедельник в 12:00:
```
H 12 * * 1
```
Запускать тесты каждый час:
```
H * * * *
```
<img width="920" height="394" alt="image" src="https://github.com/user-attachments/assets/c70eeb9c-254f-4d68-a717-424600f4e71d" />

### Клонирование проекта
Для клонирования проекта необходимо перейти на главной странице(Dashboard) Jenkins кликнуть на кнопку New Item. Указать имя для проекта. Проскролить ниже к блоку Copy from и в поле Name вводим имя проекта, который будем клонировать. Из выпадающего списка выбираем проект, который будем клонировать. Нажимаем OK.
<img width="895" height="380" alt="image" src="https://github.com/user-attachments/assets/c6080584-c2bc-4ab2-97da-32d9be6bf655" />
