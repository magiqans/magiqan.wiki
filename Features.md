1. Custom runner
``` ts
import {RunnerLike} from '@magiqan/types'
import {Runner} from '@magiqan/runner';

class MyOwnRunner implements RunnerLike{
 async run(){
     console.log('custom runner');
  }
  // other implementation
}

const myRunnerCtor = Runner.override(MyOwnRunner);
const myRunner = new myRunnerCtor();

await myRunner.run(); // prints: custom runner
```

2. Decorators support (aka Java, C#)
``` ts
import assert from 'assert'

@testable()
class MyTestClass{
  @test()
  method(){
  assert.ok()
  }
}
```
