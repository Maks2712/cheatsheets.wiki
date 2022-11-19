* Создаем репозиторий на гитхабе
* Локально пишем _**git clone git@github.com:USER-NAME/REPOSITORY-NAME.git**_
* В папке, в которой лежит репозиторий пишем: _**rails new private-events --database=postgresql -j esbuild --css bootstrap
**_
* [Устанавливаем gem devise](https://github.com/heartcombo/devise) 
* В _config/initializers/devise.rb_ пишем `config.navigational_formats = ['/', :html, :turbo_stream]` чтобы избежать 
  ошибок турбострима со стандартными девайс экранами
* [Создаем нужные нам модели](https://github.com/Maks2712/cheatsheets/wiki/Creating-model)