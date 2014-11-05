以下是原子操作示例。如果想让原子操作失败， 请确保1.加上runtime.GOMAXPROCS(runtime.NumCPU())支持多核，貌似现在GO1.3还不是默认支持多核并行。2.并且不使用原子操作递增。
// atomicInc
package main


import "fmt"
import "time"
import "sync/atomic"
import "runtime"

func main() {
	runtime.GOMAXPROCS(runtime.NumCPU())
	var cnt uint32 = 0
	for i := 0; i < 10; i++ {
		go func() {
			for i := 0; i < 20; i++ {
				time.Sleep(time.Millisecond)
				atomic.AddUint32(&cnt, 1)
				//cnt = cnt + 1
			}
		}()
	}
	time.Sleep(time.Second)             //等一秒钟等goroutine完成
	cntFinal := atomic.LoadUint32(&cnt) //取数据
	fmt.Println("cnt:", cntFinal)
}