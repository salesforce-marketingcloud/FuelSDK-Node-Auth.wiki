We welcome all contributions! We just ask that you follow some simple guidelines.

1. Use **tabs**, not spaces
2. Before all pull requests:
    1. Run `grunt jshint` before submitting pull requests
        * Checkout our [`.jshintrc`][1] for the conventions we use
    2. Rebase commits into manageable chunks relevant to contributed functionality
        * Please use **descriptive** commit messages. Take a look at the projects past commit messages to get a feel
    3. **Write tests**, if you've added functionality that the current tests don't cover
        * Tests are written in mocha. To generate coverage --> `istanbul cover _mocha test/specs`
        * I've include the test coverage below. It should stay the same, or go up (never down)

**Coverage as of Nov. 4th, 2014**
```
=============================== Coverage summary ===============================
Statements   : 93.15% ( 68/73 )
Branches     : 91.07% ( 51/56 )
Functions    : 100% ( 11/11 )
Lines        : 93.15% ( 68/73 )
================================================================================
```

[1]: https://github.com/ExactTarget/Fuel-Node-Auth/blob/master/.jshintrc