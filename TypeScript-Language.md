**Import JS into TypeScript:**

write your JS file like this.

className/test.js

class className {
   function test() {
     console.log('test');
}
exports.default = className;
Create a Type definition.

className/index.d.ts

export default class className {
   test(): void;
}
You can now use your JS in app.component.ts.

import className from "./className";

var t = new className();
t.test();