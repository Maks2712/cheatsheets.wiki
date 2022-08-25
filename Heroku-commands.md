heroku open                                 Ввести в терминале по месту размещения приложения, откроется стартовая веб страница приложения
heroku apps:rename newname                  Вместо newname вводим уникальное имя приложения
git push heroku master                      Пушим примененные к гиту изменения на хероку
heroku addons                               Список используемых аддонов
heroku addons:create newrelic:wayne
heroku addons:destroy postgresql-rectangular-1234
heroku run rails db:migrate
heroku run console
heroku logs -t
heroku restart