This patch does

* improve the namespace support by allowing to nest Thrift models inside a package now
* moves the reading/writing into a proper trait so models can be differentiated and generics written over them
* adds macro definitions to all generated types which allows the package generating the code to e.g. generate code * over model definitions, e.g. to derive custom traits via macrosthat use the internal structure of enum/struct/union such as custom defaults, statistics and so on ...