Welcome to the Rensyu wiki!
```
'use strict'
const fs = require('fs')
const path = require('path')
const _ = require('lodash')

const isDir = path => {
  return fs.existsSync(path) && fs.statSync(path).isDirectory()
}

let hoge = [
  {type: 'dir', name: 'hohi'},
  {type: 'file', name: 'huga.txt'}
]

let hoho = []

const walk = (targetPath, arr) => {
  fs.readdirSync(targetPath)
  .forEach(file => {
    const filepath = `${targetPath}/${file}`
    if (isDir(filepath)) {
      arr.push({type: 'dir', name: file, nakami: []})
      walk(filepath, arr[arr.length - 1].nakami)
    } else {
      arr.push({type: 'file', name: file})
    }
  })
}

const walk2 = path => {
  return fs.readdirSync(path)
  .map(item => {
    const _path = `${path}/${item}`
    if (isDir(_path)) {
      return {type: 'dir', name: item, nakami: walk2(_path)}
    } else {
      return {type: 'file', name: item}
    }
  })
}

const sort = arr => {
  const dir = _.sortBy(arr.filter(item => {
    return item.type === 'dir'
  }), 'value')

  const file = _.sortBy(arr.filter(item => {
    return item.type === 'file'
  }), 'value')

  return dir.concat(file)
}

const disp = (arr, space) => {
  arr.forEach(item => {
    space = space || 0
    const out = '  '.repeat(space) + item.name
    console.log(out)
    if (item.type === 'dir') {
      disp(item.nakami, space + 2)
    }
  })
}

// console.log(walk2('./test2'))
disp(walk2('./test2'))

// walk('./test2', hoho)
// walk('./hoge', hoho)
// console.log(sort(hoho))

// console.log('---------------------')

```
