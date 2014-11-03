package main

import (
	"fmt"
	_ "runtime"
	. "sync"
	"time"
)

func main() {
	//runtime.GOMAXPROCS(runtime.NumCPU())
	p := Pool{}
	TestPool(&p)
	PrintPool(&p)
	PrintPool(&p)
	PrintPool(&p)
	PrintPool(&p)
	time.Sleep(time.Second)

}
func TestPool(p *Pool) {
	p.Put(" a ")
	p.Put(" b ")
	p.Put(" c ")
	p.Put(" d ")
}

func PrintPool(p *Pool) {
	fmt.Print(p.Get())
}