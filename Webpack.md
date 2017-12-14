### Debug loader output

Si puo usare [debug-loader](https://github.com/ianwalter/debug-loader) in questo modo:

```
module.exports = {
    module: {
        rules: [{
            use: [{
                loader: 'debug-loader'
            }]
        }]
    }
}
```

Oppure scrivere un loader ad hoc seguendo [writing-a-loader](https://webpack.js.org/contribute/writing-a-loader/)

