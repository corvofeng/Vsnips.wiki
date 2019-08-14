## Vsnips实现

现在, Vsnips已经支持用户自定义js函数, 这部分工作是由eval完成的, 因为它真的太适合这个场景了, 具体的实现请查看[user_script][1].

```javascript
    const data = fs.readFileSync(jsFile, "utf8");  // 读取用户的js函数文件
    let userJSFunc = undefined as any;
    (function forEval() {
      // 使用eval时, eval的context会与当前环境保持一致,
      // 所以需要为用户预定义一些函数, 以便用户直接调用.
      const LOG = Logger;
      const jsFuncDecorator = ScriptFunc.jsFuncDecorator;
      const getVimVar = ScriptFunc.getVimVar;
      try {
        userJSFunc = eval(data) as object;  // 使用eval之后, module.export将会作为返回值
      } catch (e) {
        Logger.error("Eval js file error: ", e);
      }
    })();

    Object.keys(userJSFunc).forEach((funcName: string) => {
      if (USER_MODULE.has(funcName)) {
        Logger.warn(`The ${funcName} has already exists, now we replace it!`);
      }
      USER_MODULE.set(funcName, (userJSFunc as any)[funcName])  // 将函数保存, 以供之后调用
    });
  });
```

## 示例的自定义函数

请注意, 这部分函数只能使用js, 并且部分功能受到了限制.


```javascript
"use strict";

// 绝对不能使用import, 会造成eval错误
// import * as fs from "fs";
// import * as path from "path";

// 在上方定义的变量, 此文件中可以直接使用.
// const LOG = Logger;
// const jsFuncDecorator = ScriptFunc.jsFuncDecorator;
// const getVimVar = ScriptFunc.getVimVar

LOG.debug("Hello from file");

module.exports = {
  context_example: function (vsContext) {
    return vsContext.document.fileName;
  },
  test_for_context: function () {
    return jsFuncDecorator('context_example');
  },

  test_for_simple: function () {
    return "This is a simple func which user defined";
  },
};
```


[1]: https://github.com/corvofeng/Vsnips/blob/master/src/user_script.ts