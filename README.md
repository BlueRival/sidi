> **No longer maintained.** BlueRival no longer works on this project. It stays here for reference: it gets no fixes, no security updates and no new releases. BlueRival's maintained open-source projects are at https://bluerival.com/oss.
>
> The npm package `sidi` is deprecated.

SiDI (pronounced See Dee)
====

A simple dependency injection container.

Currently, SiDI is just a container, but near future plans will turn it into a
dependency assembler as well.

Usage
===

```js

var Container = require('sidi').Container;
var DB = require('db');
var container = new Container();
var config = require('config');

// Basic Set/Get resources

container.set('db', new DB(config));

var db = container.get('db');

// Factory resources

container.setFactory('db', DB);

var db = container.create('db', config);


```