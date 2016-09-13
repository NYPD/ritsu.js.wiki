By itself ritsu.js is set up with some default configuration, meaning it's good to go from the get-go. It uses the module-pattern to create sort of a "Singleton" that can be used anywhere throughout the code. If you need change any of the defaults, calling the `ritsu.initialize(options);` will allow you to change any of the defaults.

## Options
### useBootstrap3Stlying