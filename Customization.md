It is possible to customize the look and feel of the Explorer without editing its code.

## Before you start, be sure that:
* The explorer repository is [forked](https://help.github.com/articles/fork-a-repo).
* The sources are setup, the tests and build targets are working properly according to the [SourceSetup](SourceSetup) page.
* You have (or you are ready to acquire) some very basic skills in [Freemarker](http://freemarker.org/), HTML and CSS.

## How it works
The Canadensys Explorer is themed from a different project: [canadensys-web-theme](https://github.com/Canadensys/canadensys-web-theme). This approach cleanly separates theme-related files from the main project, which allows you to maintain your project's look and feel or branding without having to change the Explorer code. The web-theme package becomes a dependency of the main project. At build time, Gradle will use a plugin (see [war overlay](http://maven.apache.org/plugins/maven-war-plugin/overlays.html)) to 'merge' the theme package with the main application. Since the web-theme and the main application are using the same folder structure, all files from the theme package are copied from the correct location and packaged with the main application. See the [example diagram](https://raw.githubusercontent.com/Canadensys/canadensys-explorer/dev/doc/structure/warOverlay.png) of the WAR overlay in the Explorer.

## More details
### Create your web-theme
The preferred method to use your custom theme on the Explorer is to copy and modify our [canadensys-web-theme](https://github.com/Canadensys/canadensys-web-theme) package. Then, you can package it as a war overlay using a different name. Do not forget that the web-theme package must be available in a Maven repository (you can install it in your local repository). More information about creating your own theme is available [here](https://github.com/Canadensys/canadensys-web-theme/wiki/Create-your-own-theme).

_While developing your theme you can put your theme files into the `webapp` folder and update your `layout.ftl`. This practise should not be done in a production environment to avoid any conflict with future versions of the application._
### Layout
The layout defines how to put different parts of a page together. It can be seen as the generic skeleton for all generated pages where you specify the main CSS and the header/footer fragments. The Canadensys layout is defined by `/src/main/webapp/decorators/layouts/canadensys/layout.ftl`. To add your new `layout.ftl`, create a new file in `/src/main/webapp/decorators/layouts/<your_organization>/layout.ftl` and modify your `theme.gradle` accordingly.

[Sitemesh3](https://github.com/sitemesh/sitemesh3) is used to apply the template to all dynamically generated pages.

### Gradle
Gradle is responsible to apply your customization to the web application.
To indicate to the Gradle script in the Explorer codebase that you want to customize the application, create a file named `theme.gradle` in the `config/gradle` folder. This is where you will indicate Gradle which web-theme and layout to use. The following sections should be replaced with the same values used in your web-theme. Replace the `<groupId>`, `<artifactId>`, `<version>` by the values used in your web-theme pom.xml file.

```
ext {
	webThemeVersion = '<version>'
}
dependencies {
	compile("<groupId>:<artifactId>:${webThemeVersion}@war")
}
```
See `config/gradle/canadensys/theme.gradle` for an example.