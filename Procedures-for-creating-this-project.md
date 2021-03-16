### Ниже указана процедура для создания данного проекта вручную

Встаем в директорию с клиентом

`cd C:\Develop\someProject`

Инициализация проекта

`npm init --yes`

Установка Webpack-cli

`npm install --save-dev webpack webpack-cli`

Установка пакета для инициализации проекта через webpack-cli

`npm install --save-dev @webpack-cli/init`

Инициализация проекта

`npx webpack-cli init`

Выполняем настройку

```
? Will your application have multiple bundles? No
? Which will be your application entry point? src/index
? In which folder do you want to store your generated bundles? dist
? Will you use one of the below JS solutions? ES6
? Will you use one of the below CSS solutions? CSS
? Will you bundle your CSS files with MiniCssExtractPlugin? Yes
? What will you name the CSS bundle? main
? Do you want to use webpack-dev-server? Yes
? Do you want to simplify the creation of HTML files for your bundle? Yes
? Do you want to add PWA support? Yes
 conflict package.json
? Overwrite package.json? overwrite
```

В результате будет созданы файлы проекта

```
.babelrc
.yo-rc.json
index.html
package.json
src\index.js
webpack.config.js
README.md
```

Устанавливаем ESLint и компоненты для работы с Webpack и Babel

`npm install eslint eslint-webpack-plugin @babel/eslint-parser --save-dev`

Устанавливаем Prettier и плагин для работы с Webpack

`npm install prettier eslint-plugin-prettier eslint-config-prettier --save-dev`

Устанавливаем Styleling и компоненты для работы с Webpack

`npm install stylelint stylelint-webpack-plugin --save-dev`

Устанавливаем плагин для отчистки Webpack от мусора

`npm install clean-webpack-plugin --save-dev`

Устанавливаем поддежку dotenv

`npm install dotenv --save-dev`

Создаем файл `.env` и заполяем

```
MODE=development
HOST=localhost
PORT=8080
ESLINT_AUTOFIX=true
STYLEINT_AUTOFIX=true
```

Открываем `webpack.config.js`, приводим к следующему виду

```javascript
require('dotenv').config()
const config = process.env;
const path = require('path');
const webpack = require('webpack');
const ESLintPlugin = require('eslint-webpack-plugin');
const StylelintPlugin = require('stylelint-webpack-plugin');
const { CleanWebpackPlugin } = require('clean-webpack-plugin');
const MiniCssExtractPlugin = require('mini-css-extract-plugin');
const HtmlWebpackPlugin = require('html-webpack-plugin')
const WorkboxWebpackPlugin = require('workbox-webpack-plugin');

module.exports = {
  mode: config.MODE,
  devServer: {
    open: true,
    host: config.HOST,
    port: config.PORT
  },
  plugins: [
    new webpack.ProgressPlugin(),
    new MiniCssExtractPlugin({ filename: 'main.[contenthash].css' }),
    new HtmlWebpackPlugin({
      template: 'index.html'
    }),
    new WorkboxWebpackPlugin.GenerateSW({
      swDest: 'sw.js',
      clientsClaim: true,
      skipWaiting: false,
    }),
    new ESLintPlugin({
      eslintPath: 'eslint',
      context: 'src',
      files: '*.js',
      fix: Boolean(config.ESLINT_AUTOFIX),
      quiet: false,
      extensions: ['js', 'ts', 'tsx'],
    }),
    new StylelintPlugin({
      configFile: '.stylelintrc',
      context: 'src/assets/css',
      files: '*.css',
      fix: Boolean(config.STYLEINT_AUTOFIX),
      failOnError: false
    }),
    new CleanWebpackPlugin(),
  ],

  module: {
    rules: [{
      test: /\.(js|jsx)$/,
      include: [path.resolve(__dirname, 'src')],
      loader: 'babel-loader'
    }, {
      test: /.css$/,
      use: [{
        loader: MiniCssExtractPlugin.loader
      }, {
        loader: "css-loader",
        options: {
          sourceMap: true
        }
      }]
    }]
  }
}
```

Создаем конфигурационные файлы для ESLint, Styleint, Prettier

Для ESLint: `.eslintrc.js`

```javascript
module.exports = {
  "env": {
  	"browser": true,
    "commonjs": true,
    "es6": true,
    "node": true
  },
  "extends": [ "prettier", "eslint:recommended"],
  "plugins": [ "prettier"],
  "parser": "@babel/eslint-parser",
  "rules": {
    "max-len": [2, {"code": 140, "tabWidth": 8, "ignoreUrls": true}],
    "no-console": "off",
    "no-underscore-dangle": "off",
    "prettier/prettier": "error"
  },
  "settings": {
    "import/resolver": {
      "node": {
        "paths": ["src"],
        "extensions": [".js", ".jsx", ".ts", ".tsx"]
      }
    }
  }
}
```

Для Styleint: `.stylelintrc`

```javascript
{
    "rules": {
        "indentation": 2,
        "string-quotes": "single",
        "declaration-colon-space-before": "never",
        "declaration-colon-space-after": "never",
        "rule-empty-line-before": "never",
        "media-feature-range-operator-space-before": "never",
        "media-feature-range-operator-space-after": "never",
        "media-feature-colon-space-before": "never",
        "media-feature-colon-space-after": "never"
    }
}
```

Создаем директории для Stylelint

```
mkdir src/assets
mkdir src/assets/css
```

Создаем пустой файл стилей для Stylelint `src/assets/css/style.css`

```css
/*
 * Application stylesheets
 */
```

Приводим `src/index.js` к следующему виду:

```javascript
const run = () => {
  console.log(" Hello World!");
};
run();
```

Запускаем генерацию проекта

`npm run build`

Генерация проекта завершена, автофикс кода работает

```
...
webpack 5.26.1 compiled successfully in 1885 ms
```

Директории созданы, добавляем в package.json скрипты для запуска

```json
  "scripts": {
    "build": "webpack --mode=production",
    "watch": "webpack --watch",
    "serve": "webpack serve --progress"
  },
```

Запускаем приложение в watch режиме с помощью webpack-dev-server по адресу http://localhost:8080/

`npm run serve`
