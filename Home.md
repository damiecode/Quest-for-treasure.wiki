<h1 align="center">Welcome to the Quest-for-treasure wiki!👋</h1>

# Game Development steps
## Game Requirements
- Intermediate level of JavaScript
- Code editor
- Web browser
- Local webserver
- Assets – map in JSON format and images (you can use the ones coming with this tutorial files)

## Add dependencies
 - In your terminal run ```npm init -y``` to generate the package.json file.
 - Run ```npm install --dev webpack webpack-cli webpack-dev-server``` to add webpack dependencies.
 - Run ```npm install copy-webpack-plugin``` 
 - Make sure to create a gitignore file and add the node_modules to avoid so many files when pushing.
 - Next  ```npm install -D babel-loader babel-core @babel/preset-env``` for transpiling the code.
 - Lastly ```npm install phaser``` to get phaser in our project.
<br>

## Configuring webpack with babel
- Create a webpack.config.js file and add the following configuration
  ``` const path = require("path");
      const CopyWebpackPlugin = require("copy-webpack-plugin");
      const webpack = require("webpack");

      module.exports = {
        entry: {
          app: "./src/index.js",
          "production-dependencies": ["phaser"]
        },

        output: {
          path: path.resolve(__dirname, "build"),
          filename: "[name].js"
        },
        optimization: {
          splitChunks: {
            chunks: "all"
          }
        },
        module: {
          rules: [
            {
              test: /\.js$/,
              include: path.resolve(__dirname, "src/"),
              use: {
                loader: "babel-loader",
                options: {
                  presets: ["env"]
                }
              }
            }
          ]
        },

        plugins: [
          new CopyWebpackPlugin([
            {
              from: path.resolve(__dirname, "assets", "**", "*"),
              to: path.resolve(__dirname, "build")
            }
          ]),
          new webpack.DefinePlugin({
            "typeof CANVAS_RENDERER": JSON.stringify(true),
            "typeof WEBGL_RENDERER": JSON.stringify(true)
          })
        ],

        devServer: {
          contentBase: path.resolve(__dirname, "build")
        }
      };```
- Note: We are using optimization in the webpack to split the JavaScript files k owing well that Phaser JS has a lot of modules and if loaded in one file it will load very slowly.
- Lastly, in configuration, Create an Html file and link the JS files to the Html.