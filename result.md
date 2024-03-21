![image](https://github.com/wangsongc/js-test-benchmark/assets/40830929/787cc832-a26e-431c-8f29-f8dcf07f14db)

运行环境信息
Processor (CPU)：4
Memory (RAM)：16 GB
Storage (SSD)：14 GB


批次号：20240319152352758887
default
IO密集型场景下，ava、vitest、jest的性能表现优秀，随着用例io耗时增加，ava性能表现越优秀
CPU密集型场景下，vitest，jest，ava的性能表现优秀，随着文件数增加，jest稍优于vitest，但差距不大

parallel（并行线程/进程：4）
IO密集型场景下，ava、jasmine、mocha的性能表现优秀，随着用例io耗时增加，ava性能表现越优秀
CPU密集型场景下，jasmine、mocha，vitest、jest的性能表现优秀，随着文件数增加，jest稍优于vitest，但差距不大

批次号：20240319165634639695
parallel（并行线程/进程：8）
IO密集型场景下，ava、jasmine、mocha的性能表现优秀，随着用例io耗时增加，ava性能表现越优秀
CPU密集型场景下，jasmine、mocha，vitest、jest的性能表现优秀，vitest性能稍优于jest，但差距不大
