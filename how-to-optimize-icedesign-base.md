# 自定义 splitChunks @icedesign/base

1. .webpackrc.js


```js
module.exports = {
  resolve: {
    alias: {
      '@': path.resolve('src'),
    },
  },
  optimization: {
    splitChunks: {
      cacheGroups: {
        base: {
          chunks: 'initial',
          test: /@icedesign\/base/,
          name: 'icedesign-base',
          enforce: true,
        },
      },
    },
  },
};
```
