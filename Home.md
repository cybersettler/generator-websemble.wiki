The _websemble generator_ is a tool for developing _websemble_ applications.

## Building the application

The application is built with gulp, the default command will do it.
From the project root execute `gulp`or `gulp build`. This will download the necessary dependencies,
compile style files and place the resulting code in the `build` folder.

## Declaring component dependencies

To import third party components to your project, make `bower init` and after
the bower.json file is generated state dependencies in it.

