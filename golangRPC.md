### 第三方资源
* [GeoIP2 Reader for Go](https://github.com/oschwald/geoip2-golang)
* [GeoLite2 开源数据库](https://dev.maxmind.com/zh-hans/geoip/geoip2/geolite2-%E5%BC%80%E6%BA%90%E6%95%B0%E6%8D%AE%E5%BA%93/)

### go标准库jsonRPC服务

> Go官方提供了一个RPC库: net/rpc。包rpc提供了通过网络访问一个对象的方法的能力。服务器需要注册对象， 通过对象的类型名暴露这个服务。注册后这个对象的输出方法就可以远程调用，这个库封装了底层传输的细节，包括序列化。服务器可以注册多个不同类型的对象，但是注册相同类型的多个对象的时候回出错。
> * 方法的类型是可输出的 (the method's type is exported)
> * 方法本身也是可输出的 （the method is exported）
> * 方法必须由两个参数，必须是输出类型或者是内建类型 (the method has two arguments, both exported or builtin types)
> * 方法的第二个参数是指针类型 (the method's second argument is a pointer)
> * 方法返回类型为 error (the method has return type error)
```
package main

import (
	"fmt"
	"github.com/oschwald/geoip2-golang"
	"net"
	"net/rpc"
	"net/rpc/jsonrpc"
	"os"
	"log"
)

type Response struct {
	Country   string
	Province  string
	City      string
	ISP       string
	Latitude  float64
	Longitude float64
	TimeZone  string
}

type Ip2addr struct {
	db *geoip2.Reader
}
type Agrs struct {
	IpString string
}

func (t *Ip2addr) Address(agr *Agrs, res *Response) error {
	netIp := net.ParseIP(agr.IpString)
	record, err := t.db.City(netIp)
	res.City = record.City.Names["zh-CN"]
	res.Province = record.Subdivisions[0].Names["zh-CN"]
	res.Country = record.Country.Names["zh-CN"]
	res.Latitude = record.Location.Latitude
	res.Longitude = record.Location.Longitude
	res.TimeZone = record.Location.TimeZone
	return err
}

func main() {
	db, err := geoip2.Open("./GeoLite2-City.mmdb")
	if err != nil {
		log.Fatal(err)
	}
	ip2addr := &Ip2addr{db}

	rpc.Register(ip2addr)
	address := ":3344"
	tcpAddr, err := net.ResolveTCPAddr("tcp", address)
	checkError(err)
	listener, err := net.ListenTCP("tcp", tcpAddr)
	checkError(err)
	log.Println("json rpc is listening",tcpAddr)
	for {
		conn, err := listener.Accept()
		if err != nil {
			continue
		}
		jsonrpc.ServeConn(conn)
	}

}

func checkError(err error) {
	if err != nil {
		fmt.Println("Fatal error ", err.Error())
		os.Exit(1)
	}
}

```