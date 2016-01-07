If you want to translate the application into your own language you can do so by adding the following info:

  * A `.yml` to the `config/locales` directory. This file should be named after your language's locale code. For example `en.yml` for English and `de.yml` for Deutsch. 
  * Add your language as an available locale [here](https://github.com/lfzawacki/musical-artifacts/blob/master/config/application.rb#L23)

The translating process is pretty straight forward, don't forget to look at already available locale files to get started and have an idea of which values you should define. All the work should be sent as patches or pull requests on the project's github page.

For more info on how Rails does translations see [this page](http://guides.rubyonrails.org/i18n.html).

#### TODO: Transifex

I've setup an account here https://www.transifex.com/musical-artifacts/ . Don't know how to use it yet and don't know if someone will be interested but there it is.

