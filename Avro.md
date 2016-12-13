### Reference
- [Avro / Protocol Buffer / Thrift](http://sjava.net/2012/12/%EB%B2%88%EC%97%AD-%EC%97%90%EC%9D%B4%EB%B8%8C%EB%A1%9Cavro-%ED%94%84%EB%A1%9C%ED%86%A0%EC%BD%9C-%EB%B2%84%ED%8D%BCprotocol-buffers-%EC%93%B0%EB%A6%AC%ED%94%84%ED%8A%B8thrift%EC%9D%98-%EC%8A%A4/)

### Apache Avro
> Apache Avro™ is a data serialization system.
> - Rich data structures.
> - A compact, fast, binary data format.
> - A container file, to store persistent data.
> - Remote procedure call (RPC).
> - Simple integration with dynamic languages. Code generation is not required to read or write data files nor to use or implement RPC protocols. Code generation as an optional optimization, only worth implementing for statically typed languages.

#### golang library for avro
```go
import "github.com/linkedin/goavro"

func encode(record *goavro.Record) []byte {
    codec, err := goavro.NewCodec(JSONSchema)
    if err != nil {
        fmt.Println(err.Error())
    }
    bb := new(bytes.Buffer)
    if err := codec.Encode(bb, record); err != nil {
        fmt.Println(err.Error())
    }
    return bb.Bytes()
}

func decode(data []byte) *goavro.Record {
    codec, err := goavro.NewCodec(JSONSchema)
    if err != nil {
        fmt.Println(err.Error())
    }
    bb := bytes.NewBuffer(data)
    decoded, _ := codec.Decode(bb)

    record := decoded.(*goavro.Record)
    return record
}
```