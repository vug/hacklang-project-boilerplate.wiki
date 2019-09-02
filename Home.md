* [Composer](https://getcomposer.org/) Dependency Manager for PHP

# Hack Ecosystem

- https://github.com/hhvm
- [hhvm/hsl: The Hack Standard Library](https://github.com/hhvm/hsl)
- [hhvm/hhast: Mutable AST library for Hack with linting and code migrations](https://github.com/hhvm/hhast)
- [hhvm/hhvm\-autoload: Autoload classes, functions, enums, constants, and typedefs on HHVM](https://github.com/hhvm/hhvm-autoload)
- [hhvm/type\-assert: Hack library for converting untyped data to typed data\.](https://github.com/hhvm/type-assert)
- [hhvm/hh\-clilib: Command Line Interface \(CLI\) Library for the Hack programming language](https://github.com/hhvm/hh-clilib)
- [hhvm/hack\-codegen: Library to programatically generate Hack code and write it to signed files](https://github.com/hhvm/hack-codegen)
- [hhvm/hacktest: A unit testing framework for Hack](https://github.com/hhvm/hacktest)
  - [hhvm/fbexpect: A Hack library for writing unit tests expressively](https://github.com/hhvm/fbexpect)
- [hhvm/definition\-finder: Find definitions \(classes, functions, etc\) in PHP and Hack files](https://github.com/hhvm/definition-finder)
- [hhvm/difflib: Functions and classes for calculating the differences between two sequences of items\.](https://github.com/hhvm/difflib)
- [hhvm/hsl\-experimental: Experimental features for the Hack Standard Library](https://github.com/hhvm/hsl-experimental)

```
php composer.phar require hhvm/hsl hhvm/hhast:4.15.5 hhvm/hhvm-autoload hhvm/type-assert facebook/hh-clilib facebook/hack-codegen hhvm/hacktest facebook/fbexpect facebook/definition-finder 
```

(Most recent version of `hhvm/hhast` was 4.20 which requires HHVM 4.21 which is not on Ubuntu yet hence chose specific version)

- [hhvm/hh\-apidoc: An API documentation generator for Hack files, which start with 'hh'\.](https://github.com/hhvm/hh-apidoc)

```
# upgrade HHVM
sudo apt-get update
sudo apt-get install hhvm
hhvm --version
# Package management
php composer.phar show --available hhvm/hhast
php composer.phar help require
# Update packages to latest versions
php composer.phar update
```