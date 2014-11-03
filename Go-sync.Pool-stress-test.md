启动并行之前，4000W次循环Put,Get用时13s左右...启动并行后用时6s左右。
// pool_test
package main

import (
	"fmt"
	_ "runtime"
	. "sync"
	"time"
)

func main() {
	//runtime.GOMAXPROCS(runtime.NumCPU())
	//p := Pool{}
	TestPoolStress()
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

func TestPoolStress() {
	startTime := time.Now().Unix()
	const P = 4
	N := int(1e10)
	N /= 100
	var p Pool
	done := make(chan bool)
	for i := 0; i < P; i++ {
		go func() {
			var v interface{} = 0
			for j := 0; j < N; j++ {
				if v == nil {
					v = 0
				}
				p.Put(v)
				v = p.Get()
			}
			done <- true
		}()
	}
	for i := 0; i < P; i++ {
		<-done
	}
	endTime := time.Now().Unix()
	fmt.Println(endTime - startTime)
}
