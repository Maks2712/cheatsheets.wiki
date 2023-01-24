* `rails new myapp`
* Add bootstrap gem and enable the gem sassc-rails in the Gemfile. This will allow us to compile bootstrap from SCSS without node.
* app/assets/stylesheets/application.scss `@import "bootstrap";`
* config/initializers/assets.rb `Rails.application.config.assets.precompile += %w( bootstrap.min.js popper.js )`
* config/importmap.rb `pin "popper", to: 'popper.js', preload: true`
`pin "bootstrap", to: 'bootstrap.min.js', preload: true`
* app/javascript/application.js `import "popper"
import "bootstrap"`

* install actual node: `npm install 12` or other actual version
* For bootstrap popovers - in application.js 
`var popoverTriggerList = [].slice.call(document.querySelectorAll('[data-bs-toggle="popover"]'))
var popoverList = popoverTriggerList.map(function (popoverTriggerEl) {
  return new bootstrap.Popover(popoverTriggerEl)
})`
`var popover = new bootstrap.Popover(document.querySelector('.example-popover'), {
  container: 'body'
})`

