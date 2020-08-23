# Documentation

# Architecture

The root folder contains `main.js` that serves as a starting file of electron application. This application was written in plain HTML, CSS, JS and uses Node.js inbuilt libraries for file management.

The base HTML is written in `main.html` file that is loaded in `main.js`.

### Folder Structure
Folder | Description
--- | --- 
assets | It contains all non-code resource files that used by the application. Currently, it contains `style`, `images`, `icons` and `fonts`. The `icons` contains icons for windows and mac separately.
build | It contains all resource files that are used during building an executable application.
config | It contains all constants that are used to configure application attributes.
controllers | It contains all utility functions for models.
js | It contains all initialization scripts and controllers used by the application.
models | It contains all data structures used by the application.
thirdparty | It contains all third-party scripts that are used by the application.