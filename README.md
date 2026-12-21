[![Build Status](https://travis-ci.org/teou/inji.svg?branch=master)](https://travis-ci.org/teou/inji)
[![codecov](https://codecov.io/gh/teou/inji/branch/master/graph/badge.svg)](https://codecov.io/gh/teou/inji)

# inji
- a dependency injection container for golang. 
- auto store and register objects into a graph.
- struct pointer dependency will be auto created if not found in graph.
- when closing graph, every object will be closed on a reverse order of their creation.
    
# use 

```go

package main

import (
	"fmt"

	"github.com/teou/inji"
)

type Test struct {
	Target int `inject:"target"`
}

func (t *Test) Start() error {
	fmt.Println("start", t.Target)
	return nil
}

func (t *Test) Close() {
	fmt.Println("close", t.Target)
}

type Dep struct {
	Test *Test `inject:"test"`
}

func (d *Dep) Close() {
	fmt.Println("close Dep", d.Test)
}

func main() {
	inji.InitDefault()
	//dep.Close, test.Close will be called orderly
	defer inji.Close()
	inji.Reg("target", 123)
	//test will be auto created, test.Start will be called, then dep.Start(if any)
	dep := inji.Reg("dep", (*Dep)(nil)).(*Dep)
	fmt.Println("find dep", dep)
}

```

## License

The [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE) covers material that teou owns or has permission to relicense. Third-party contributions retain their existing terms unless the relevant rights holders agree to relicense them. Copies already distributed under the [original MIT license](LICENSE-MIT) remain available under that license.
