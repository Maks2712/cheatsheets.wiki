You can just use the
*  -j esbuild --css bootstrap 

flags, and you're done. And this approach works perfectly out of the box.

It'll install both the [cssbundling-rails gem](https://github.com/rails/cssbundling-rails) and the [jsbundling-rails gem](https://github.com/rails/jsbundling-rails) for you, generating the necessary configuration.

With this option you've got both the CSS and the Javascript part (using [esbuild](https://esbuild.github.io/)) working.