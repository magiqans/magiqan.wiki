# 1. Custom runner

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

# 2. Decorators support (aka Java, C#)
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

# 3. Independent reporters
``` ts
import { Runner } from '@magiqan/runner';
import { JSONReporter } from '@magiqan/reporter';

const runner = new Runner(__dirname);
const reporter = new JSONReporter('./out.json');
runner.addFile('./testFile.ts');

await runner.run(); // run tests

reporter.generate();
```

# 4. Pub/sub model for runner
``` ts
import {Event, events} from '@magiqan/events';

events.subscribe('runnerInit', (payload) => {
// do some with event data
})
```
