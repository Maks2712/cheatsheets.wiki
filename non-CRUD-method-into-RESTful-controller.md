**ROUTES**

`resources :examples do`

`get :method_name, on: :member # метод доступен для каждого экземпляра ресурса, который есть в БД`

`get :method_name, on: :collection # метод работает со всей коллекцией ресурсов`

`end `

**CONTROLLER (examples_controller)**

`#не забыть включить новый метод в колбеки, если таковые имеются))`

`#какая то логика, работающая с полями ресурса`

`redirect_to  action: :view_name`

**VIEW**

`<%= link_to "Some text", method_name_example_path (@экземпляр ресурса(опционально)) %>`
