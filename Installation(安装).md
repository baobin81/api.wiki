To install this package you will need:

- PHP ^7.0

You must then modify your `composer.json` file and run `composer update` to include the latest version of the package in your project.

你必须先修改“composer.json”文件然后运行“composer update” 以在项目中包括包的最新版本。
```json
"require": {
    "dingo/api": "2.0.0-alpha1"
}
```

> At this time the package is still in a developmental stage and as such does not have a **stable** release.
> You may need to set your `minimum-stability` to `dev`.

>此时，该包仍处于开发阶段，因此没有稳定的发布。您可能需要将最低稳定性设置为dev。

Once the package is installed the next step is dependant on which framework you're using.

一旦安装了包，下一步就取决于您使用的是哪个框架。

### Laravel

If you'd like to make configuration changes in the configuration file you can publish it with the following Artisan command:

如果要在配置文件中进行配置更改，可以使用以下Artisan命令发布它：

```
php artisan vendor:publish --provider="Dingo\Api\Provider\LaravelServiceProvider"
```

### Lumen

Open `bootstrap/app.php` and register the required service provider.

```
$app->register(Dingo\Api\Provider\LumenServiceProvider::class);
```

### Facades（方面)

There are two facades shipped with the package. You can add either of them should you wish.

包加载有两个外观,如果您愿意，可以添加它们中的任何一个。

#### `Dingo\Api\Facade\API`

This is a facade for the dispatcher, however, it also provides helper methods for other methods throughout the package.

这是调度器的外观，然而，它还为整个包中的其他方法提供帮助方法。

#### `Dingo\Api\Facade\Route`

This is a facade for the API router and can be used to fetch the current route, request, check the current route name, etc.

这是API路由器的外观，可用于获取当前路由、请求、检查当前路由名称等。

[Configuration →](https://github.com/dingo/api/wiki/Configuration)
