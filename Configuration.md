There is some parameters to set up in order to make the application work. You shoud have a config.json.dist file in the root directory ; rename it without the .dist and fill the parameters inside.

* riotApiKey is the key that allow you to interrogate the riot api ; see more at the [riot documention](https://developer.riotgames.com/docs/getting-started) 
* sessionSecret is the key used by express-session, fill it with some hash or whatever you want