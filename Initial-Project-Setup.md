The site's Javascript is served from 

    https://static.binary.com/binary-static/js/binary_[VERSION].min.js 

and the CSS is served from 

    https://static.binary.com/binary-static/css/binary_[VERSION].min.css 

static.binary.com is a CNAME to binary-com.github.io

The files are served using Github's [pages.github.io](https://pages.github.com/) facilities.

In order to work on your own version of the Binary.com Javascript and CSS, please **fork this project**.

You will also need to install the following on your development machine:

- Ruby, RubyGems
- Sass version 3.3.13 (`gem install sass -v 3.3.13`)
- Node.js and NPM (see <https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager>)

Please check your `sass` version, run `sass -v` and it should give you `Sass 3.3.13` but if it doesn't match then uninstall your version using `gem uninstall sass --version '<yourversion>'` and execute `gem install sass -v 3.3.13` again

After you have made your code edits, you can run the Javascript and CSS minification by doing:

- Go to project root
- `npm install`
- `npm install -g grunt-cli`
- `grunt deploy`
- On separate terminal run `grunt connect` as root

This will also automatically update the *gh-pages* branch containing the new minified deliverables.

Note: grunt is set up to serve the files on https://localhost using *grunt-contrib-connect*.

To view your work in action on the live [www.binary.com](http://www.binary.com) website, add the following line to your */etc/hosts*:

127.0.0.1 localhost static.binary.com
