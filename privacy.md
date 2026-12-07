---
title: Dictation privacy policy
permalink: /privacy
---

# Dictation privacy policy

Last updated: 7 December 2026 (Polish added). Русская версия — ниже на этой странице.

Dictation is an Android app for voice typing. It recognizes speech on your phone and puts the text into the field you are typing in.

## What the app processes

- **Microphone audio**, only while you record. The phone turns it into text. The audio is not saved and is not sent anywhere.
- **Recognized text.** The app puts it into the text field you chose, copies it to the clipboard, or passes it to the app you pick in the share sheet. The app keeps a history of your dictations in its own storage on the phone. Uninstalling the app deletes it.
- **Accessibility service.** Dictation uses the Android accessibility service to find the text field in focus, show the dictation button next to it, read the field's text so the dictation goes in at the cursor, and detect the side key you assigned to dictation. It does not touch password fields. Nothing the service sees leaves the phone.
- **Polish (optional, off by default).** If you turn on Polish and add an API key, the text of each dictation is sent to the language model provider you chose (OpenAI, Anthropic, Google, OpenRouter, DeepSeek, Mistral or a server you set yourself) to be edited, and the edited text comes back. The provider handles it under its own terms and privacy policy. Audio is never sent, and nothing else from the phone or the text field is sent. The API key is stored encrypted on the phone and goes only to that provider. The app asks for your consent before the first text goes to a provider. Turn Polish off to keep everything on the phone again.
- **Phone details.** The Test tab shows the phone model, processor and memory. They stay on the phone unless you send a test report yourself.
- **Model downloads.** The app downloads speech recognition models from Hugging Face (huggingface.co). Like any website, Hugging Face receives your IP address and request details under [its own privacy policy](https://huggingface.co/privacy). The app sends no audio or text there.

## What we do not do

- We do not collect personal data, keep it on servers, sell it or share it. With Polish on, the text goes straight from your phone to the provider you chose, not to us.
- No accounts, no analytics, no ads, no tracking.

## Children

Dictation is not made for children under 13.

## Changes

If this policy changes, the new version will appear on this page with a new date.

## Contact

Questions: open an issue at [github.com/Mourat/dictation/issues](https://github.com/Mourat/dictation/issues).

---

# Политика конфиденциальности Dictation

Обновлено 7 декабря 2026 года (добавлена «Правка»).

Dictation — приложение для голосового ввода на Android. Оно распознаёт речь прямо на телефоне и вставляет текст в поле, в котором вы пишете.

## Что обрабатывает приложение

- **Звук с микрофона**, только пока идёт запись. Телефон превращает его в текст. Звук не сохраняется и никуда не отправляется.
- **Распознанный текст.** Приложение вставляет его в выбранное поле, копирует в буфер обмена или передаёт в приложение, которое вы выберете в окне «Поделиться». История диктовок хранится только в памяти приложения на телефоне и удаляется вместе с приложением.
- **Служба специальных возможностей.** Через неё Dictation находит поле ввода в фокусе, показывает рядом кнопку диктовки, читает текст поля, чтобы вставить диктовку туда, где стоит курсор, и узнаёт нажатие боковой клавиши, если вы назначили её для диктовки. Поля для паролей служба не трогает. Ничего из того, что видит служба, не покидает телефон.
- **«Правка» (по желанию, по умолчанию выключена).** Если включить «Правку» и добавить ключ API, текст каждой диктовки отправляется выбранному провайдеру нейросети (OpenAI, Anthropic, Google, OpenRouter, DeepSeek, Mistral или ваш собственный сервер) для редактирования, а исправленный текст возвращается обратно. Провайдер обрабатывает его по своим условиям и своей политике конфиденциальности. Звук не отправляется никогда, как и ничего другого с телефона или из поля ввода. Ключ API хранится на телефоне в зашифрованном виде и уходит только этому провайдеру. Перед первой отправкой приложение спрашивает согласие. Выключите «Правку», и всё снова останется на телефоне.
- **Данные телефона.** На вкладке «Тест» видны модель телефона, процессор и память. Они остаются на телефоне, если вы сами не отправите отчёт о тесте.
- **Загрузка моделей.** Приложение скачивает модели распознавания речи с Hugging Face (huggingface.co). Как и любой сайт, Hugging Face получает ваш IP-адрес и данные запроса по [своей политике конфиденциальности](https://huggingface.co/privacy). Звук и текст туда не отправляются.

## Чего мы не делаем

- Не собираем персональные данные, не храним их на серверах, не продаём и не передаём. При включённой «Правке» текст идёт с телефона прямо выбранному провайдеру, а не нам.
- Нет аккаунтов, аналитики, рекламы и слежки.

## Дети

Dictation не предназначен для детей младше 13 лет.

## Изменения

Если политика изменится, новая версия появится на этой странице с новой датой.

## Связь

Вопросы: создайте issue на [github.com/Mourat/dictation/issues](https://github.com/Mourat/dictation/issues).
