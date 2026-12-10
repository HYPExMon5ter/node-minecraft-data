# node-minecraft-data

[![NPM version](https://badge.fury.io/js/minecraft-data.svg)](http://badge.fury.io/js/minecraft-data)
[![Tonic](https://img.shields.io/badge/tonic-try%20it-blue.svg)](https://tonicdev.com/npm/minecraft-data)
[![Build Status](https://github.com/PrismarineJS/node-minecraft-data/workflows/CI/badge.svg)](https://github.com/PrismarineJS/node-minecraft-data/actions?query=workflow%3A%22CI%22)
[![Try it on gitpod](https://img.shields.io/badge/try-on%20gitpod-brightgreen.svg)](https://gitpod.io/#https://github.com/PrismarineJS/node-minecraft-data)

`node-minecraft-data` provides easy access to [minecraft-data](https://github.com/PrismarineJS/minecraft-data) in node.js.

The objective of this module is to make easier to look for information in `minecraft-data` in node.

## About this fork

A fork of [PrismarineJS/node-minecraft-data](https://github.com/PrismarineJS/node-minecraft-data) that packages [the minecraft-data fork](https://github.com/HYPExMon5ter/minecraft-data/tree/support/java-26.4) for [this Mineflayer fork](https://github.com/HYPExMon5ter/mineflayer). It adds Java 26.2, 26.3 and 26.4 (the npm release, 3.119.0, ended at 26.1 on 2026-12-10) and corrected block, item and packet data for older versions.

It is not on npm. Each data revision is a built archive on the [releases page](https://github.com/HYPExMon5ter/node-minecraft-data/releases), and its notes give the SHA-256 and npm integrity:

```bash
npm install https://github.com/HYPExMon5ter/node-minecraft-data/releases/download/java-26.4-data-1/minecraft-data-3.117.0.tgz
```

## Features

This package allows the lookup of blocks, items, entities, etc. by name, id, etc., and for the easy lookup of other data.

## Example

```js
const minecraftData = require('minecraft-data')
// or for es6: import minecraftData from 'minecraft-data';

const mcData = minecraftData('1.19')

console.log(mcData.blocksByName['stone']) // Information for "Stone"
console.log(mcData.windows['minecraft:brewing_stand']) // Information for the "Brewing Stand" GUI
console.log(mcData.version) // Information about the current version
console.log(mcData.effectsByName['Haste']) // Information for the "Haste" effect
```

## Documentation

* See [doc/api.md](doc/api.md)
* See [doc/history.md](doc/history.md)
