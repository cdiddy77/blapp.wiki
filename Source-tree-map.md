|Directory or file|Description|
|---|---|
|.vscode|contains the VSCode tasks.json which currently instructs to watch for changes to and compile the web project. Typically start the build as soon as you open VSCode |
|blocklygen|Ignore/future cleanup|
|build|This directory is where files are served from on the production servers. It is populated and updated via the `npm run build` command|
|client|where all of the source code lives for the clients, web and mobile|
|cmds|Directory required to be a PXT Target|
|config|configuration files for jest, which we don't use, and webpack, which we totally use|
|docs|Directory required to be a PXT Target. Seems like it would be important for creating end-user documentation.|
|libs|Directory required to be a PXT Target. Contains files that get embedded in Target.json|
|LICENSE|What it is|
|package.json|standard NPM package file. Contains some commands, such as build, run, build-pxt|
|public|The root of the website. When running a development server, files are loaded directly from this directory. `npm run build` copies all the files from here to the build directory, which is the root directory for the website in production|
|pxtarget.json|Configuration file for PXT Target|
|README.md|Repo Readme. Contains development instructions|
|samples|Contains sample files. Only files with the extension mkcd are loadable by PXT Blapp|
|scripts|webpack scripts|
|servage|contains the server implementation|
|server.js|a passthrough to servage\src\server. Azure node.js deployments by default execute `node server.js`|
|sim|Directory required to be a PXT Target. More detail for individual files below. Some files get copied to public/pxt as part of `npm run build-pxt`|
|theme|Directory required to be a PXT Target. Seems important for theming.|
|tmp|stash files that you want to share between repos. Not used in any way|
|web.config|Contains settings used by Azure deployment|
|.vscode\tasks.json|Default build task: compile web client.|
|client\mobile|source and build tree for mobile (react native) client|
|client\shared|source files which are shared between web and mobile clients|
|client\web|source tree for web client|
|client\mobile\.babelrc|React Native goo|
|client\mobile\.buckconfig|React Native goo|
|client\mobile\.flowconfig|React Native goo|
|client\mobile\.watchmanconfig|React Native goo|
|client\mobile\android|Directory for native Android app stuff|
|client\mobile\app.json|React Native goo|
|client\mobile\images|images shared between ios and android, referenced from code|
|client\mobile\index.android.js|React Native boilerplate|
|client\mobile\index.ios.js|React Native boilerplate|
|client\mobile\ios|React Native native code project/build/etc.|
|client\mobile\package.json|for NPM|
|client\mobile\src|This is where all the relevant mobile source code lives|
|client\mobile\__tests__|We don't have any tests. I guess they would go here.|
|client\mobile\.vscode\launch.json|React Native goo|
|client\mobile\.vscode\launchReactNative.js|React Native goo|
|client\mobile\.vscode\tasks.json|Build but not emit, for checking|
|client\mobile\.vscode\typings|Description TBD|
|client\mobile\src\App.tsx|Root component|
|client\mobile\src\components|Where all the subcomponents go|
|client\mobile\src\models|Where all the models go|
|client\mobile\src\styles.ts|Where all the RN styles go|
|client\mobile\src\util|directory for files which are neither components nor models|
|client\mobile\src\components\Target.tsx|This component calls the program-defined render function (essentially the UI block)|
|client\mobile\src\models\AppModel.ts|The application model.|
|client\mobile\src\models\ModelBase.ts|Base class for models. Provides events for when model data changes|
|client\mobile\src\util\ServiceConnection.ts|Communication with the server (connection, pairing, user program changes, shared variable notifications)|
|client\shared\src|Code that is shared between the mobile client (companion app) and the preview|
|client\shared\src\components|RN Components which correspond to the UI blocks|
|client\shared\src\ServiceTypes.js|output version of ServiceTypes.ts|
|client\shared\src\ServiceTypes.js.map|debug info for output version of ServiceTypes.ts|
|client\shared\src\ServiceTypes.ts|types for the various websocket calls. This code is actually shared with the server as well (wee hack)|
|client\shared\src\util|shared code that is not a component|
|client\shared\src\components\ButtonBlock.tsx|RN component corresponding to BUTTON block|
|client\shared\src\components\CanvasBlock.tsx|RN component corresponding to CANVAS block|
|client\shared\src\components\DividerBlock.tsx|RN component corresponding to DIVIDER block|
|client\shared\src\components\GroupBlock.tsx|RN component corresponding to GROUP block|
|client\shared\src\components\ImageBlock.tsx|RN component corresponding to IMAGE block|
|client\shared\src\components\ScrollerBlock.tsx|RN component corresponding to SCROLLER block|
|client\shared\src\components\SpriteBlock.tsx|RN component corresponding to SPRITE block|
|client\shared\src\components\TextBlock.tsx|RN component corresponding to TEXT block|
|client\shared\src\components\TextInputBlock.tsx|RN component corresponding to TEXTINPUT block|
|client\shared\src\util\BlockThemes.ts|Description TBD|
|client\shared\src\util\CodegenRuntime.ts|Description TBD|
|client\shared\src\util\dataApi.ts|Description TBD|
|client\shared\src\util\IconData.ts|Description TBD|
|client\shared\src\util\jsutil.ts|Description TBD|
|client\shared\src\util\PxtExec.ts|Description TBD|
|client\shared\src\util\styleApi.ts|Description TBD|
|client\shared\src\util\timeApi.ts|Description TBD|
|client\shared\src\util\uiApi.ts|Description TBD|
|client\web\.vscode|Description TBD|
|client\web\src|Description TBD|
|client\web\tsconfig.json|Description TBD|
|client\web\.vscode\tasks.json|Description TBD|
|client\web\src\App.css|Description TBD|
|client\web\src\App.test.js|Description TBD|
|client\web\src\blocks|Description TBD|
|client\web\src\components|Description TBD|
|client\web\src\index.css|Description TBD|
|client\web\src\index.tsx|Description TBD|
|client\web\src\localtypings|Description TBD|
|client\web\src\logo.svg|Description TBD|
|client\web\src\models|Description TBD|
|client\web\src\pxt|Description TBD|
|client\web\src\refs.d.ts|Description TBD|
|client\web\src\util|Description TBD|
|client\web\src\blocks\BlocklyConfig.ts|Description TBD|
|client\web\src\blocks\SpriteCanvasDefs.ts|Description TBD|
|client\web\src\blocks\UIBlockConfig.ts|Description TBD|
|client\web\src\blocks\UIBlockDefs.ts|Description TBD|
|client\web\src\blocks\UIMethodDefs.ts|Description TBD|
|client\web\src\components\App.tsx|Description TBD|
|client\web\src\components\InputFilePrompt.tsx|Description TBD|
|client\web\src\components\SimplePrompt.tsx|Description TBD|
|client\web\src\components\TabbedArea.tsx|Description TBD|
|client\web\src\components\Target.tsx|Description TBD|
|client\web\src\components\TestTarget.tsx|Description TBD|
|client\web\src\localtypings\blockly.d.ts|Description TBD|
|client\web\src\models\AppModel.ts|Description TBD|
|client\web\src\models\InputFilePromptModel.ts|Description TBD|
|client\web\src\models\ModelWithEvents.ts|Description TBD|
|client\web\src\models\SimplePromptModel.ts|Description TBD|
|client\web\src\pxt\App.tsx|Description TBD|
|client\web\src\pxt\AppModel.ts|Description TBD|
|client\web\src\pxt\Board.ts|Description TBD|
|client\web\src\pxt\index.css|Description TBD|
|client\web\src\pxt\index.tsx|Description TBD|
|client\web\src\pxt\Target.tsx|Description TBD|
|client\web\src\util\ServiceConnection.ts|Description TBD|
|cmds\pxtrequire.ts|Description TBD|
|cmds\tsconfig.json|Description TBD|
|config\env.js|Description TBD|
|config\jest|Description TBD|
|config\paths.js|Description TBD|
|config\polyfills.js|Description TBD|
|config\webpack.config.dev.js|Description TBD|
|config\webpack.config.prod.js|Description TBD|
|config\jest\cssTransform.js|Description TBD|
|config\jest\fileTransform.js|Description TBD|
|libs\blocksprj|Description TBD|
|libs\core|Description TBD|
|libs\tsconfig.json|Description TBD|
|libs\tsprj|Description TBD|
|libs\blocksprj\main.blocks|Description TBD|
|libs\blocksprj\main.ts|Description TBD|
|libs\blocksprj\pxt.json|Description TBD|
|libs\blocksprj\README.md|Description TBD|
|libs\core\data.ts|Description TBD|
|libs\core\pxt.json|Description TBD|
|libs\core\README.md|Description TBD|
|libs\core\sims.d.ts|Description TBD|
|libs\core\style.ts|Description TBD|
|libs\core\test.ts|Description TBD|
|libs\core\time.ts|Description TBD|
|libs\core\types.d.ts|Description TBD|
|libs\core\ui.ts|Description TBD|
|libs\core\_locales|Description TBD|
|libs\core\_locales\core-jsdoc-strings.json|Description TBD|
|libs\core\_locales\core-strings.json|Description TBD|
|libs\core\_locales\sample-jsdoc-strings.json|Description TBD|
|libs\core\_locales\sample-strings.json|Description TBD|
|libs\tsprj\main.ts|Description TBD|
|libs\tsprj\pxt.json|Description TBD|
|libs\tsprj\README.md|Description TBD|
|public\app-release.apk|Description TBD|
|public\blockly_compressed.js|Description TBD|
|public\blocks_compressed.js|Description TBD|
|public\favicon.ico|Description TBD|
|public\icons|Description TBD|
|public\index.html|Description TBD|
|public\javascript_compressed.js|Description TBD|
|public\media|Description TBD|
|public\msg|Description TBD|
|public\pxt|Description TBD|
|public\toolbox.xml|Description TBD|
|public\icons\dark|Description TBD|
|public\icons\light|Description TBD|
|public\msg\js|Description TBD|
|public\msg\js\en.js|Description TBD|
|samples\ballbounce2.xml|Description TBD|
|samples\ballbounce3.xml|Description TBD|
|samples\blapp-calc1.mkcd|Description TBD|
|samples\blapp-iconviewer.mkcd|Description TBD|
|samples\blapp-messages.mkcd|Description TBD|
|samples\calc13.xml|Description TBD|
|samples\calc7.xml|Description TBD|
|samples\iconviewer-complete.xml|Description TBD|
|samples\iconviewer.xml|Description TBD|
|samples\iconviewer2.xml|Description TBD|
|samples\messages11.xml|Description TBD|
|samples\messages12.xml|Description TBD|
|samples\messages13.xml|Description TBD|
|samples\multipong3.xml|Description TBD|
|samples\multipong4.xml|Description TBD|
|samples\multipong5.xml|Description TBD|
|samples\newui-sort-start.xml|Description TBD|
|samples\newui-sort2.xml|Description TBD|
|samples\pong6.xml|Description TBD|
|samples\sorting1.xml|Description TBD|
|samples\sorting2.xml|Description TBD|
|samples\sorting3.xml|Description TBD|
|scripts\start.js|Description TBD|
|scripts\test.js|Description TBD|
|servage\src|Description TBD|
|servage\tsconfig.json|Description TBD|
|servage\src\blappSync.js|Description TBD|
|servage\src\blappSync.js.map|Description TBD|
|servage\src\blappSync.ts|Description TBD|
|servage\src\server.js|Description TBD|
|servage\src\server.js.map|Description TBD|
|servage\src\server.ts|Description TBD|
|sim\api.ts|Description TBD|
|sim\public|Description TBD|
|sim\simulator.ts|Description TBD|
|sim\tsconfig.json|Description TBD|
|sim\public\sim.css|Description TBD|
|sim\public\sim.manifest|Description TBD|
|sim\public\simulator.html|Description TBD|
|theme\site|Description TBD|
|  |Description TBD|