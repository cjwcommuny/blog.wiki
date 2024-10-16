# `put object` 流程

入口是 [ erasureServerPools.putObject ](https://github.com/cjwcommuny/minio-notes/blob/f2640bd45d35e701044f22d0d983bba845a897fa/cmd/erasure-server-pool.go#L1102)

1. 使用函数 [`getPoolIdx`](https://github.com/cjwcommuny/minio-notes/blob/f2640bd45d35e701044f22d0d983bba845a897fa/cmd/erasure-server-pool.go#L655) 选择一个 server pool，首先查询该 object 是否已经存在；
	1. 如果已经存在，使用函数 [`getPoolInfoExistingWithOpts`](https://github.com/cjwcommuny/minio-notes/blob/f2640bd45d35e701044f22d0d983bba845a897fa/cmd/erasure-server-pool.go#L512)，按照 modified time 排序，找到第一个存在这个 object 的 server pool（注意这里不要求 read quorum）；
	2. 如果不存在，使用函数 [`getAvailablePoolIdx`](https://github.com/cjwcommuny/minio-notes/blob/f2640bd45d35e701044f22d0d983bba845a897fa/cmd/erasure-server-pool.go#L402)，对于每个 server pool，根据 hash 计算出如果选择这个 server pool 会使用的 erasure set，过滤出相对磁盘空间相对空闲的 erasure set，选择对应的 server pool
2. 使用函数 [`getHashedSet`](https://github.com/cjwcommuny/minio-notes/blob/b24a0b99fcc93a4683596fcaa9c6f9032b088719/cmd/erasure-sets.go#L753) 根据 object 计算 hash，从上一步中选择的 server pool 中选出 erasure set；这一步之所以用 hash 是为了保证对于相同的 server pool，相同的 object 总是会选到同一个 erasure set
3. 使用函数 [`erasureObjects.putObject`](https://github.com/cjwcommuny/minio-notes/blob/48f65ea1c3dc84bce90550174de71b4d90f022e6/cmd/erasure-object.go#L1246) put object 到上一步选择的 erasure pool 中
	1. 根据 erasure set 的设置获取 data drive 和 parity drive 的数量，并确定 write quorum
	2. 如果 bucket 是 versioning-enable 的而且没有指定 `versionID`, 那么会新建一个版本号 `versionID`
	3. 总会新建一个 uuid 作为 `dataDir`，如果有旧的 `dataDir` 会最终用 `commitRenameDataDir` 函数删除
	4. 打乱 erasure set 中 disk 的顺序，方便打乱 block 写入的顺序
	5. 使用函数 [`Erasure.Encode`](https://github.com/cjwcommuny/minio-notes/blob/ba0ec51bca5f965d8f8ceb3869867b866b52ff53/cmd/erasure-encode.go#L71) 将 object 数据进行 erasure coding，并写入临时文件目录，具体写入位置取决于 object 大小，对于较小的 object，会把 object 数据和元信息一起 inline 存储；对于较大的 object 会单独使用 part 文件存储，对于 `putObject` 操作，所有 object 数据都会存储在 `part.1` 中，较大的 object 需要用 `multipart` 接口分片上传
		1. 使用函数 [`Encoder.Split`](https://github.com/cjwcommuny/minio-notes/blob/ba0ec51bca5f965d8f8ceb3869867b866b52ff53/cmd/erasure-coding.go#L84) 将 object 的均分为若干份，数目为 data drive 的数目，如果无法整除，会进行 padding
		2. 使用函数 [`Encoder.Encode`](https://github.com/cjwcommuny/minio-notes/blob/ba0ec51bca5f965d8f8ceb3869867b866b52ff53/cmd/erasure-coding.go#L88) 使用 Reed Solomon 算法进行 erasure coding，最终生成 `erasure_set.disk.size()` 份数据
		3. 将 encoding 后的数据分别写入 erasure set 的各个 disk 中，要求写入成功数目必须满足 write quorum
			1. 写入时同时会计算 hash 一并写入，这是为了防止 bit rot
			2. 对于不需要 inline 的 object，会使用一个 ring buffer 作为缓冲，前台 goroutine 写入 ring buffer 中，后台 goroutine 读取 ring buffer 中数据写入文件
	6. 构造 object 元信息，使用函数 [`renameData`](https://github.com/cjwcommuny/minio-notes/blob/48f65ea1c3dc84bce90550174de71b4d90f022e6/cmd/erasure-object.go#L1013) 写入元信息，并把临时文件目录中的文件们移入最终目录；这里代码感觉组织得不是很好…… `renameData` 除了使用 rename 移动文件之外也负责写元信息的，没有符合 single responsibility 原则
		1. 使用 [`xlStorage.WriteAll`](https://github.com/cjwcommuny/minio-notes/blob/656d48e5d0b360285686c8c640d52986b69890ec/cmd/xl-storage.go#L2849) 将元信息写入临时文件目录
		2. 使用 [`renameAll`](https://github.com/cjwcommuny/minio-notes/blob/95c65f4e8f889bbf5b000d097cb2a2a6b5196377/cmd/os-reliable.go#L133) 将数据文件从临时目录移到最终目录
		3. 使用 [`renameAll`](https://github.com/cjwcommuny/minio-notes/blob/656d48e5d0b360285686c8c640d52986b69890ec/cmd/xl-storage.go#L2912) 将元信息文件从临时目录移到最终目录
		4. 通过 [`deleteFile`](https://github.com/cjwcommuny/minio-notes/blob/656d48e5d0b360285686c8c640d52986b69890ec/cmd/xl-storage.go#L2929) 删除临时文件目录
	7. 如果 `putObject` 指定了 `versionID`，那么需要使用函数 [`commitRenameDataDir`](https://github.com/cjwcommuny/minio-notes/blob/f5664c1a0b5d24abab6730a79230e35b57959dfd/cmd/erasure-object.go#L1580) 删除旧 object 对应的 `dataDir`，要求该操作满足 write quorum
	8. 使用 [`defer`](https://github.com/cjwcommuny/minio-notes/blob/155f4cdabb4edc9bb37638ab6209f8a1d2338ad3/cmd/erasure-object.go#L1395) 使得即使 `rename` 没有成功顺利完成，也能兜底删除所有临时文件